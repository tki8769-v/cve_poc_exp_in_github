# Update 2026-12-31
## CVE-2017-0144

- [https://github.com/CVE-2017-0144/CVE-2017-0144](https://github.com/CVE-2017-0144/CVE-2017-0144) : ![starts](https://img.shields.io/github/stars/CVE-2017-0144/CVE-2017-0144.svg) ![forks](https://img.shields.io/github/forks/CVE-2017-0144/CVE-2017-0144.svg)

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

- [https://github.com/Karitsu2281/honor400-dny-nx9-temp-root](https://github.com/Karitsu2281/honor400-dny-nx9-temp-root) : ![starts](https://img.shields.io/github/stars/Karitsu2281/honor400-dny-nx9-temp-root.svg) ![forks](https://img.shields.io/github/forks/Karitsu2281/honor400-dny-nx9-temp-root.svg)
