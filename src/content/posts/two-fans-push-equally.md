---
title: "Two fans push equally. Why doesn't your hoverbike tip over?"
description: "I read the Tears of the Kingdom code for Fans, Wings, Stabilizers and the Steering Stick and checked it against players' measurements. Includes a playable model of the two-Fan bike."
pubDatetime: 2026-12-22
tags: ["tears-of-the-kingdom", "reverse-engineering", "physics"]
---

Glue a Fan to each end of a Steering Stick, point them down, climb on. You've built this hoverbike a hundred times. It flies level, goes where you push it, and doesn't try to tip you into a chasm on the way.

The two Fans push equally hard. Lean the bike over and both pushes lean with it, still equal and still balanced around the middle, so nothing turns you back upright.

I opened the game's program (version 1.5.0) in Ghidra, a free tool that turns a compiled program back into something a person can read, picked out what the Zonai parts do, and built a model of this bike from it. Left to itself, my model only has to start one degree off, and a few seconds later it's lying on its side. Yours isn't. Something is holding it, and I wanted to know what.

On the way I checked what I found against three years of measurements, mostly from r/HyruleEngineering, the Reddit forum where people build this stuff, and I was wrong a few times. The equations, and the measurements that don't match them, are in [the paper](/papers/zonai-devices.pdf). Names below are Reddit users unless I say otherwise.

## What a Fan does, thirty times a second

The powered parts all work much the same way. Every frame, 1/30 s, a part reads its own velocity, adds a bit, and writes it back, and the glue joints haul everything else along. For a Fan, that extra bit is mostly thrust along its axis, and it fades with speed:

```
thrust = full × (1 − u/15)^0.6
```

