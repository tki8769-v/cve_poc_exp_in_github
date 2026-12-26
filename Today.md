# Update 2026-12-26
## CVE-2016-5195

- [https://github.com/Snat87-M/sm-t210-dirtycow-root](https://github.com/Snat87-M/sm-t210-dirtycow-root) : ![starts](https://img.shields.io/github/stars/Snat87-M/sm-t210-dirtycow-root.svg) ![forks](https://img.shields.io/github/forks/Snat87-M/sm-t210-dirtycow-root.svg)

## CVE-2019-9053

- [https://github.com/Wingleszy/THM-Simple-CTF-walkthrough](https://github.com/Wingleszy/THM-Simple-CTF-walkthrough) : ![starts](https://img.shields.io/github/stars/Wingleszy/THM-Simple-CTF-walkthrough.svg) ![forks](https://img.shields.io/github/forks/Wingleszy/THM-Simple-CTF-walkthrough.svg)

## CVE-2026-127507

- [https://github.com/Skidware-osint-dc/CVE-2026-127507](https://github.com/Skidware-osint-dc/CVE-2026-127507) : ![starts](https://img.shields.io/github/stars/Skidware-osint-dc/CVE-2026-127507.svg) ![forks](https://img.shields.io/github/forks/Skidware-osint-dc/CVE-2026-127507.svg)

## CVE-2026-132450

- [https://github.com/OwenPawling/CVE-2026-132450](https://github.com/OwenPawling/CVE-2026-132450) : ![starts](https://img.shields.io/github/stars/OwenPawling/CVE-2026-132450.svg) ![forks](https://img.shields.io/github/forks/OwenPawling/CVE-2026-132450.svg)

## CVE-2026-142748

- [https://github.com/Keller-EC/CVE-2026-142748](https://github.com/Keller-EC/CVE-2026-142748) : ![starts](https://img.shields.io/github/stars/Keller-EC/CVE-2026-142748.svg) ![forks](https://img.shields.io/github/forks/Keller-EC/CVE-2026-142748.svg)

## CVE-2026-43494
> In the Linux kernel, the following vulnerability has been resolved:

net/rds: reset op_nents when zerocopy page pin fails

When iov_iter_get_pages2() fails in rds_message_zcopy_from_user(),
the pinned pages are released with put_page(), and
rm-&gt;data.op_mmp_znotifier is cleared.  But we fail to properly
clear rm-&gt;data.op_nents.

Later when rds_message_purge() is called from rds_sendmsg() the
cleanup loop iterates over the incorrectly non zero number of
op_nents and frees them again.

Fix this by 

- [https://github.com/Koshmare-Blossom/PinTheft-go](https://github.com/Koshmare-Blossom/PinTheft-go) : ![starts](https://img.shields.io/github/stars/Koshmare-Blossom/PinTheft-go.svg) ![forks](https://img.shields.io/github/forks/Koshmare-Blossom/PinTheft-go.svg)

## CVE-2026-72585

- [https://github.com/cipheryx/CVE-2026-72585-PoC](https://github.com/cipheryx/CVE-2026-72585-PoC) : ![starts](https://img.shields.io/github/stars/cipheryx/CVE-2026-72585-PoC.svg) ![forks](https://img.shields.io/github/forks/cipheryx/CVE-2026-72585-PoC.svg)
