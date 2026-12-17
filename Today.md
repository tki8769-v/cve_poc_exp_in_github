# Update 2026-12-17
## CVE-2017-0144

- [https://github.com/achrafzaryouh/CVE-2017-0144](https://github.com/achrafzaryouh/CVE-2017-0144) : ![starts](https://img.shields.io/github/stars/achrafzaryouh/CVE-2017-0144.svg) ![forks](https://img.shields.io/github/forks/achrafzaryouh/CVE-2017-0144.svg)

## CVE-2024-58258

- [https://github.com/mrserializer/CVE-2024-58258](https://github.com/mrserializer/CVE-2024-58258) : ![starts](https://img.shields.io/github/stars/mrserializer/CVE-2024-58258.svg) ![forks](https://img.shields.io/github/forks/mrserializer/CVE-2024-58258.svg)

## CVE-2025-1974

- [https://github.com/y0gesh-verma/Blackash-CVE-2025-1974](https://github.com/y0gesh-verma/Blackash-CVE-2025-1974) : ![starts](https://img.shields.io/github/stars/y0gesh-verma/Blackash-CVE-2025-1974.svg) ![forks](https://img.shields.io/github/forks/y0gesh-verma/Blackash-CVE-2025-1974.svg)

## CVE-2026-123890
> VMware vCenter contains an authentication bypass vulnerability in the VMware Directory Service.
Affected versions: 9.1.x (fixed in 9.1.1.0200); 9.0.x (fixed in 9.0.2.0200); 8.0 (fixed in 8.0 U3m); 5.x (fixed in 5.2.5).
Telco Cloud Platform 3.0, 4.x, 5.0.x, 5.1.x, 5.2 and Telco Cloud Infrastructure 3.0 are also affected (see KB463116).

- [https://github.com/boryslavdeputat/vcenter-auth-bypass-cve-2026-123890](https://github.com/boryslavdeputat/vcenter-auth-bypass-cve-2026-123890) : ![starts](https://img.shields.io/github/stars/boryslavdeputat/vcenter-auth-bypass-cve-2026-123890.svg) ![forks](https://img.shields.io/github/forks/boryslavdeputat/vcenter-auth-bypass-cve-2026-123890.svg)

## CVE-2026-127507

- [https://github.com/duy-31/CVE-2026-127507](https://github.com/duy-31/CVE-2026-127507) : ![starts](https://img.shields.io/github/stars/duy-31/CVE-2026-127507.svg) ![forks](https://img.shields.io/github/forks/duy-31/CVE-2026-127507.svg)

## CVE-2026-131524

- [https://github.com/pjcampbe11/asaftd-vpn-detection](https://github.com/pjcampbe11/asaftd-vpn-detection) : ![starts](https://img.shields.io/github/stars/pjcampbe11/asaftd-vpn-detection.svg) ![forks](https://img.shields.io/github/forks/pjcampbe11/asaftd-vpn-detection.svg)

## CVE-2026-142748

- [https://github.com/K3ysTr0K3R/CVE-2026-142748](https://github.com/K3ysTr0K3R/CVE-2026-142748) : ![starts](https://img.shields.io/github/stars/K3ysTr0K3R/CVE-2026-142748.svg) ![forks](https://img.shields.io/github/forks/K3ysTr0K3R/CVE-2026-142748.svg)

## CVE-2026-15976

- [https://github.com/elmatador27/cve-2026-15976-sglang-check](https://github.com/elmatador27/cve-2026-15976-sglang-check) : ![starts](https://img.shields.io/github/stars/elmatador27/cve-2026-15976-sglang-check.svg) ![forks](https://img.shields.io/github/forks/elmatador27/cve-2026-15976-sglang-check.svg)

## CVE-2026-88821

- [https://github.com/googlesky/CVE-2026-88821](https://github.com/googlesky/CVE-2026-88821) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-88821.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-88821.svg)

## CVE-2026-92728
> A heap out-of-bounds write flaw was found in GRUB2&#x27;s DNS response parser. In recv_hook() (grub-core/net/dns.c), the address array is allocated from the DNS answer count (ancount), but A/AAAA appends across CNAME-triggered reparses do not check that capacity. The power-of-two CNAME cycle detector can lag for non-power-of-two cycle periods, allowing naddresses to exceed ancount and write past the allocated heap buffer when GRUB performs DNS resolution during boot.

- [https://github.com/aniziki/grub2boot](https://github.com/aniziki/grub2boot) : ![starts](https://img.shields.io/github/stars/aniziki/grub2boot.svg) ![forks](https://img.shields.io/github/forks/aniziki/grub2boot.svg)

## CVE-2026-98260
> In the Linux kernel, the following vulnerability has been resolved:

exec: Cleanup POSIX timers right after de_thread()

A per-thread CPU timer holds a reference to the PID of the thread it is
attached to and, while it is armed, its node is queued in that thread&#x27;s
posix_cputimers. The task is looked up by that PID.

When a non-leader thread exec()s, de_thread() changes which task owns
that PID. pid_task(timer-&gt;it.cpu.pid, PIDTYPE_PID) then returns NULL,
but the node is still queued on tsk, which

- [https://github.com/cailuoli520/o3root](https://github.com/cailuoli520/o3root) : ![starts](https://img.shields.io/github/stars/cailuoli520/o3root.svg) ![forks](https://img.shields.io/github/forks/cailuoli520/o3root.svg)
