---
title: "My plugin tried to hash /dev/urandom"
description: "A plugin of mine hashes the files a shell command names. The size limit let /dev/urandom through because a device reports 0 bytes, and the read took DeepSeek Harness down three times in under eight minutes."
pubDatetime: 2026-12-27
tags: ["dsh", "plugins", "nodejs", "linux"]
---

On December 27, DeepSeek Harness (DSH) was killed for running out of memory three times in under eight minutes. The last reading I have from before the second kill is 7.2 GB, for a process that normally sits around 1 GB. The cause was a plugin I had released that same morning, and the third kill was me testing the fix.

The plugin is [dsh-skill-notes](https://github.com/soffits/dsh-skill-notes). Among other things, it tells an agent session when a file it has read changes on disk. Version 0.4.0 also tries to say who changed it. Before and after every shell command it hashes the files the command names, and if a hash moved, that session wrote the file.

One of my sessions was trying out a new version of an upload tool and needed a throwaway file, so its command had this line in it:

```sh
head -c 2500000 /dev/urandom > $W/throwaway.bin
```

`head` stops after 2.5 MB. My plugin saw a path in a command and went to hash the whole file.

## There was a size limit

I had thought about big files. This is the 0.4.0 code:

```js
const info = await stat(path)
if (info.isDirectory() || info.size > HASH_BYTES) return undefined
return createHash('sha256').update(await readFile(path)).digest('hex')
```

`HASH_BYTES` is 8 MiB. But `stat` says `/dev/urandom` is 0 bytes long, so it passes as the smallest file there is, and `readFile` keeps collecting chunks until an end that never comes. I ran those calls again on their own today, with a stop at 1.5 GB. `/dev/urandom` got there in 3.3 seconds and `/dev/zero` in 0.8.

## Three times

The first kill came 108 seconds after the command. DSH restarted, and the session was told its work had been cut off and to check what the lost command had done before running it again. It checked properly. The script had never been written and the server was untouched, so running it again was safe. DSH died again three minutes later.

My first suspect was something else in the same plugin. It walked the whole session log on every step, and some of those logs are huge. Replaying that on the sessions that had been active stayed around 360 MB, so it wasn't the leak. Going through the shell commands from just before each kill turned up `/dev/urandom` both times.

So I wrote a warning not to run any command that even mentions `/dev/urandom` or `/dev/zero` until the fix was in. Then I wrote the regression test for it, with a shell command, in a session on the same DSH, with both paths spelled out in the test. That was the third one.

## The fix

[0.4.1](https://github.com/soffits/dsh-skill-notes/pull/4) reads a named file through one function, which starts like this:

```js
const KERNEL = /^\/(dev|proc|sys)(\/|$)/

const info = await stat(path)
if (!info.isFile() || info.size > limit || KERNEL.test(path)) return undefined
```

`isFile()` alone would have stopped this one. It also covers named pipes, where a read can wait forever for someone to write. It doesn't cover `/proc`, where `/proc/cpuinfo` claims to be a regular file and also 0 bytes long, so those folders are refused by path. After that the function reads into a buffer one byte larger than the reported size and gives up if that extra byte gets filled. If `stat` is wrong about some other file, the plugin loses a hash and nothing else.

Once 0.4.1 was loaded I ran `head -c 8` on both devices from inside DSH. It stayed at 983 MB.

The log walk was innocent of the crashes but still slow, about 100 ms per step on a session with 62,000 events. 0.4.2 reads only the new events and takes 9 to 18 ms.

The repo's notes now say that a path taken from a command is only ever read through that one function. I'd rather not find the next kind of endless file the same way.
