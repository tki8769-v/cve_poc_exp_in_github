# Update 2026-12-25
## CVE-2016-4323

- [https://github.com/SpiralBL0CK/CVE-2016-4323](https://github.com/SpiralBL0CK/CVE-2016-4323) : ![starts](https://img.shields.io/github/stars/SpiralBL0CK/CVE-2016-4323.svg) ![forks](https://img.shields.io/github/forks/SpiralBL0CK/CVE-2016-4323.svg)

## CVE-2025-20700

- [https://github.com/srioo10/earshot](https://github.com/srioo10/earshot) : ![starts](https://img.shields.io/github/stars/srioo10/earshot.svg) ![forks](https://img.shields.io/github/forks/srioo10/earshot.svg)

## CVE-2026-159278

- [https://github.com/googlesky/CVE-2026-159278](https://github.com/googlesky/CVE-2026-159278) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-159278.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-159278.svg)

## CVE-2026-159651

- [https://github.com/ul0gic/anacron-check](https://github.com/ul0gic/anacron-check) : ![starts](https://img.shields.io/github/stars/ul0gic/anacron-check.svg) ![forks](https://img.shields.io/github/forks/ul0gic/anacron-check.svg)

## CVE-2026-25262
> Memory corruption while processing a crafted ELF file in the Primary Bootloader.

- [https://github.com/Amir1453/sh-03l-cve-2026-25262](https://github.com/Amir1453/sh-03l-cve-2026-25262) : ![starts](https://img.shields.io/github/stars/Amir1453/sh-03l-cve-2026-25262.svg) ![forks](https://img.shields.io/github/forks/Amir1453/sh-03l-cve-2026-25262.svg)

## CVE-2026-43499
> In the Linux kernel, the following vulnerability has been resolved:

rtmutex: Use waiter::task instead of current in remove_waiter()

remove_waiter() is used by the slowlock paths, but it is also used for
proxy-lock rollback in rt_mutex_start_proxy_lock() when invoked from
futex_requeue().

In the latter case waiter::task is not current, but remove_waiter()
operates on current for the dequeue operation. That results in several
problems:

  1) the rbtree dequeue happens without waiter::task::pi_l

- [https://github.com/zz1231me/ghostlock-a54x-CVE-2026-43499](https://github.com/zz1231me/ghostlock-a54x-CVE-2026-43499) : ![starts](https://img.shields.io/github/stars/zz1231me/ghostlock-a54x-CVE-2026-43499.svg) ![forks](https://img.shields.io/github/forks/zz1231me/ghostlock-a54x-CVE-2026-43499.svg)

## CVE-2026-71203

- [https://github.com/cipheryx/CVE-2026-71203-PoC](https://github.com/cipheryx/CVE-2026-71203-PoC) : ![starts](https://img.shields.io/github/stars/cipheryx/CVE-2026-71203-PoC.svg) ![forks](https://img.shields.io/github/forks/cipheryx/CVE-2026-71203-PoC.svg)

## CVE-2026-71204

- [https://github.com/cipheryx/CVE-2026-71204-PoC](https://github.com/cipheryx/CVE-2026-71204-PoC) : ![starts](https://img.shields.io/github/stars/cipheryx/CVE-2026-71204-PoC.svg) ![forks](https://img.shields.io/github/forks/cipheryx/CVE-2026-71204-PoC.svg)

## CVE-2026-71206

- [https://github.com/cipheryx/CVE-2026-71206-PoC](https://github.com/cipheryx/CVE-2026-71206-PoC) : ![starts](https://img.shields.io/github/stars/cipheryx/CVE-2026-71206-PoC.svg) ![forks](https://img.shields.io/github/forks/cipheryx/CVE-2026-71206-PoC.svg)

## CVE-2026-97935
> In the Linux kernel, the following vulnerability has been resolved:

tracing: Set the trace clock before registering the histogram trigger

hist_register_trigger() puts the trigger on the global named_triggers
list in cmd_ops-&gt;init(), and only then sets the trace clock:

	if (data-&gt;cmd_ops-&gt;init) {
		ret = data-&gt;cmd_ops-&gt;init(data);
		if (ret &lt; 0)
			goto out;
	}

	if (hist_data-&gt;enable_timestamps) {
		ret = tracing_set_clock(file-&gt;tr, hist_data-&gt;attrs-&gt;clock);
		if (ret) {
			hist_err(tr, HIST_

- [https://github.com/AwesomeHyper/CVE-2026-97935](https://github.com/AwesomeHyper/CVE-2026-97935) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-97935.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-97935.svg)