`full` is the thrust of a Fan that isn't moving yet, and `u` is how fast it's already going along its own axis, in m/s. At `u` = 15 there's nothing left. That's your top speed, and it's why more Fans don't raise it. [dRuEFFECT tried up to 20 Fans](https://www.reddit.com/r/HyruleEngineering/comments/14jrzt9/) in 2023 and found about 15 m/s. In my model, flying level, two top out at 15.0 and four at 15.4.

A Fan also gets some drag against sliding sideways, across its axis. It looks like a footnote, and it matters in a minute.

## So who is holding it up?

Back to the bike. My model treats it as one solid object with the real part sizes: a Fan at each end of the plate at the bottom of the Steering Stick, and Link's weight pressing down at his feet. If you lock the tilt, each lean angle has a speed it settles at, and tipped 57.6° forward it flies level at 15 m/s. Once I let it rotate freely, however I tried to fly it forward, it fell over.

Parallel Fans give nothing that turns you back upright, as you'd expect. The wobble grows because of that sideways drag. A leaning bike drifts, and the drag acts at the height of the Fans. If the weight sits above them, the drag holds the bottom back and the lean grows. If it sits below, the drag swings the bike upright and past, a bit further each time. Start it one degree off in each direction and the model passes 90° after about 7.6 s (between 4.6 and 14.5 s depending on how you glue it), usually rolling over sideways, because it's about seven times easier to roll than to pitch over nose to tail.

You've probably never watched that happen, because letting go of the stick switches the Fans off.

## The Steering Stick has a hand on every part

For a while I couldn't find any code that turned the stick into a turning force on something in the air, and my notes said flatly that there wasn't any. Then I found it, a small control routine that runs for as long as you hold the stick.

Some players were ahead of me here. In July 2023 [Ranamar tested it with stakes](https://www.reddit.com/r/HyruleEngineering/comments/14vg02a/) and found that sticks seem to twist every object in a build at once, and in the comments evanthebouncy wrote, "I'm convinced steering stick applies a kind of PID controller to the vehicle". In 2024 [scalhoun03 showed](https://www.reddit.com/r/HyruleEngineering/comments/1clugnw/) that in the air or on water your build "will automatically try and make your steering stick level."

PID is the standard recipe for holding something on target. It reacts to how far off you are (P), how long you've been off (I) and how fast that's changing (D). Every frame you're holding the stick, the game works out how fast to change your spin, like this:

```
α = 6·Θ − 2·0.6·√6·ω
    + what your stick input asks for
```

`Θ` is the rotation that would bring the stick's own "up" back to vertical, capped at 50°, and `ω` is how fast it's turning now. The first term is a spring (the P) and the second a damper (the D), so it's evanthebouncy's controller minus the I. The stick also has a limit built in: once the nose is about 40° down or up, pushing further does less and less.

Then it gives that same α to every single part in your build and adds the matching velocity to each one, as if the whole thing were being turned rigidly around its centre of mass. It costs no battery and nothing pushes back. The spin comes from nowhere, and my reading is that ZPE builds (for "zero-point energy", contraptions that get free motion out of the stick) are living off it. The developers said in their [talk at the Game Developers Conference in 2024](https://www.youtube.com/watch?v=N-dPDsLTrTE) that the physics engine moves everything, with no special program for vehicles. This fits: the routine belongs to the stick, and it doesn't know or care what you've glued it to.

The spring has no mass in it, so the harder your build is to turn, the more turning force you get. scalhoun03 noticed that "the longer your build is, the more powerful the force", and I think that's why. And it levels the stick, whatever the rest of the build is doing, so a crooked stick flies a crooked bike.

"Nothing pushes back" has one catch. The velocity added to each part is capped at about 1 m/s per frame, so on a long build the far ends don't get their full share. Without the cap the pushes on the two sides of the centre of mass cancel and the build only turns. With it, the near side gets its full push, the far side doesn't, and what's left over moves the whole build. After I posted this, evanthebouncy [asked about the stab jet](https://www.reddit.com/r/HyruleEngineering/comments/1yqz8t3/), a long build shaped like a flyswatter in which a Stabilizer keeps the stick from ever coming level, so the spring never lets up. I think this is what drives it. With the stick held 45° off level, the cap starts biting about 6.2 m from the centre of mass, and for a 20 m handle with half the mass in the head I get about 4.6 m/s², a sixth of gravity, at right angles to the handle. That's arithmetic on the rule, not a simulation, and the glue will soak up some of it. It does predict that a swatter that fits within about 6 m of its centre of mass goes nowhere.

evanthebouncy came back with more: a working swatter lifts off, but copies with one enlarged rail as the handle, or with fewer parts, don't. The same rule covers that, still as sums on paper. The leftover push points along the turn, so it's at right angles to whatever part of the handle gets capped, and with the tail up at 45° that's as much forward as up, which is the lift they saw. The cap is checked per part, at the part's own centre, and an enlarged rail is one part with all its mass at its middle, usually inside the 6 m. A 40 head on a single 20 m rail of 40 gets nothing; the same mass as four rails gets 4.5 m/s². I haven't worked out whether it goes forward or back along that line.

With this added to the model, the bike settles instead of falling. Hold the stick without pushing and a lean dies out in a second or two. Full forward, it stops at about 42° nose down, short of the 57.6° that level flight needs, so with Fans parallel to the stick a full push still climbs. Tip both Fans forward about 15° and full push flies level at 14.9 m/s. Glue the stick low, too. In the model, a base plate more than about 10 cm above the Fans' centre of mass lets a sideways lean creep up even while you hold on (at 25 cm, a 10° lean becomes a tumble in about 12 s); lower than that, it dies out. That part leans on my guess that Link's weight acts at his feet, and nobody has measured it. All of this section is code plus simulation. I haven't compared it against measured flights.

## Try it

I put the model below so you can play with it. It shows the bike from the side, already flying. Press **Let go** and the Fans keep running, as if you'd lit them with a weapon (that's the **Fans run on after release** switch), and you get to see what the bike does without you. **Catch it** before it's gone. The dashed outline is the same bike with you still holding on.

Then try this: keep holding, and switch off **Self-levelling**, the spring and damper from the last section. It goes over with your hands still on the stick. **Fan side drag** and **40° limit** switch off the other two things above, so you can see what each was doing. The red circles are handles you can drag, and the ⓘ button explains the rest of what's on screen. The side view only shows the bike tipping nose to tail; a real one left alone tends to roll over sideways first. I also glued this bike a sloppy 25 cm high, past that 10 cm line, so you don't wait long for the tip.

<zonai-tunnel><a href="/zonai-tunnel/">Open the playable model</a></zonai-tunnel>

## Can you build one that flies without the stick?

My first answer was yes. Lean the front and rear Fans towards each other by about 20°, so their pushes cross above the bike, and it rights itself. Then I put the real part sizes into the model and that bike falls over sideways, because Fans at the front and back only cross their pushes front to back. I also looked for any way of gluing the two Fans that would fly forward steadily with nobody holding the stick. The model has 200 speeds and angles at which it could, on paper, and not one survives a nudge.

What does work in the model is leaving the stick out and gluing two Fans together side by side. The centre of mass is then level with the Fans, and if their pushes lean together, any angle from 21° to 42° between the two brings the pair back when it leans towards one Fan or the other. At 25° (12.5° on each Fan) it shrugs off a few degrees of that. A lean the other way, sideways to the line of the Fans, just stays as it is, neither growing nor going back. Lean the pushes 25° apart instead and it flips within 5 to 10 s. Those are the two "No stick" buttons in the model above.

I haven't found anyone who's flown this exact pair. Put each one on flat ground, start it with a weapon, and film from the ground. In 10 s the good one should have climbed about 90 m.

## The player who found the switch by hand

Stabilizers keep builds upright too, and the best data I found on how hard they push comes from a player whose account has since been deleted. In December 2023 they used a wagon wheel as a pivot, hung weights off it, measured the tilt by counting pixels in MS Paint, and posted [a headline number](https://www.reddit.com/r/HyruleEngineering/comments/18mvv8f/) of "Roughly 150k torque units per degree of tilt." (Torque is turning force, and their units are the game's own: an apple, mass 10, hanging on a 1 m arm makes 290.) Up to about 30° the points bent upwards like a parabola. Past that they misbehaved, and at 48° the torque came out lower than at 35°, 5.5 million against 6.4 million. They wrote:

> Had I stopped measuring around 30 degrees I would have guessed it was parabolic, but with the higher angles not following that trend I'm thinking it's just some kind of systematic error. Though there's no reason it couldn't be a piecewise function, being parabolic for smaller angles then switching to something else for higher angles.

It is piecewise. Below 40° the code makes the torque grow as tilt^1.5. At 40°, once the Stabilizer has been on for 5 s, the torque halves and then climbs again along a different curve, and their points above 40° follow it. Nine days later they [also reported](https://www.reddit.com/r/HyruleEngineering/comments/18tfw4f/) that Stabilizers are stronger for the first 5 s, or until the tilt drops under 35°, and added in a comment that even after those 5 s "there is still some kind of transition at 35 degrees", where it suddenly turns faster. So they'd found the switch themselves. The code says 5 s and 40°, and on the way back up through 40° the torque doubles.

That player now posts as [InternationalMud6258](https://www.reddit.com/user/InternationalMud6258/), and after I posted this they showed me more of their data. In a frame-by-frame recording of a Stabilizer swinging three metal rectangles like a metronome, the swing comes down at a steady 39° per second to 40.9°, the first faster frame is at 39.6°, and by 35° it's up to 51° per second. So the switch really is at 40°, and 35° is where it became plain to see. In the Stabilizer thread of the [Hyrule Engineering Club](https://discord.com/channels/1111875355758837830/1145656225204293722), a Discord server where players pool their measurements, a phase plot of theirs has a Stabilizer in its first 5 s turning at 182° per second above the switch and 55 below. The code caps it at 180 and 60. In the same thread BryanRGillis found that upright Stabilizers don't lower a rising build's top speed but make it slower to get there, which is the code too: a Stabilizer gets heavier to push as soon as it tips a little, but no heavier to hold up.

When I first worked out the code's curve it gave about 150k per degree at 35°, and I was very pleased with myself. That was pure luck with the angle I'd picked. Across all their points, on both sides of 40°, the real measurements sit about 18% above what the code says, and for a while I didn't know why.

InternationalMud6258 suggested the glue joint might be bending, since they measured the tilt of the rail and not of the Stabilizer itself. The numbers would allow it. A few degrees of extra lean, more under the heavier weights, would take away most of the 18%. But in the close-up photos in their post the Stabilizer sits within a degree or two of the rail, if anything more upright, so the 18% is still open.

It isn't in the Stabilizer. I followed its inertia through to the physics engine's own impulse code, and the engine uses exactly what the Stabilizer asks for. Its damping only touches how fast it's turning, so it does nothing in a rig that hangs still. Their repository also has a swinging run, a Stabilizer with two iron boxes and a stone slab rocking like a metronome in low gravity. Replayed frame by frame through the code's rules, it matches the recording to 0.72° with the inertia as coded, and the best scale is 1.018. At 1.18 it misses by 3.3°. So when the Stabilizer actually moves, it does what the code says, and the 18% lives in the static rigs. Two of the static points use those same boxes with a 12 m lever arm; if the boxes' centres were really 10 m out, both land on the code. That's my guess, and the photos can't tell 10 m from 12. The steep points between 65° and 78° come from rigs I don't know, and they're still unexplained.

Someone in the comments asked if this was research towards Stabilizer propulsion. "For me it's just an excuse to make graphs," they answered, "it's fun pretending to be a scientist". LookMaNoPride told them they'd gone beyond pretending.

The code has one more thing for anyone who stacks them. Tilted past about 37°, 1, 2, 4, 8 and 16 Stabilizers together make 1, 2, 2.25, 2 and 1.56 times the torque of one. Sixteen are weaker than four.

The same player measured Time Bombs in 2023, in [another thread](https://discord.com/channels/1111875355758837830/1149076874618749010) on that Discord. From point blank, anything of mass 400 or less flies off at about 50 m/s, a mass of 1000 at 37 and one of 8000 at 7.7, and the blast reaches about 20 m. The routine I'd found for blasts throws everything up to 500 at the same speed and anything heavier more slowly in proportion, so mass times launch speed should come out the same for all the heavy ones. It doesn't. It more than doubles between 600 and 8000, and no single blast strength in my formula gets the points closer than 35%. Their own model, a perfectly inelastic collision with a lump of blast whose mass and speed fall off with distance, fits [their graphs](https://www.desmos.com/3d/ab33d9706f) to 4%. The reach is where the code and their data agree. The blast's size in the game data is 20, which I couldn't tell was a radius or a diameter, and their fit puts the edge at 19.86 m from the bomb, so it's a radius. Where the bomb's strength comes from, I still haven't found.

I went back for it and found that I'd had the wrong routine all along. The one I'd read adds up pushes from fourteen kinds of wind, updraft and shockwave field, and the Time Bomb's blast isn't one of them, so its push almost certainly lives somewhere else. The 50 m/s isn't the engine's speed limit either. Loose objects are capped at 90, only ropes get 50, and the 50 battery they saw stop at 50 m/s uses the default. The physics settings do have a collision layer called Blast, with a barrier that only collides with Link and with blasts, so real blast bodies exist somewhere, and a hit from one would look a lot like their inelastic model. I haven't found the code that makes them. Fitting just the heavy points as a collision gives a body of about 700 carrying 66,800 of momentum, which would throw a light object at about 95 m/s. They measured 50, so something else holds the light ones back.

## The Wing makes everything else lighter

The last part is the Wing, and I had it wrong from the start. I saw the Fan checking whether the build has a Wing, and guessed that the Wing turns the Fan up.

In July 2023 a Chinese player, 句号のyr, [reported](https://www.bilibili.com/read/cv24720949) that one downward Fan and one Wing had taken off with a build of mass 16550, on the game's scale where an apple is 10. At the very most, a Fan and a Wing can hold up a mass of about 3350 between them.

A Wing has two jobs. It makes lift as it moves, up to one and a half times its own weight from 15 m/s, and a Wing on its own flies level at about 10 m/s. It also makes the rest of your build lighter. The more of its own weight your best Wing is holding up, the bigger the discount, and past about 6.7 m/s most other parts get 8% of their gravity and 40% of their mass, which leaves 3.2% of the weight they had. Run that for 16550 and what's left to hold up is about 2300. So once it's moving, one Wing and one Fan can carry it. Only just, though: with the Fan pointing straight down my model glides downwards at 14°, and it takes a Fan leaning some 60° forward to nearly hold height.

How it got off the ground had me stuck when I first published this. The lightening needs speed, and a build sitting on the ground has none. If you lift it and drop it from the air instead, the model falls 10 to 14 m before the lightening is fully on, and never climbs back above where you let go.

Then I found the original post with its pictures. Right after the 16550 line there's a screenshot of a machine with a Wing at the end of a long beam, a Big Wheel to swing it around, and a ring of Stakes at the bottom for weight. The build stays where it is, but the Wing is moving, and that's enough to make the whole thing light. With one Fan pointing down, the Wing needs 9 m/s, which on a 6 m arm is about a quarter turn per second. The caption only says that if you read carefully you'll see how it works, so I'm inferring that this is the 16550 machine or a close relative. The parts I can make out add up to about 17000.

I also found some cheating on the way. The Wing has a mode where it holds itself up and makes the rest of the build light at any speed, even standing still. The game turns it on for the Yiga Clan's planes and Master Kohga's flying machines. Yours never get it.

The parts that keep their mass are Wings, Fans and Rockets, so their thrust isn't discounted, along with anything that is busy setting its own mass, like a running Stabilizer or Balloon. A second Wing adds its own lift and no extra lightness. In 2025 a small add-on wing that players call the Fwing let two Fans lift a build they couldn't before, and scalhoun03 asked ["Fwing made my build lighter?"](https://www.reddit.com/r/HyruleEngineering/comments/1o0sf27/) In 2026 Caliber70 guessed, [under another post](https://www.reddit.com/r/HyruleEngineering/comments/1venffk/), "I wouldn't be surprised if the wing's properties include mass x0.4 or something close." It's 0.4.

As for my guess: the Wing doesn't touch the thrust. A running Fan on a winged build stops having any weight at all, at any speed. The author of that 2023 post had already worked that out from the heaviest take-offs. In their three tests the Wing seemed to cancel 287, 298 and 294 of a Fan's own mass of 300, and the code says all 300.

Two Balloon questions came in after I posted this. DessaB [asked](https://www.reddit.com/r/HyruleEngineering/comments/1yqz8t3/) about the choke. Players throttle a Balloon by partly covering its Flame Emitter, and on some builds a covered flame holds the build at whatever vertical speed it had, light or heavy. Each frame the Balloon's routine checks one thing, whether any flame is touching it, and nudges three numbers up or down. One of them is how inflated it is, which goes up and down by the same step. If the flame reaches it on exactly every other frame, the inflation stands still, and within a second the build settles at the speed that goes with it, whatever it carries. In my simulation that holds a light build at 5.93 m/s and a heavy one at 1.41. It has to be exactly every other frame. At 45% of the frames the Balloon empties in about 20 s, and at one frame in four the build is falling within 2 s, which isn't what I told DessaB at first. DessaB had guessed the every-other-frame part from the way a dying Balloon flickers when choked. What makes a covered flame reach it on alternate frames, I haven't found.

I've now read the three places it could come from, and none of them alternates. The emitter makes one flame every frame. A new flame doesn't move or check for hits on its first frame, the cover stops it on the next, and the emitter clears it at the start of the frame after. The Balloon counts the flames touching it from zero every frame, with no memory. None of those makes the pattern. DessaB's idea of a flame removed before its second frame doesn't match how removal works, even though the alternation itself is what the hold needs. What's left is how the physics engine fills in the Balloon's contacts, and the order it runs everything in, and I haven't got that far. Every Balloon in the files has the same heat zone, a capsule of radius 2 m reaching about 2 m below it, so small Balloons don't have a smaller zone, at least on paper.

The other one is the Wing's doing. In May 2026 [osh-kosh-ganache posted](https://www.reddit.com/r/HyruleEngineering/comments/1t53xb9/) a build that shoots up to the sky islands far faster than a Balloon should: one Balloon, a stick, a pile of wood and a small Wing, and it happens "when the mini wing tilts back just into upside-down territory". A lit Balloon cancels its own weight in its own routine. The Wing then lifts 92% of the weight off every part that isn't a Wing, Fan or Rocket, and the Balloon is one of those parts. So the Balloon's weight is taken away twice, and the second time it's a steady push of about 3700 mass units that doesn't fade with speed the way the Balloon's own lift does. For that the Wing has to keep flying nose first, with enough lift to hold up two-thirds of its own weight, so the build can't go straight up. In my model it climbs at a slant, 39° off vertical, at about 15.7 m/s upwards, with the Wing's nose tipped 34° past vertical, which is the upside-down attitude from the post. The fire hardly matters, and a candle gives the same climb as four Flame Emitters. The model has no torques in it, and nobody has timed the real thing yet.

## Two more things about Fans and Rockets

Gravity in this game is exactly 29 m/s² (some players had already measured that). Standing still, a Fan can hold up a mass of 645.5. Its own is 300, which leaves 345.5 to spare, and [Nordic_Raven73 measured](https://www.reddit.com/r/HyruleEngineering/comments/165t4qo/) 650 for what it holds and 350 for the spare. h1236660, a player on the Taiwanese forum Bahamut, stacked anything from 2 to 21 Fans and [timed each climb](https://forum.gamer.com.tw/C.php?bsn=1689&snA=12187). The thread doesn't give the load, so I had to assume one, anywhere between a bare Steering Stick and a stick with Link on it. That makes it a consistency check rather than a proof, but the climb speeds worked out from the code then land within about 0.3 m/s of all twenty timings.

A Fan also sends nine invisible test lines out of its outlet, one down the middle and eight around a half-metre circle. When I found them I was sure I'd found ground effect, the extra lift real aircraft get close to the ground. But the lines only look for parts of your own build, between 0.9 and 1.9 m from the Fan's centre, and cut the thrust more the closer the part is. A panel covering all nine takes away 90% of the thrust at 1 m and 40% at 1.5 m. Another Fan doesn't count.

Both player tests I found saw little or nothing, which is awkward for me. Nordic_Raven73 [reported that blocking a Fan made no difference](https://www.reddit.com/r/HyruleEngineering/comments/165t4qo/); my guess is that the blocker sat closer than 0.9 m, where the lines don't look. King-X, a YouTuber, [raced builds with and without a grate by their Fans](https://www.youtube.com/watch?v=ND-CVHZowXw) and wrote that "Unobstructed did win in all 4 races but the difference was minimal". In the forward Fan race the grate lies flat behind the Fans, running along the air and not across it, so I don't count that one either way. Two explanations in a row is one more than I like, so one of the predictions at the end asks you to test it.

Rockets fade with speed too, which is why tilting a pair of them outwards takes you higher. A lit Rocket stops pushing at 30 m/s along its own axis. Tilt two outwards by an angle γ and each only feels `v × cos γ`, so they keep pushing until the build is going `30 / cos γ`. A second Rocket pointing straight up barely helps, because one alone already gets you to 30; the extra height comes from the tilt. [24GamingYT noticed in 2023](https://www.reddit.com/r/HyruleEngineering/comments/15w0ffp/) that angled Rockets go higher, lucygracenelson gave this exact explanation in the same thread, and divlogue tested a different angle and backed it up. In 24GamingYT's video the build [reaches 811 m](https://automaton-media.com/en/news/20230823-21001/) on the map with one Rocket pointing straight up, and 851 m with two tilted 45° from vertical. With a stick and Link aboard, my model climbs about 103 m in the first case and 145 m in the second: 42 m apart, against 40 in the video. It also says to tilt them much further, to about 75°, for a climb of some 270 m. I haven't seen anyone try that.

## Where you can help

The cards below are predictions, things the code says that I haven't seen anyone measure, plus a few where the data is thin. Some are about things this post skipped, like hover stones, turning, banking and reversing, and each card explains itself. Open one, do what it says in the game, type in what you got, and it tells you whether that matches. A green tick means somebody's numbers already agree. The first one only takes a hover stone and a Steering Stick. **Copy as one line** gives you a sentence to paste as a comment on the r/HyruleEngineering post that brought you here, or into an [issue on GitHub](https://github.com/soffits/zonai-tunnel/issues). If one comes out wrong, I'd really like to hear about it.

<zonai-cards><a href="/zonai-tunnel/">Open the prediction cards</a></zonai-cards>

<script type="module" src="/zonai-tunnel/embed.js"></script>

I've also written it all up as a paper, with every equation, the sources and the places I'm unsure. [Here's the PDF](/papers/zonai-devices.pdf).

_An unofficial fan write-up, not affiliated with Nintendo._
