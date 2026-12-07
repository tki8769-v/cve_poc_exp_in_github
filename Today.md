# Update 2026-12-07
## CVE-2020-0452

- [https://github.com/Saral-09/cve-2020-0452-libexif-analysis](https://github.com/Saral-09/cve-2020-0452-libexif-analysis) : ![starts](https://img.shields.io/github/stars/Saral-09/cve-2020-0452-libexif-analysis.svg) ![forks](https://img.shields.io/github/forks/Saral-09/cve-2020-0452-libexif-analysis.svg)

## CVE-2025-29927

- [https://github.com/Tw0side/cve-2025-29927-lab](https://github.com/Tw0side/cve-2025-29927-lab) : ![starts](https://img.shields.io/github/stars/Tw0side/cve-2025-29927-lab.svg) ![forks](https://img.shields.io/github/forks/Tw0side/cve-2025-29927-lab.svg)

## CVE-2026-139978

- [https://github.com/capivara-research/CVE-2026-139978](https://github.com/capivara-research/CVE-2026-139978) : ![starts](https://img.shields.io/github/stars/capivara-research/CVE-2026-139978.svg) ![forks](https://img.shields.io/github/forks/capivara-research/CVE-2026-139978.svg)

## CVE-2026-145693

- [https://github.com/AmesianX/CVE-2026-145693-poc](https://github.com/AmesianX/CVE-2026-145693-poc) : ![starts](https://img.shields.io/github/stars/AmesianX/CVE-2026-145693-poc.svg) ![forks](https://img.shields.io/github/forks/AmesianX/CVE-2026-145693-poc.svg)

## CVE-2026-34724

- [https://github.com/achrafzaryouh/CVE-2026-34724](https://github.com/achrafzaryouh/CVE-2026-34724) : ![starts](https://img.shields.io/github/stars/achrafzaryouh/CVE-2026-34724.svg) ![forks](https://img.shields.io/github/forks/achrafzaryouh/CVE-2026-34724.svg)

## CVE-2026-35418

- [https://github.com/0xUnd3adBeef/CVE-2026-35418-rePOC](https://github.com/0xUnd3adBeef/CVE-2026-35418-rePOC) : ![starts](https://img.shields.io/github/stars/0xUnd3adBeef/CVE-2026-35418-rePOC.svg) ![forks](https://img.shields.io/github/forks/0xUnd3adBeef/CVE-2026-35418-rePOC.svg)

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

- [https://github.com/LeslieChou7/GhostLock-umi-mi10](https://github.com/LeslieChou7/GhostLock-umi-mi10) : ![starts](https://img.shields.io/github/stars/LeslieChou7/GhostLock-umi-mi10.svg) ![forks](https://img.shields.io/github/forks/LeslieChou7/GhostLock-umi-mi10.svg)

## CVE-2026-53362
> In the Linux kernel, the following vulnerability has been resolved:

ipv6: account for fraggap on the paged allocation path

In __ip6_append_data(), when the paged-allocation branch is taken
(MSG_MORE / NETIF_F_SG / large fraglen), alloclen and pagedlen are
computed as

	alloclen = fragheaderlen + transhdrlen;
	pagedlen = datalen - transhdrlen;

datalen already includes fraggap (datalen = length + fraggap). When
fraggap is non-zero, this is not the first skb and transhdrlen is zero.
The fraggap 

- [https://github.com/fax77829yz/CVE-2026-53362_ipv6_frag_escape](https://github.com/fax77829yz/CVE-2026-53362_ipv6_frag_escape) : ![starts](https://img.shields.io/github/stars/fax77829yz/CVE-2026-53362_ipv6_frag_escape.svg) ![forks](https://img.shields.io/github/forks/fax77829yz/CVE-2026-53362_ipv6_frag_escape.svg)

## CVE-2026-68548
> Algernon is a small self-contained pure-Go web server. Prior to version 1.17.10, Algernon&#x27;s URL-prefix authorization gate matches its protected prefixes (/admin, /repo, /data) with case-sensitive strings.HasPrefix, while the exact same raw req.URL.Path is later resolved against the filesystem. On case-insensitive filesystems (Windows NTFS — always; macOS APFS/HFS+ — default), a request for /Admin/secret.lua evades every protected-prefix check, falls through to the public-prefix accept branch, an

- [https://github.com/googlesky/CVE-2026-68548](https://github.com/googlesky/CVE-2026-68548) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-68548.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-68548.svg)

## CVE-2026-71851

- [https://github.com/nftboy07/illbloom-hunt](https://github.com/nftboy07/illbloom-hunt) : ![starts](https://img.shields.io/github/stars/nftboy07/illbloom-hunt.svg) ![forks](https://img.shields.io/github/forks/nftboy07/illbloom-hunt.svg)

## CVE-2026-81000
> In the Linux kernel, the following vulnerability has been resolved:

net: tun: bound receive headroom

tun_get_user() uses tun-&gt;align both as skb headroom and when choosing how
much packet data to keep linear. OVS can propagate an oversized headroom
request from another port to TUN or TAP.

When align is larger than the usable space in a one-page skb head,
SKB_MAX_HEAD(align) underflows and the result becomes negative when stored
in good_linear. That value later wraps when assigned to the size_t

- [https://github.com/achrafzaryouh/CVE-2026-81000](https://github.com/achrafzaryouh/CVE-2026-81000) : ![starts](https://img.shields.io/github/stars/achrafzaryouh/CVE-2026-81000.svg) ![forks](https://img.shields.io/github/forks/achrafzaryouh/CVE-2026-81000.svg)

## CVE-2026-83844

- [https://github.com/achrafzaryouh/CVE-2026-83844](https://github.com/achrafzaryouh/CVE-2026-83844) : ![starts](https://img.shields.io/github/stars/achrafzaryouh/CVE-2026-83844.svg) ![forks](https://img.shields.io/github/forks/achrafzaryouh/CVE-2026-83844.svg)

## CVE-2026-93295
> MISP contains a vulnerability in its background job dispatch mechanism that allows remote code execution as the web user. Background job arguments are passed directly as the argv of the CakePHP console process. CakePHP&#x27;s ShellDispatcher::_parsePaths() scans the entire argv for path switches (-app, --app, -working, --working, -root, --root, -webroot, --webroot) and uses the following element as the application root. The events/contact endpoint passes user-controlled fields (message and person) in

- [https://github.com/CXu0630/CVE-2026-93295_MISP_RCE_Proof-of-Concept](https://github.com/CXu0630/CVE-2026-93295_MISP_RCE_Proof-of-Concept) : ![starts](https://img.shields.io/github/stars/CXu0630/CVE-2026-93295_MISP_RCE_Proof-of-Concept.svg) ![forks](https://img.shields.io/github/forks/CXu0630/CVE-2026-93295_MISP_RCE_Proof-of-Concept.svg)

## CVE-2026-98260
> In the Linux kernel, the following vulnerability has been resolved:

exec: Cleanup POSIX timers right after de_thread()

A per-thread CPU timer holds a reference to the PID of the thread it is
attached to and, while it is armed, its node is queued in that thread&#x27;s
posix_cputimers. The task is looked up by that PID.

When a non-leader thread exec()s, de_thread() changes which task owns
that PID. pid_task(timer-&gt;it.cpu.pid, PIDTYPE_PID) then returns NULL,
but the node is still queued on tsk, which

- [https://github.com/Subtle-profound/ExtractKit](https://github.com/Subtle-profound/ExtractKit) : ![starts](https://img.shields.io/github/stars/Subtle-profound/ExtractKit.svg) ![forks](https://img.shields.io/github/forks/Subtle-profound/ExtractKit.svg)

## CVE-2026-98432
> In the Linux kernel, the following vulnerability has been resolved:

ipv4: free inet_opt and ireq_opt after an RCU grace period

tcp_v4_syn_recv_sock() transfers ownership of ireq-&gt;ireq_opt to the
child socket (newinet-&gt;inet_opt) without copying it.

Another cpu can concurrently process a retransmitted SYN for the same
request socket, and send a SYNACK from tcp_check_req().
tcp_v4_send_synack() and inet_csk_route_req() read ireq-&gt;ireq_opt
under rcu_read_lock() only, and ip_build_and_send_pkt() a

- [https://github.com/CaptainAI-Labs/CaptainAILAbs-LPE-CVE-2026-98432](https://github.com/CaptainAI-Labs/CaptainAILAbs-LPE-CVE-2026-98432) : ![starts](https://img.shields.io/github/stars/CaptainAI-Labs/CaptainAILAbs-LPE-CVE-2026-98432.svg) ![forks](https://img.shields.io/github/forks/CaptainAI-Labs/CaptainAILAbs-LPE-CVE-2026-98432.svg)
