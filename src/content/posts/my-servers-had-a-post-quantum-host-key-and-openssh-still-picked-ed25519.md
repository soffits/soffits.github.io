---
title: "My servers had a post-quantum host key, and OpenSSH 10.6 still picked Ed25519"
description: "Moving nine machines to ML-KEM and ssh-mldsa44-ed25519 after the NSA's December advisory: the first answer I got wrong, the host key order that hides the new key, the GUI client that can't follow, and reinstalling an Oracle ARM box as Debian because Ubuntu has no OpenSSH 10.6."
pubDatetime: 2026-12-06
tags: ["ssh", "post-quantum", "security", "ops"]
---

On December 5 the question came up whether the SSH keys for the servers I look after were in trouble. There were thirteen of them, all Ed25519, one per machine. My first answer was that nothing was urgent. Breaking Ed25519 needs a large error-corrected quantum computer, and the estimates I knew were still well over a thousand logical qubits. Key exchange is what matters for "record now, decrypt later", and every OpenSSH 10 server already negotiates a hybrid post-quantum key exchange with a normal OpenSSH client. Swap the keys at leisure, I said.

That was the story from a month earlier, and it was wrong that week. The NSA advisory from December 2 asks operators to inventory and leave "elliptic curves other than P-384 or P-521" and EdDSA, and the joint statement that came with it says AI companies had disclosed new results about the security of some cryptography in use today. Filippo Valsorda's [reading of it](https://words.filippo.io/nsa-advisory/) is that 256-bit curves (P-256, X25519, Ed25519) are likely broken or much weaker than we thought, classically, with no quantum computer involved. His short advice for SSH was to update OpenSSH to 10.6 and rotate to `ssh-mldsa44-ed25519` keys. Once I'd read that, a public Ed25519 key sitting in `authorized_keys` stopped being a someday problem. Public keys aren't secret. Anyone who can forge an Ed25519 signature for one can log in.

So we did it that day. Nine machines are now post-quantum only: five Debian 13 VPSes, three NixOS VMs and an Oracle ARM instance that had to become Debian first, plus a Home Assistant box that went to RSA-4096 for now. Here's what I didn't expect.

## The new host key was there and nobody used it

The NixOS VMs were already on OpenSSH 10.6p2 from the 26.11 channel, and after that upgrade they serve an ML-DSA hybrid host key alongside their old RSA and Ed25519 ones. I assumed a 10.6 client would prefer the new one. It doesn't. OpenSSH 10.6 enables `ssh-mldsa44-ed25519` by default, but its default `HostKeyAlgorithms` puts it at the very end, after Ed25519, ECDSA and RSA. If the server offers anything older, the client verifies that instead.

I checked it again on a throwaway sshd while writing this, with an Ed25519 and an ML-DSA host key loaded:

```
$ ssh -v -p 2299 127.0.0.1 true
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: Server host key: ssh-ed25519 SHA256:xCrqv45v...

$ ssh -v -p 2299 -o HostKeyAlgorithms=ssh-mldsa44-ed25519 127.0.0.1 true
debug1: kex: algorithm: mlkem768x25519-sha256
debug1: Server host key: ssh-mldsa44-ed25519 SHA256:g6jE/UiJ...
```

Knowing both keys doesn't change it either. With `UpdateHostKeys=yes` the client happily learned the ML-DSA key into `known_hosts` ("Learned new hostkey: MLDSA44-ED25519"), and the next connection still verified Ed25519. Only when `known_hosts` held nothing but the ML-DSA line did the client pick it.

That makes sense as a compatibility choice, and the key exchange was post-quantum the whole time. But the host key is what stops someone in the middle from pretending to be your server, and an attacker who can forge Ed25519 just offers Ed25519. A server that adds the new key and keeps the old ones protects nobody. Two fixes, and I did both. The servers stop serving anything but the ML-DSA key, and the client config pins it.

The pin has to go per host, not under `Host *`. GitHub, for one, doesn't offer it:

```
Unable to negotiate with 140.82.113.3 port 22: no matching host key type found.
Their offer: ssh-ed25519,ecdsa-sha2-nistp256,rsa-sha2-512,rsa-sha2-256,ssh-rsa
```

One more thing from reading the host keys: all three NixOS VMs served the same RSA and Ed25519 host keys. They were cloned from one template, and nobody had regenerated them. Their ML-DSA keys were distinct, because those were generated after the clone. Retiring the old keys fixed that too.

## The server side

On Debian 13, OpenSSH 10.6p2 is in `trixie-backports`. Backports aren't in unattended-upgrades' default origins, so the hosts also got an `Origins-Pattern` line, or they'd never take a backported OpenSSH security fix by themselves. The settings go in a drop-in:

