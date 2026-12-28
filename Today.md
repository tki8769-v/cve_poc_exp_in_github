# Update 2026-12-28
## CVE-2014-0160

- [https://github.com/Sinclair-293/CVE-2014-0160-Heart-Bleed](https://github.com/Sinclair-293/CVE-2014-0160-Heart-Bleed) : ![starts](https://img.shields.io/github/stars/Sinclair-293/CVE-2014-0160-Heart-Bleed.svg) ![forks](https://img.shields.io/github/forks/Sinclair-293/CVE-2014-0160-Heart-Bleed.svg)

## CVE-2014-6271

- [https://github.com/Sinclair-293/CVE_2014_6271-Shell-shock](https://github.com/Sinclair-293/CVE_2014_6271-Shell-shock) : ![starts](https://img.shields.io/github/stars/Sinclair-293/CVE_2014_6271-Shell-shock.svg) ![forks](https://img.shields.io/github/forks/Sinclair-293/CVE_2014_6271-Shell-shock.svg)

## CVE-2020-13151

- [https://github.com/muhammadhendro/CVE-2020-13151-](https://github.com/muhammadhendro/CVE-2020-13151-) : ![starts](https://img.shields.io/github/stars/muhammadhendro/CVE-2020-13151-.svg) ![forks](https://img.shields.io/github/forks/muhammadhendro/CVE-2020-13151-.svg)

## CVE-2021-44228

- [https://github.com/Xri0n/Log4Shell-LDAP-Lab](https://github.com/Xri0n/Log4Shell-LDAP-Lab) : ![starts](https://img.shields.io/github/stars/Xri0n/Log4Shell-LDAP-Lab.svg) ![forks](https://img.shields.io/github/forks/Xri0n/Log4Shell-LDAP-Lab.svg)
- [https://github.com/jamesrep/scan4log4j](https://github.com/jamesrep/scan4log4j) : ![starts](https://img.shields.io/github/stars/jamesrep/scan4log4j.svg) ![forks](https://img.shields.io/github/forks/jamesrep/scan4log4j.svg)

## CVE-2022-38694

- [https://github.com/GensOsOfc/oem-unlock](https://github.com/GensOsOfc/oem-unlock) : ![starts](https://img.shields.io/github/stars/GensOsOfc/oem-unlock.svg) ![forks](https://img.shields.io/github/forks/GensOsOfc/oem-unlock.svg)

## CVE-2025-20281

- [https://github.com/mister-utka/CVE-2025-20281-PoC](https://github.com/mister-utka/CVE-2025-20281-PoC) : ![starts](https://img.shields.io/github/stars/mister-utka/CVE-2025-20281-PoC.svg) ![forks](https://img.shields.io/github/forks/mister-utka/CVE-2025-20281-PoC.svg)

## CVE-2025-4517

- [https://github.com/Bl4ckD34thz/CVE-2025-4517-poc](https://github.com/Bl4ckD34thz/CVE-2025-4517-poc) : ![starts](https://img.shields.io/github/stars/Bl4ckD34thz/CVE-2025-4517-poc.svg) ![forks](https://img.shields.io/github/forks/Bl4ckD34thz/CVE-2025-4517-poc.svg)

## CVE-2026-105478

- [https://github.com/suce0155/CVE-2026-105478](https://github.com/suce0155/CVE-2026-105478) : ![starts](https://img.shields.io/github/stars/suce0155/CVE-2026-105478.svg) ![forks](https://img.shields.io/github/forks/suce0155/CVE-2026-105478.svg)

## CVE-2026-114938

- [https://github.com/shanon00/CVE-2026-114938-poc](https://github.com/shanon00/CVE-2026-114938-poc) : ![starts](https://img.shields.io/github/stars/shanon00/CVE-2026-114938-poc.svg) ![forks](https://img.shields.io/github/forks/shanon00/CVE-2026-114938-poc.svg)

## CVE-2026-132519
> An out-of-bounds write issue was addressed with improved bounds checking. This issue is fixed in Safari 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, visionOS 27.3. Processing maliciously crafted web content may lead to memory corruption.

- [https://github.com/0xbadbeeef/Safari-27.2.1-arw](https://github.com/0xbadbeeef/Safari-27.2.1-arw) : ![starts](https://img.shields.io/github/stars/0xbadbeeef/Safari-27.2.1-arw.svg) ![forks](https://img.shields.io/github/forks/0xbadbeeef/Safari-27.2.1-arw.svg)

## CVE-2026-1357

- [https://github.com/renadg0/CVE-2026-1357](https://github.com/renadg0/CVE-2026-1357) : ![starts](https://img.shields.io/github/stars/renadg0/CVE-2026-1357.svg) ![forks](https://img.shields.io/github/forks/renadg0/CVE-2026-1357.svg)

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

- [https://github.com/xkou/Pixel4XL-CVE143204](https://github.com/xkou/Pixel4XL-CVE143204) : ![starts](https://img.shields.io/github/stars/xkou/Pixel4XL-CVE143204.svg) ![forks](https://img.shields.io/github/forks/xkou/Pixel4XL-CVE143204.svg)

## CVE-2026-145930
> In the Linux kernel, the following vulnerability has been resolved:

tls: set the copy cursor before cloning plaintext

tls_sw_sendmsg_locked() copies into the open record by cloning space
with tls_clone_plaintext_msg() and filling it with
sk_msg_memcopy_from_iter(), which starts at sg.curr and sg.copybreak
as left by whatever last added to the record. The copy trusts other
paths to leave that cursor in the right state, and they have not.

Since commit d829e9c4112b (&quot;tls: convert to generic sk_m

- [https://github.com/MrDreamReal/Dirty-Wrap-CVE-2026-145930](https://github.com/MrDreamReal/Dirty-Wrap-CVE-2026-145930) : ![starts](https://img.shields.io/github/stars/MrDreamReal/Dirty-Wrap-CVE-2026-145930.svg) ![forks](https://img.shields.io/github/forks/MrDreamReal/Dirty-Wrap-CVE-2026-145930.svg)
- [https://github.com/Quaerendir/cve-2026-145930-dirtywrap-ktls-audit](https://github.com/Quaerendir/cve-2026-145930-dirtywrap-ktls-audit) : ![starts](https://img.shields.io/github/stars/Quaerendir/cve-2026-145930-dirtywrap-ktls-audit.svg) ![forks](https://img.shields.io/github/forks/Quaerendir/cve-2026-145930-dirtywrap-ktls-audit.svg)
- [https://github.com/sofa7320/CVE-2026-145930-for-nova6](https://github.com/sofa7320/CVE-2026-145930-for-nova6) : ![starts](https://img.shields.io/github/stars/sofa7320/CVE-2026-145930-for-nova6.svg) ![forks](https://img.shields.io/github/forks/sofa7320/CVE-2026-145930-for-nova6.svg)

## CVE-2026-145931
> In the Linux kernel, the following vulnerability has been resolved:

ntfs3: fix OOB write in attr_wof_frame_info()

In attr_wof_frame_info(), the offset-table read range for a nonresident
WofCompressedData stream is:

    u64 from = vbo[i] &amp; ~(u64)(PAGE_SIZE - 1);
    u64 to   = min(from + PAGE_SIZE, wof_size);
    ...
    ntfs_read_run(sbi, run, addr, from, to - from);

A crafted image sets WofCompressedData.nres.data_size to 0xfff while the
file is large enough to request frame 1024 (offset 0x

- [https://github.com/akiyamatsiyuki/CVE-2026-145931](https://github.com/akiyamatsiyuki/CVE-2026-145931) : ![starts](https://img.shields.io/github/stars/akiyamatsiyuki/CVE-2026-145931.svg) ![forks](https://img.shields.io/github/forks/akiyamatsiyuki/CVE-2026-145931.svg)

## CVE-2026-146299

- [https://github.com/AwesomeHyper/CVE-2026-146299](https://github.com/AwesomeHyper/CVE-2026-146299) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-146299.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-146299.svg)

## CVE-2026-147579
> AIO Sandbox through 1.11.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to skip API-key checks because the nginx static-file exemption regex matches $request_uri including the query string. Attackers can append ?x=.json to protected GET endpoints like /v1/file/download and /v1/shell/ws to read arbitrary files and obtain a gem user shell with passwordless sudo to root.

- [https://github.com/Teycir/agent-infra-sandbox-auth-bypass](https://github.com/Teycir/agent-infra-sandbox-auth-bypass) : ![starts](https://img.shields.io/github/stars/Teycir/agent-infra-sandbox-auth-bypass.svg) ![forks](https://img.shields.io/github/forks/Teycir/agent-infra-sandbox-auth-bypass.svg)

## CVE-2026-149118

- [https://github.com/Christbowel/CVE-2026-149118-POC](https://github.com/Christbowel/CVE-2026-149118-POC) : ![starts](https://img.shields.io/github/stars/Christbowel/CVE-2026-149118-POC.svg) ![forks](https://img.shields.io/github/forks/Christbowel/CVE-2026-149118-POC.svg)

## CVE-2026-160414

- [https://github.com/Christbowel/CVE-2026-160414-POC](https://github.com/Christbowel/CVE-2026-160414-POC) : ![starts](https://img.shields.io/github/stars/Christbowel/CVE-2026-160414-POC.svg) ![forks](https://img.shields.io/github/forks/Christbowel/CVE-2026-160414-POC.svg)

## CVE-2026-160591

- [https://github.com/evenomn/CVE-2026-160591](https://github.com/evenomn/CVE-2026-160591) : ![starts](https://img.shields.io/github/stars/evenomn/CVE-2026-160591.svg) ![forks](https://img.shields.io/github/forks/evenomn/CVE-2026-160591.svg)
- [https://github.com/superslop/CVE-2026-160591](https://github.com/superslop/CVE-2026-160591) : ![starts](https://img.shields.io/github/stars/superslop/CVE-2026-160591.svg) ![forks](https://img.shields.io/github/forks/superslop/CVE-2026-160591.svg)

## CVE-2026-160603

- [https://github.com/xiaobai718-ab/CVE-2026-160603](https://github.com/xiaobai718-ab/CVE-2026-160603) : ![starts](https://img.shields.io/github/stars/xiaobai718-ab/CVE-2026-160603.svg) ![forks](https://img.shields.io/github/forks/xiaobai718-ab/CVE-2026-160603.svg)

## CVE-2026-160639

- [https://github.com/googlesky/CVE-2026-160639](https://github.com/googlesky/CVE-2026-160639) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-160639.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-160639.svg)

## CVE-2026-160651

- [https://github.com/googlesky/CVE-2026-160651](https://github.com/googlesky/CVE-2026-160651) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-160651.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-160651.svg)

## CVE-2026-160661

- [https://github.com/superslop/CVE-2026-160661](https://github.com/superslop/CVE-2026-160661) : ![starts](https://img.shields.io/github/stars/superslop/CVE-2026-160661.svg) ![forks](https://img.shields.io/github/forks/superslop/CVE-2026-160661.svg)

## CVE-2026-160662

- [https://github.com/superslop/CVE-2026-160662](https://github.com/superslop/CVE-2026-160662) : ![starts](https://img.shields.io/github/stars/superslop/CVE-2026-160662.svg) ![forks](https://img.shields.io/github/forks/superslop/CVE-2026-160662.svg)

## CVE-2026-160697

- [https://github.com/googlesky/CVE-2026-160697](https://github.com/googlesky/CVE-2026-160697) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-160697.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-160697.svg)

## CVE-2026-25302
> Cryptographic Issue when processing non-ELF partitions, authentication and signature checks are bypassed, allowing unsigned or corrupted images to be mounted and processed.

- [https://github.com/plomens/fold6-toolsfv-unlock](https://github.com/plomens/fold6-toolsfv-unlock) : ![starts](https://img.shields.io/github/stars/plomens/fold6-toolsfv-unlock.svg) ![forks](https://img.shields.io/github/forks/plomens/fold6-toolsfv-unlock.svg)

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

- [https://github.com/sofa7320/CVE-2026-43499-for-nova6](https://github.com/sofa7320/CVE-2026-43499-for-nova6) : ![starts](https://img.shields.io/github/stars/sofa7320/CVE-2026-43499-for-nova6.svg) ![forks](https://img.shields.io/github/forks/sofa7320/CVE-2026-43499-for-nova6.svg)
- [https://github.com/ussct/reno8-gl603](https://github.com/ussct/reno8-gl603) : ![starts](https://img.shields.io/github/stars/ussct/reno8-gl603.svg) ![forks](https://img.shields.io/github/forks/ussct/reno8-gl603.svg)

## CVE-2026-80778
> In the Linux kernel, the following vulnerability has been resolved:

futex/pi: Reject cross-mm private futex owners

A private futex key borrows the waiter&#x27;s mm without taking an mm_users
reference. Nevertheless, attach_to_pi_owner() currently accepts an owner
from a different address space and copies the private key into the owner&#x27;s
PI state.

When that owner exits, exit_pi_state_list() uses the saved key to find the
hash bucket and acquires a reference to the waiter&#x27;s private hash. If the
last

- [https://github.com/AwesomeHyper/CVE-2026-80778](https://github.com/AwesomeHyper/CVE-2026-80778) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-80778.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-80778.svg)

## CVE-2026-87005
> linux-entra-sso is a browser plugin for Linux to SSO on Microsoft Entra ID. Prior to 1.10.2, the onBeforeSendHeaders handler in platform/firefox/js/platform-firefox.js uses startsWith to compare request URLs with Platform.SSO_URL for login.microsoftonline.com instead of validating the parsed origin. After a victim grants the Firefox extension host access covering an attacker-controlled look-alike origin and navigates to it, the prefix check accepts the request, passes the attacker&#x27;s URL to broke

- [https://github.com/squeeze440/linux-entra-sso-PoC](https://github.com/squeeze440/linux-entra-sso-PoC) : ![starts](https://img.shields.io/github/stars/squeeze440/linux-entra-sso-PoC.svg) ![forks](https://img.shields.io/github/forks/squeeze440/linux-entra-sso-PoC.svg)

## CVE-2026-87007
> fastCRW is a fast, lightweight Rust web scraper, crawler, and search API with an MCP server for AI agents. Prior to 0.30.0, crw-server applies crw_core::url_safety only to the caller-supplied URL before a request with renderJs:true enters the Chrome or LightPanda CDP rendering tiers in crates/crw-renderer/src/cdp.rs. The shared Page.navigate path then permits browser-followed redirects, script-driven navigations, and in-page requests to proceed without another destination check, so a caller can 

- [https://github.com/squeeze440/crw-PoC](https://github.com/squeeze440/crw-PoC) : ![starts](https://img.shields.io/github/stars/squeeze440/crw-PoC.svg) ![forks](https://img.shields.io/github/forks/squeeze440/crw-PoC.svg)

## CVE-2026-89746
> In the Linux kernel, the following vulnerability has been resolved:

tracing: Fix use-after-free with same-name named triggers

When two hist triggers on different events are registered with the same
name=, the second one reuses the first as named_data.  Both are added to
tr-&gt;hist_vars by save_hist_vars() during event_hist_trigger_parse(),
because save_hist_vars() is called before event_trigger_register() while
the named reuse is only detected later, in hist_register_trigger().

In the named-dat

- [https://github.com/AwesomeHyper/CVE-2026-89746](https://github.com/AwesomeHyper/CVE-2026-89746) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-89746.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-89746.svg)

## CVE-2026-98499
> In the Linux kernel, the following vulnerability has been resolved:

HID: wacom: fix OOB read in wacom_wac_pen_serial_enforce()

The &#x27;wacom_wac_pen_serial_enforce()&#x27; function may calculate and pass an
invalid offset to hid_field_extract(), resulting in memory reads at
incorrect addresses -- possibly beyond the end of the report.  If a
field in the HID descriptor lists more usages than its Report Count
actually reserves space for, the function&#x27;s inner &#x27;j&#x27; will walk past
the end of the field:

	fo

- [https://github.com/AwesomeHyper/CVE-2026-98499-ext](https://github.com/AwesomeHyper/CVE-2026-98499-ext) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-98499-ext.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-98499-ext.svg)

## CVE-2026-98937
> In the Linux kernel, the following vulnerability has been resolved:

perf/core: Check kernel access when kernel callchains are requested

perf_event_open() currently gates perf_allow_kernel() only on
!attr.exclude_kernel.

However, users can still request kernel callchain collection with
attr.exclude_callchain_kernel == 0 even when attr.exclude_kernel == 1.
That still requires kernel profiling privilege, but the existing check
does not enforce it.

Update the permission check to call perf_allow_

- [https://github.com/AwesomeHyper/CVE-2026-98937](https://github.com/AwesomeHyper/CVE-2026-98937) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-98937.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-98937.svg)

## CVE-2026-99163
> In the Linux kernel, the following vulnerability has been resolved:

tracing/histograms: Reject non-stacktrace fields for synthetic stacktrace fields

In check_synth_field(), when a synthetic event field is a stacktrace
(field-&gt;is_stack) and the histogram field is not a &quot;long[&quot; stacktrace
array, validation falls through to the generic size and signedness
comparison.

Because parse_synth_field() sets a stacktrace field&#x27;s type to
&quot;__data_loc unsigned long[]&quot;, its size is sizeof(u64) and
synth_fiel

- [https://github.com/AwesomeHyper/CVE-2026-99163](https://github.com/AwesomeHyper/CVE-2026-99163) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-99163.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-99163.svg)
