# Update 2026-11-29
## CVE-2012-2982

- [https://github.com/YunesMa/CVE-2012-2982-PoC](https://github.com/YunesMa/CVE-2012-2982-PoC) : ![starts](https://img.shields.io/github/stars/YunesMa/CVE-2012-2982-PoC.svg) ![forks](https://img.shields.io/github/forks/YunesMa/CVE-2012-2982-PoC.svg)

## CVE-2017-11882

- [https://github.com/ugartificalg8djpg/SOC114-Phishing-Malware-Containment](https://github.com/ugartificalg8djpg/SOC114-Phishing-Malware-Containment) : ![starts](https://img.shields.io/github/stars/ugartificalg8djpg/SOC114-Phishing-Malware-Containment.svg) ![forks](https://img.shields.io/github/forks/ugartificalg8djpg/SOC114-Phishing-Malware-Containment.svg)

## CVE-2022-42889

- [https://github.com/Zhaoyi-Fan/text4shell-request-poc](https://github.com/Zhaoyi-Fan/text4shell-request-poc) : ![starts](https://img.shields.io/github/stars/Zhaoyi-Fan/text4shell-request-poc.svg) ![forks](https://img.shields.io/github/forks/Zhaoyi-Fan/text4shell-request-poc.svg)

## CVE-2024-3661

- [https://github.com/stevenhainley/frameeagle](https://github.com/stevenhainley/frameeagle) : ![starts](https://img.shields.io/github/stars/stevenhainley/frameeagle.svg) ![forks](https://img.shields.io/github/forks/stevenhainley/frameeagle.svg)

## CVE-2026-137907

- [https://github.com/googlesky/CVE-2026-137907](https://github.com/googlesky/CVE-2026-137907) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-137907.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-137907.svg)

## CVE-2026-138154

- [https://github.com/drbloop2000/Postal2-RCE](https://github.com/drbloop2000/Postal2-RCE) : ![starts](https://img.shields.io/github/stars/drbloop2000/Postal2-RCE.svg) ![forks](https://img.shields.io/github/forks/drbloop2000/Postal2-RCE.svg)

## CVE-2026-43366
> In the Linux kernel, the following vulnerability has been resolved:

io_uring/kbuf: check if target buffer list is still legacy on recycle

There&#x27;s a gap between when the buffer was grabbed and when it
potentially gets recycled, where if the list is empty, someone could&#x27;ve
upgraded it to a ring provided type. This can happen if the request
is forced via io-wq. The legacy recycling is missing checking if the
buffer_list still exists, and if it&#x27;s of the correct type. Add those
checks.

- [https://github.com/hiighbob/yoc-probe](https://github.com/hiighbob/yoc-probe) : ![starts](https://img.shields.io/github/stars/hiighbob/yoc-probe.svg) ![forks](https://img.shields.io/github/forks/hiighbob/yoc-probe.svg)

## CVE-2026-99491
> In the Linux kernel, the following vulnerability has been resolved:

HID: wacom: Fix Use-After-Free in wacom_intuos_pad

wacom_intuos_pad() accesses wacom-&gt;shared-&gt;touch_input locklessly
inside the interrupt handler context.  If the Touch sibling device
is disconnected, wacom_remove_shared_data() clears &#x27;touch_input&#x27;
outside any lock, creating a Time-of-Check to Time-of-Use (TOCTOU)
race condition where a preempted reader in interrupt context
dereferences the freed pointer, leading to a Use-Afte

- [https://github.com/jing032-ai/pd2505-oneroot](https://github.com/jing032-ai/pd2505-oneroot) : ![starts](https://img.shields.io/github/stars/jing032-ai/pd2505-oneroot.svg) ![forks](https://img.shields.io/github/forks/jing032-ai/pd2505-oneroot.svg)