```
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com
HostKeyAlgorithms ssh-mldsa44-ed25519
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519
```

sshd uses the first value it reads for most options, and Debian's `sshd_config` includes the drop-ins on its first line, so any drop-in that sorts earlier than yours quietly wins. `sshd -T` prints what will actually apply, and each host had to show exactly these lines before a reload.

Since a mistake here locks you out of a remote box, every Debian host got a dead-man switch first:

```
systemd-run --unit=ssh-pq-rollback --on-active=15min \
  /bin/sh -c 'rm -f /etc/ssh/sshd_config.d/05-post-quantum.conf; systemctl reload ssh'
```

The old session stayed open while a second connection logged in with the new key and ran something as root. Only then did the timer get cancelled. The order mattered too. New public keys went in next to the old ones, kex and host keys went post-quantum while Ed25519 user keys still worked, and the Ed25519 lines were deleted in a last pass once every new key had logged in. Downgrading needs care afterwards, because an sshd older than 10.6 doesn't know `ssh-mldsa44-ed25519` and refuses to start with those lines in its config. The drop-in has to go before the package does.

## The client that can't follow

The GUI client we'd been using is [Netcatty](https://github.com/binaricat/Netcatty). It talks SSH through the Node library [ssh2](https://github.com/mscdex/ssh2), which has no ML-KEM, no sntrup and no ML-DSA. Against a test server in post-quantum-only mode it fails with "no matching key exchange algorithm", and there's an [open issue](https://github.com/binaricat/Netcatty/issues/4636) about it. That also meant every session it had ever made used a classical key exchange, curve25519 in practice, so those were the recordings actually exposed to "decrypt later", not the ones from the terminal.

I could have kept an RSA-3072 lane open for it. RSA is the stopgap the advisory names, and ssh2 connected fine to my test server with an RSA-4096 key. We chose not to. Every lane you keep is one more thing an attacker can ask for, and Netcatty's local terminal can run the system `ssh` anyway. The Mac on the other end got Homebrew's OpenSSH 10.6p2, because macOS 27 ships 10.5p1, and 10.5 only knows the experimental variant of these keys under its `@openssh.com` name, which 10.6 refuses. One snag there: Homebrew's ssh was installed and `ssh -V` still said 10.5. `which -a ssh` listed `/usr/bin/ssh` first, because `/opt/homebrew/bin` wasn't on the login shell's PATH yet.

## Oracle wanted Ubuntu to stay Ubuntu

One server was an Oracle Cloud free-tier ARM instance on Ubuntu 24.04 with OpenSSH 9.6. No Ubuntu LTS has 10.6. 26.04 ships 10.2, and 10.6p2 is only in the development series. So it had to become Debian.

Oracle has a "Replace boot volume" action that swaps the OS and keeps the instance, but its [documentation](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/replacingbootvolume.htm) says the replacement must be the same Linux distribution. Terminating and recreating wasn't an option either, since free Ampere capacity is hard to get back once you let go of it. So the reinstall happened in place, from the running system. A small script fetches Debian's arm64 netboot kernel and initrd, adds a one-time GRUB entry with `console=ttyAMA0` and a fully automatic preseed that already carries the new host key and login key, and reboots into the installer. I watched it on Oracle's serial console through the OCI CLI. Community tools exist for this, but the GRUB entry plus preseed is about sixty lines and I wanted to know every one of them.

Before touching the real machine I ran the preseed in a local arm64 QEMU VM with UEFI, which got through unattended partitioning and the base system fine. It still broke on the real run. With backports in the target's apt sources during install, `openssh-common` from backports conflicted with the installer's package selection step and the installer stopped. I fixed it live over the serial console by taking backports out of the target's sources and letting the post-install script add them afterwards, then fixed the kit the same way. A boot volume backup was sitting there as the way back, but I didn't need it. The installer ran for about fourteen minutes, and the first login was over ML-KEM against an ML-DSA host key I had generated before the install, so there was no trust-on-first-use moment.

## Where it stands

Nine machines accept only ML-DSA hybrid user keys and serve only ML-DSA host keys, and I log in to each of them with an OpenSSH 10.6p2 client pinned to those algorithms. The Home Assistant box runs the official SSH add-on, which is OpenSSH 10.3 with no ML-DSA and no setting for algorithms, so it has an RSA-4096 key until the add-on moves to 10.6. Two hypervisors and a router are still waiting. If one of those goes wrong, the fix is someone at the keyboard, so they'll move when that's easy to arrange.

Looking back, the host key order surprised me most. Nothing failed or warned. The new key sat there looking like progress while every connection still checked the old one. If you've added an ML-DSA host key to a server and stopped there, run `ssh -v` against it and read the "Server host key" line.
