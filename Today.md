# Update 2026-12-23
## CVE-2020-29661

- [https://github.com/kellyelton/gillbreak](https://github.com/kellyelton/gillbreak) : ![starts](https://img.shields.io/github/stars/kellyelton/gillbreak.svg) ![forks](https://img.shields.io/github/forks/kellyelton/gillbreak.svg)

## CVE-2026-114015

- [https://github.com/huami1314/mloc](https://github.com/huami1314/mloc) : ![starts](https://img.shields.io/github/stars/huami1314/mloc.svg) ![forks](https://img.shields.io/github/forks/huami1314/mloc.svg)

## CVE-2026-143204
> In the Linux kernel, the following vulnerability has been resolved:

tcp: Do not allow buggy transitions between ehash and lhash2.

The following state transitions have long been a playground for
syzbot, and recently AI joined in, reporting a lot more bugs.

  * listen() + shutdown() + connect()
  * connect() + connect(AF_UNSPEC) + listen()

All the fix attempts would add more code to the fast path, which
is not worth it.

Instead of playing whack-a-mole with these edge-case bugs,
let&#x27;s disallow

- [https://github.com/zxcvbnm23333/CVE-2026-143204-honor-6.6.139-unprivileged](https://github.com/zxcvbnm23333/CVE-2026-143204-honor-6.6.139-unprivileged) : ![starts](https://img.shields.io/github/stars/zxcvbnm23333/CVE-2026-143204-honor-6.6.139-unprivileged.svg) ![forks](https://img.shields.io/github/forks/zxcvbnm23333/CVE-2026-143204-honor-6.6.139-unprivileged.svg)

## CVE-2026-146652

- [https://github.com/Structured-Faultline/CVE-2026-146652](https://github.com/Structured-Faultline/CVE-2026-146652) : ![starts](https://img.shields.io/github/stars/Structured-Faultline/CVE-2026-146652.svg) ![forks](https://img.shields.io/github/forks/Structured-Faultline/CVE-2026-146652.svg)

## CVE-2026-152979

- [https://github.com/neerazz/mcp-login-check](https://github.com/neerazz/mcp-login-check) : ![starts](https://img.shields.io/github/stars/neerazz/mcp-login-check.svg) ![forks](https://img.shields.io/github/forks/neerazz/mcp-login-check.svg)

## CVE-2026-156799

- [https://github.com/t3rm1nal666/CVE-2026-156799](https://github.com/t3rm1nal666/CVE-2026-156799) : ![starts](https://img.shields.io/github/stars/t3rm1nal666/CVE-2026-156799.svg) ![forks](https://img.shields.io/github/forks/t3rm1nal666/CVE-2026-156799.svg)

## CVE-2026-158251

- [https://github.com/googlesky/CVE-2026-158251](https://github.com/googlesky/CVE-2026-158251) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-158251.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-158251.svg)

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

- [https://github.com/cat-huahua/honor30pro-dehuawei](https://github.com/cat-huahua/honor30pro-dehuawei) : ![starts](https://img.shields.io/github/stars/cat-huahua/honor30pro-dehuawei.svg) ![forks](https://img.shields.io/github/forks/cat-huahua/honor30pro-dehuawei.svg)
- [https://github.com/viperulez/tcl-32s5k-root](https://github.com/viperulez/tcl-32s5k-root) : ![starts](https://img.shields.io/github/stars/viperulez/tcl-32s5k-root.svg) ![forks](https://img.shields.io/github/forks/viperulez/tcl-32s5k-root.svg)

## CVE-2026-77229

- [https://github.com/googlesky/CVE-2026-77229](https://github.com/googlesky/CVE-2026-77229) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-77229.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-77229.svg)
