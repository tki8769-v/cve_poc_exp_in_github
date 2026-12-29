# Update 2026-12-29
## CVE-2019-8601

- [https://github.com/ziad626/My_Exploit_CVE-2019-8601](https://github.com/ziad626/My_Exploit_CVE-2019-8601) : ![starts](https://img.shields.io/github/stars/ziad626/My_Exploit_CVE-2019-8601.svg) ![forks](https://img.shields.io/github/forks/ziad626/My_Exploit_CVE-2019-8601.svg)

## CVE-2021-1675

- [https://github.com/rolodex1987/windows-spooler-mitigation](https://github.com/rolodex1987/windows-spooler-mitigation) : ![starts](https://img.shields.io/github/stars/rolodex1987/windows-spooler-mitigation.svg) ![forks](https://img.shields.io/github/forks/rolodex1987/windows-spooler-mitigation.svg)

## CVE-2021-1905

- [https://github.com/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell](https://github.com/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell) : ![starts](https://img.shields.io/github/stars/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell.svg) ![forks](https://img.shields.io/github/forks/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell.svg)

## CVE-2021-44832

- [https://github.com/Amansinghrawat42/log4j](https://github.com/Amansinghrawat42/log4j) : ![starts](https://img.shields.io/github/stars/Amansinghrawat42/log4j.svg) ![forks](https://img.shields.io/github/forks/Amansinghrawat42/log4j.svg)

## CVE-2023-25690

- [https://github.com/scale-org-A/CVE-2023-25690_lab](https://github.com/scale-org-A/CVE-2023-25690_lab) : ![starts](https://img.shields.io/github/stars/scale-org-A/CVE-2023-25690_lab.svg) ![forks](https://img.shields.io/github/forks/scale-org-A/CVE-2023-25690_lab.svg)

## CVE-2024-0044

- [https://github.com/founder4/cve-2024-0044-coloros](https://github.com/founder4/cve-2024-0044-coloros) : ![starts](https://img.shields.io/github/stars/founder4/cve-2024-0044-coloros.svg) ![forks](https://img.shields.io/github/forks/founder4/cve-2024-0044-coloros.svg)

## CVE-2024-3400

- [https://github.com/FixMyFox/cve-2024-3400-quiz](https://github.com/FixMyFox/cve-2024-3400-quiz) : ![starts](https://img.shields.io/github/stars/FixMyFox/cve-2024-3400-quiz.svg) ![forks](https://img.shields.io/github/forks/FixMyFox/cve-2024-3400-quiz.svg)

## CVE-2025-24071

- [https://github.com/00x777/CVE-2025-24071](https://github.com/00x777/CVE-2025-24071) : ![starts](https://img.shields.io/github/stars/00x777/CVE-2025-24071.svg) ![forks](https://img.shields.io/github/forks/00x777/CVE-2025-24071.svg)

## CVE-2025-39964
> In the Linux kernel, the following vulnerability has been resolved:

crypto: af_alg - Disallow concurrent writes in af_alg_sendmsg

Issuing two writes to the same af_alg socket is bogus as the
data will be interleaved in an unpredictable fashion.  Furthermore,
concurrent writes may create inconsistencies in the internal
socket state.

Disallow this by adding a new ctx-&gt;write field that indiciates
exclusive ownership for writing.

- [https://github.com/daodaoshao/CVE-2025-39964-centos7-escape](https://github.com/daodaoshao/CVE-2025-39964-centos7-escape) : ![starts](https://img.shields.io/github/stars/daodaoshao/CVE-2025-39964-centos7-escape.svg) ![forks](https://img.shields.io/github/forks/daodaoshao/CVE-2025-39964-centos7-escape.svg)

## CVE-2025-5548

- [https://github.com/saulftw/stack-bof-freefloat-cve-2025-5548](https://github.com/saulftw/stack-bof-freefloat-cve-2025-5548) : ![starts](https://img.shields.io/github/stars/saulftw/stack-bof-freefloat-cve-2025-5548.svg) ![forks](https://img.shields.io/github/forks/saulftw/stack-bof-freefloat-cve-2025-5548.svg)

## CVE-2025-61882

- [https://github.com/siddu7575/CVE-2025-61882-CVE-2025-61884](https://github.com/siddu7575/CVE-2025-61882-CVE-2025-61884) : ![starts](https://img.shields.io/github/stars/siddu7575/CVE-2025-61882-CVE-2025-61884.svg) ![forks](https://img.shields.io/github/forks/siddu7575/CVE-2025-61882-CVE-2025-61884.svg)

## CVE-2026-111182
> Affects orjson 2.0.10 through 3.13.0. orjson.loads() caches JSON object keys by their 64-bit hashes. Releases beginning with 3.10.6 use XXH3, while earlier releases use WyHash or AHash; none of these hash functions are cryptographically secure. In all affected versions, the decoder reuses a cached key on a hash match without comparing the key strings. An attacker can supply a colliding key and thus poison the cache, causing the decoder to assign a value to the wrong field within the same documen

- [https://github.com/Kirill89/orjson-cve-2026-111182-lab](https://github.com/Kirill89/orjson-cve-2026-111182-lab) : ![starts](https://img.shields.io/github/stars/Kirill89/orjson-cve-2026-111182-lab.svg) ![forks](https://img.shields.io/github/forks/Kirill89/orjson-cve-2026-111182-lab.svg)

## CVE-2026-113824

- [https://github.com/marciomendes-cmd/CVE-2026-113824-microsoft-clarity](https://github.com/marciomendes-cmd/CVE-2026-113824-microsoft-clarity) : ![starts](https://img.shields.io/github/stars/marciomendes-cmd/CVE-2026-113824-microsoft-clarity.svg) ![forks](https://img.shields.io/github/forks/marciomendes-cmd/CVE-2026-113824-microsoft-clarity.svg)

## CVE-2026-113929
> A logic issue was addressed with improved checks. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. An app may be able to gain root privileges.

- [https://github.com/dragonkeep/CVE-2026-113929](https://github.com/dragonkeep/CVE-2026-113929) : ![starts](https://img.shields.io/github/stars/dragonkeep/CVE-2026-113929.svg) ![forks](https://img.shields.io/github/forks/dragonkeep/CVE-2026-113929.svg)

## CVE-2026-114015

- [https://github.com/nhutHao05/mdm-mitm-windows-assets](https://github.com/nhutHao05/mdm-mitm-windows-assets) : ![starts](https://img.shields.io/github/stars/nhutHao05/mdm-mitm-windows-assets.svg) ![forks](https://img.shields.io/github/forks/nhutHao05/mdm-mitm-windows-assets.svg)

## CVE-2026-114938

- [https://github.com/CG-Security/java4shell-audit-tools](https://github.com/CG-Security/java4shell-audit-tools) : ![starts](https://img.shields.io/github/stars/CG-Security/java4shell-audit-tools.svg) ![forks](https://img.shields.io/github/forks/CG-Security/java4shell-audit-tools.svg)

## CVE-2026-120028

- [https://github.com/superslop/CVE-2026-120028](https://github.com/superslop/CVE-2026-120028) : ![starts](https://img.shields.io/github/stars/superslop/CVE-2026-120028.svg) ![forks](https://img.shields.io/github/forks/superslop/CVE-2026-120028.svg)

## CVE-2026-120029

- [https://github.com/superslop/CVE-2026-120029](https://github.com/superslop/CVE-2026-120029) : ![starts](https://img.shields.io/github/stars/superslop/CVE-2026-120029.svg) ![forks](https://img.shields.io/github/forks/superslop/CVE-2026-120029.svg)

## CVE-2026-127227
> A flaw was found in Keycloak. When completing an identity provider broker login flow, Keycloak records that the flow was finished in the authentication session without tracking which user completed it. A remote attacker with a valid brokered account can manipulate the active user in the session to bypass authentication, allowing them to log in as any local user—including realm administrators—without requiring the victim&#x27;s password or multi-factor authentication (MFA).

- [https://github.com/majinet/CVE-2026-127227](https://github.com/majinet/CVE-2026-127227) : ![starts](https://img.shields.io/github/stars/majinet/CVE-2026-127227.svg) ![forks](https://img.shields.io/github/forks/majinet/CVE-2026-127227.svg)

## CVE-2026-132470
> A memory initialization issue was addressed with improved memory handling. This issue is fixed in HomeView Software Version 27.3, iOS 26.7.4 and iPadOS 26.7.4, iOS 27.3 and iPadOS 27.3, macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4, tvOS 27.3, visionOS 27.3, watchOS 27.3. An app may be able to disclose kernel memory.

- [https://github.com/ecc521/CVE-2026-132470](https://github.com/ecc521/CVE-2026-132470) : ![starts](https://img.shields.io/github/stars/ecc521/CVE-2026-132470.svg) ![forks](https://img.shields.io/github/forks/ecc521/CVE-2026-132470.svg)

## CVE-2026-140097
> Vite is a frontend tooling framework for JavaScript. From 4.0.0 until 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7 in Vite, and prior to 1.5.1 in vite-plus, a network-exposed development server embeds request-derived module identifiers from the __vite-browser-external:&lt;suffix&gt; and __vite-optional-peer-dep:&lt;suffix&gt; virtual modules into trusted generated JavaScript without escaping. A remote unauthenticated attacker can inject an import that adds an outside file to the server.fs module allow list and can

- [https://github.com/ashrafzaryouh/CVE-2026-140097](https://github.com/ashrafzaryouh/CVE-2026-140097) : ![starts](https://img.shields.io/github/stars/ashrafzaryouh/CVE-2026-140097.svg) ![forks](https://img.shields.io/github/forks/ashrafzaryouh/CVE-2026-140097.svg)

## CVE-2026-141323

- [https://github.com/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc](https://github.com/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc) : ![starts](https://img.shields.io/github/stars/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc.svg) ![forks](https://img.shields.io/github/forks/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc.svg)

## CVE-2026-141600
> CyberPanel 2.4.2 before 3.0.12 contains an OS command injection vulnerability in the AI Scanner worker file API in aiScanner/api.py that allows holders of a scan file-access token or scanner API key to execute shell commands. Attackers can supply a path containing double quotes and command substitution to the list, content, or file handlers, bypassing secure_path_check and running commands as the website&#x27;s Linux user.

- [https://github.com/shalithamadhuwantha/CVE-2026-141600](https://github.com/shalithamadhuwantha/CVE-2026-141600) : ![starts](https://img.shields.io/github/stars/shalithamadhuwantha/CVE-2026-141600.svg) ![forks](https://img.shields.io/github/forks/shalithamadhuwantha/CVE-2026-141600.svg)

## CVE-2026-142383
> An improper limitation of a pathname to a restricted directory (&#x27;path traversal&#x27;) vulnerability in Fortinet FortiWeb 8.0.2 through 8.0.5, FortiWeb 7.6.5 through 7.6.9, FortiWeb 7.4.10 through 7.4.13, FortiWeb 7.2.12 may allow a remote unauthenticated attacker to bypass the authentication and execute any requests as an administrator.

- [https://github.com/Christbowel/fortiweb2admin](https://github.com/Christbowel/fortiweb2admin) : ![starts](https://img.shields.io/github/stars/Christbowel/fortiweb2admin.svg) ![forks](https://img.shields.io/github/forks/Christbowel/fortiweb2admin.svg)

## CVE-2026-143222
> In the Linux kernel, the following vulnerability has been resolved:

af_unix: Remove gc_in_progress check in unix_peek_fpl().

unix_vertex_dead() and unix_peek_fpl() are synchronised
with unix_peek_seq to prevent GC from purging a live
socket&#x27;s recvq.

unix_peek_fpl() skips the synchronisation if gc_in_progress
is false.

However, on weakly ordered arch, GC might have already
started working while the write to gc_in_progress is
buffered.

This does not occur on x86.

This is an unlikely path tha

- [https://github.com/AwesomeHyper/CVE-2026-143222](https://github.com/AwesomeHyper/CVE-2026-143222) : ![starts](https://img.shields.io/github/stars/AwesomeHyper/CVE-2026-143222.svg) ![forks](https://img.shields.io/github/forks/AwesomeHyper/CVE-2026-143222.svg)

## CVE-2026-145930
> In the Linux kernel, the following vulnerability has been resolved:

tls: set the copy cursor before cloning plaintext

tls_sw_sendmsg_locked() copies into the open record by cloning space
with tls_clone_plaintext_msg() and filling it with
sk_msg_memcopy_from_iter(), which starts at sg.curr and sg.copybreak
as left by whatever last added to the record. The copy trusts other
paths to leave that cursor in the right state, and they have not.

Since commit d829e9c4112b (&quot;tls: convert to generic sk_m

- [https://github.com/K3ysTr0K3R/CVE-2026-145930](https://github.com/K3ysTr0K3R/CVE-2026-145930) : ![starts](https://img.shields.io/github/stars/K3ysTr0K3R/CVE-2026-145930.svg) ![forks](https://img.shields.io/github/forks/K3ysTr0K3R/CVE-2026-145930.svg)

## CVE-2026-154827
> Monoscope before 0.6.32 contains an SQL injection vulnerability in the unauthenticated GET /chart_data_shot endpoint that allows remote attackers to run arbitrary SQL via the query_sql parameter. Attackers can supply crafted SQL that executes unparameterized without project_id scoping to read logs, spans, metrics, and other data of every tenant.

- [https://github.com/Keller-EC/CVE-2026-154827](https://github.com/Keller-EC/CVE-2026-154827) : ![starts](https://img.shields.io/github/stars/Keller-EC/CVE-2026-154827.svg) ![forks](https://img.shields.io/github/forks/Keller-EC/CVE-2026-154827.svg)

## CVE-2026-159417

- [https://github.com/jennofrie/CVE-2026-159417](https://github.com/jennofrie/CVE-2026-159417) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-159417.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-159417.svg)

## CVE-2026-159420

- [https://github.com/jennofrie/CVE-2026-159420](https://github.com/jennofrie/CVE-2026-159420) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-159420.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-159420.svg)

## CVE-2026-159421

- [https://github.com/jennofrie/CVE-2026-159421](https://github.com/jennofrie/CVE-2026-159421) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-159421.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-159421.svg)

## CVE-2026-160219

- [https://github.com/jennofrie/CVE-2026-160219](https://github.com/jennofrie/CVE-2026-160219) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160219.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160219.svg)

## CVE-2026-160237

- [https://github.com/jennofrie/CVE-2026-160237](https://github.com/jennofrie/CVE-2026-160237) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160237.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160237.svg)

## CVE-2026-160445

- [https://github.com/jennofrie/CVE-2026-160445](https://github.com/jennofrie/CVE-2026-160445) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160445.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160445.svg)

## CVE-2026-160446

- [https://github.com/jennofrie/CVE-2026-160446](https://github.com/jennofrie/CVE-2026-160446) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160446.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160446.svg)

## CVE-2026-160551

- [https://github.com/jennofrie/CVE-2026-160551](https://github.com/jennofrie/CVE-2026-160551) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160551.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160551.svg)

## CVE-2026-160552

- [https://github.com/jennofrie/CVE-2026-160552](https://github.com/jennofrie/CVE-2026-160552) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160552.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160552.svg)

## CVE-2026-160553

- [https://github.com/jennofrie/CVE-2026-160553](https://github.com/jennofrie/CVE-2026-160553) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160553.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160553.svg)

## CVE-2026-160554

- [https://github.com/jennofrie/CVE-2026-160554](https://github.com/jennofrie/CVE-2026-160554) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160554.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160554.svg)

## CVE-2026-160555

- [https://github.com/jennofrie/CVE-2026-160555](https://github.com/jennofrie/CVE-2026-160555) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160555.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160555.svg)

## CVE-2026-160556

- [https://github.com/jennofrie/CVE-2026-160556](https://github.com/jennofrie/CVE-2026-160556) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160556.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160556.svg)

## CVE-2026-160557

- [https://github.com/jennofrie/CVE-2026-160557](https://github.com/jennofrie/CVE-2026-160557) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160557.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160557.svg)

## CVE-2026-160558

- [https://github.com/jennofrie/CVE-2026-160558](https://github.com/jennofrie/CVE-2026-160558) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160558.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160558.svg)

## CVE-2026-160559

- [https://github.com/jennofrie/CVE-2026-160559](https://github.com/jennofrie/CVE-2026-160559) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160559.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160559.svg)

## CVE-2026-160560

- [https://github.com/jennofrie/CVE-2026-160560](https://github.com/jennofrie/CVE-2026-160560) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160560.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160560.svg)

## CVE-2026-160561

- [https://github.com/jennofrie/CVE-2026-160561](https://github.com/jennofrie/CVE-2026-160561) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160561.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160561.svg)

## CVE-2026-160591

- [https://github.com/Quaerendir/cve-2026-160591-vim-audit](https://github.com/Quaerendir/cve-2026-160591-vim-audit) : ![starts](https://img.shields.io/github/stars/Quaerendir/cve-2026-160591-vim-audit.svg) ![forks](https://img.shields.io/github/forks/Quaerendir/cve-2026-160591-vim-audit.svg)

## CVE-2026-160838

- [https://github.com/jennofrie/CVE-2026-160838](https://github.com/jennofrie/CVE-2026-160838) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160838.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160838.svg)

## CVE-2026-160839

- [https://github.com/jennofrie/CVE-2026-160839](https://github.com/jennofrie/CVE-2026-160839) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160839.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160839.svg)

## CVE-2026-160840

- [https://github.com/jennofrie/CVE-2026-160840-PoC](https://github.com/jennofrie/CVE-2026-160840-PoC) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160840-PoC.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160840-PoC.svg)

## CVE-2026-160845

- [https://github.com/jennofrie/CVE-2026-160845](https://github.com/jennofrie/CVE-2026-160845) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160845.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160845.svg)

## CVE-2026-160846

- [https://github.com/jennofrie/CVE-2026-160846](https://github.com/jennofrie/CVE-2026-160846) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160846.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160846.svg)

## CVE-2026-160850

- [https://github.com/im0xfay/CVE-2026-160850](https://github.com/im0xfay/CVE-2026-160850) : ![starts](https://img.shields.io/github/stars/im0xfay/CVE-2026-160850.svg) ![forks](https://img.shields.io/github/forks/im0xfay/CVE-2026-160850.svg)

## CVE-2026-160887

- [https://github.com/googlesky/CVE-2026-160887](https://github.com/googlesky/CVE-2026-160887) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-160887.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-160887.svg)

## CVE-2026-161174

- [https://github.com/ph0neh0me/CVE-2026-161174](https://github.com/ph0neh0me/CVE-2026-161174) : ![starts](https://img.shields.io/github/stars/ph0neh0me/CVE-2026-161174.svg) ![forks](https://img.shields.io/github/forks/ph0neh0me/CVE-2026-161174.svg)

## CVE-2026-161211

- [https://github.com/googlesky/CVE-2026-161211](https://github.com/googlesky/CVE-2026-161211) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-161211.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-161211.svg)

## CVE-2026-161355

- [https://github.com/googlesky/CVE-2026-161355](https://github.com/googlesky/CVE-2026-161355) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-161355.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-161355.svg)

## CVE-2026-161581

- [https://github.com/xiaobai718-ab/CVE-2026-161581](https://github.com/xiaobai718-ab/CVE-2026-161581) : ![starts](https://img.shields.io/github/stars/xiaobai718-ab/CVE-2026-161581.svg) ![forks](https://img.shields.io/github/forks/xiaobai718-ab/CVE-2026-161581.svg)

## CVE-2026-161582

- [https://github.com/xiaobai718-ab/CVE-2026-161582](https://github.com/xiaobai718-ab/CVE-2026-161582) : ![starts](https://img.shields.io/github/stars/xiaobai718-ab/CVE-2026-161582.svg) ![forks](https://img.shields.io/github/forks/xiaobai718-ab/CVE-2026-161582.svg)

## CVE-2026-18768
> A local low privileged attacker can access arbitrary physical memory or define its mapping via TcRouter.sys because of exposed IOCTL function calls resulting in a full compromise of the affected devices.

- [https://github.com/sethshultz/tcrouter-cve-2026-18768-analysis](https://github.com/sethshultz/tcrouter-cve-2026-18768-analysis) : ![starts](https://img.shields.io/github/stars/sethshultz/tcrouter-cve-2026-18768-analysis.svg) ![forks](https://img.shields.io/github/forks/sethshultz/tcrouter-cve-2026-18768-analysis.svg)

## CVE-2026-25302
> Cryptographic Issue when processing non-ELF partitions, authentication and signature checks are bypassed, allowing unsigned or corrupted images to be mounted and processed.

- [https://github.com/InformatiquePro/Unlock_Samsung](https://github.com/InformatiquePro/Unlock_Samsung) : ![starts](https://img.shields.io/github/stars/InformatiquePro/Unlock_Samsung.svg) ![forks](https://img.shields.io/github/forks/InformatiquePro/Unlock_Samsung.svg)

## CVE-2026-3494
> In MariaDB server version through 11.8.5, when server audit plugin is enabled with server_audit_events variable configured with QUERY_DCL, QUERY_DDL, or QUERY_DML filtering, if an authenticated database user invokes a SQL statement prefixed with double-hyphen (—) or hash (#) style comments, the statement is not logged.

- [https://github.com/Kelnor/CVE-2026-3494_Verification](https://github.com/Kelnor/CVE-2026-3494_Verification) : ![starts](https://img.shields.io/github/stars/Kelnor/CVE-2026-3494_Verification.svg) ![forks](https://img.shields.io/github/forks/Kelnor/CVE-2026-3494_Verification.svg)

## CVE-2026-35628

- [https://github.com/GaelzinLucky/CVE-2026-35628-Demon-Atack](https://github.com/GaelzinLucky/CVE-2026-35628-Demon-Atack) : ![starts](https://img.shields.io/github/stars/GaelzinLucky/CVE-2026-35628-Demon-Atack.svg) ![forks](https://img.shields.io/github/forks/GaelzinLucky/CVE-2026-35628-Demon-Atack.svg)

## CVE-2026-43284
> In the Linux kernel, the following vulnerability has been resolved:

xfrm: esp: avoid in-place decrypt on shared skb frags

MSG_SPLICE_PAGES can attach pages from a pipe directly to an skb. TCP
marks such skbs with SKBFL_SHARED_FRAG after skb_splice_from_iter(),
so later paths that may modify packet data can first make a private
copy. The IPv4/IPv6 datagram append paths did not set this flag when
splicing pages into UDP skbs.

That leaves an ESP-in-UDP packet made from shared pipe pages looking


- [https://github.com/shini159/vivo-iqoo-root-kernel-lt-6.6.138](https://github.com/shini159/vivo-iqoo-root-kernel-lt-6.6.138) : ![starts](https://img.shields.io/github/stars/shini159/vivo-iqoo-root-kernel-lt-6.6.138.svg) ![forks](https://img.shields.io/github/forks/shini159/vivo-iqoo-root-kernel-lt-6.6.138.svg)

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

- [https://github.com/NaOH3326/IQOO3-IQOONeo6SE-ROOT](https://github.com/NaOH3326/IQOO3-IQOONeo6SE-ROOT) : ![starts](https://img.shields.io/github/stars/NaOH3326/IQOO3-IQOONeo6SE-ROOT.svg) ![forks](https://img.shields.io/github/forks/NaOH3326/IQOO3-IQOONeo6SE-ROOT.svg)
- [https://github.com/moepr/ghostlock-n981u](https://github.com/moepr/ghostlock-n981u) : ![starts](https://img.shields.io/github/stars/moepr/ghostlock-n981u.svg) ![forks](https://img.shields.io/github/forks/moepr/ghostlock-n981u.svg)
- [https://github.com/xulubin/ghostlock-research](https://github.com/xulubin/ghostlock-research) : ![starts](https://img.shields.io/github/stars/xulubin/ghostlock-research.svg) ![forks](https://img.shields.io/github/forks/xulubin/ghostlock-research.svg)

## CVE-2026-50023

- [https://github.com/pavanchow/CVE-2026-50023](https://github.com/pavanchow/CVE-2026-50023) : ![starts](https://img.shields.io/github/stars/pavanchow/CVE-2026-50023.svg) ![forks](https://img.shields.io/github/forks/pavanchow/CVE-2026-50023.svg)

## CVE-2026-84255

- [https://github.com/Mushr00w/CVE-2026-84255](https://github.com/Mushr00w/CVE-2026-84255) : ![starts](https://img.shields.io/github/stars/Mushr00w/CVE-2026-84255.svg) ![forks](https://img.shields.io/github/forks/Mushr00w/CVE-2026-84255.svg)
- [https://github.com/dan-codeScript/CVE-2026-84255](https://github.com/dan-codeScript/CVE-2026-84255) : ![starts](https://img.shields.io/github/stars/dan-codeScript/CVE-2026-84255.svg) ![forks](https://img.shields.io/github/forks/dan-codeScript/CVE-2026-84255.svg)

## CVE-2026-86999
> Supernote (Unofficial) is an Obsidian community plugin that integrates Supernote devices with Obsidian vaults. Prior to 3.0.2-beta.25, the device auto-sync workflow accepts a device-controlled uri field from the unauthenticated local HTTP directory listing without ensuring that it matches the separately validated name field. scanDeviceSupernoteTree() accepts the entry based on name, while deviceUriToVaultPath() preserves dot-dot path segments from uri and runDeviceSync() passes the resulting pat

- [https://github.com/squeeze440/supernote-obsidian-plugin-PoC](https://github.com/squeeze440/supernote-obsidian-plugin-PoC) : ![starts](https://img.shields.io/github/stars/squeeze440/supernote-obsidian-plugin-PoC.svg) ![forks](https://img.shields.io/github/forks/squeeze440/supernote-obsidian-plugin-PoC.svg)

## CVE-2026-87001
> OpenLore analyzes source repositories and generates OpenSpec specifications. Prior to 2.1.8, the openlore generate command sends raw analyzed-repository content to the Stage-3 extraction call, accepts an attacker-influenced ExtractedService.domain value, and passes it through OpenSpecFormatGenerator into OpenSpecWriter without traversal sanitization or project-root confinement. An operator who runs the LLM-backed generation command against a malicious repository can therefore be induced to write

- [https://github.com/squeeze440/openlore-PoC](https://github.com/squeeze440/openlore-PoC) : ![starts](https://img.shields.io/github/stars/squeeze440/openlore-PoC.svg) ![forks](https://img.shields.io/github/forks/squeeze440/openlore-PoC.svg)

## CVE-2026-87002
> Note Toolbar is an Obsidian plugin that adds customizable, context-aware toolbars to notes. Prior to 1.34.13, Note Toolbar substitutes raw note frontmatter values referenced through {{prop_NAME}} in src/Toolbar/VariableResolver.ts replaceVars() before checking whether the resulting text begins with a {{js: ...}} directive. When the Scripting setting is enabled, an attacker who can modify a note in a shared or synchronized vault can supply a property value that JavaScriptAdapter evaluates through

- [https://github.com/squeeze440/obsidian-note-toolbar-PoC](https://github.com/squeeze440/obsidian-note-toolbar-PoC) : ![starts](https://img.shields.io/github/stars/squeeze440/obsidian-note-toolbar-PoC.svg) ![forks](https://img.shields.io/github/forks/squeeze440/obsidian-note-toolbar-PoC.svg)

## CVE-2026-87003
> Gortex is a high-performance code-intelligence engine for AI agents and integrated development environments. Prior to 0.63.0, the repository file walk in internal/indexer/indexer.go admits a symlinked file whose target is outside the indexed repository because path-based language detection accepts the link name without verifying its resolved target. The search_text tool then uses internal/search/trigram/searcher.go to open the indexed path without repository-root confinement, so a matching liter

- [https://github.com/squeeze440/gortex-PoC](https://github.com/squeeze440/gortex-PoC) : ![starts](https://img.shields.io/github/stars/squeeze440/gortex-PoC.svg) ![forks](https://img.shields.io/github/forks/squeeze440/gortex-PoC.svg)

## CVE-2026-89026

- [https://github.com/engr-shahriar/Issabel-CVE-2026-89026-Inspect-and-Protect](https://github.com/engr-shahriar/Issabel-CVE-2026-89026-Inspect-and-Protect) : ![starts](https://img.shields.io/github/stars/engr-shahriar/Issabel-CVE-2026-89026-Inspect-and-Protect.svg) ![forks](https://img.shields.io/github/forks/engr-shahriar/Issabel-CVE-2026-89026-Inspect-and-Protect.svg)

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

- [https://github.com/lingchunxu/vivo-anti-root-doc](https://github.com/lingchunxu/vivo-anti-root-doc) : ![starts](https://img.shields.io/github/stars/lingchunxu/vivo-anti-root-doc.svg) ![forks](https://img.shields.io/github/forks/lingchunxu/vivo-anti-root-doc.svg)

## CVE-2026-99490
> In the Linux kernel, the following vulnerability has been resolved:

HID: wacom: Fix Use-After-Free in wacom_bamboo_pad

wacom_bamboo_pad_pen_event() accesses wacom-&gt;shared-&gt;pen locklessly
relative to wacom_remove_shared_data() which nullifies it.  This
can lead to a Use-After-Free if the sibling device is removed while
events are being processed.

Resolve this by introducing RCU protection for pen and touch
pointers:

 - Annotate &#x27;pen&#x27; and &#x27;touch&#x27; in wacom_shared struct with __rcu.
 - Wrap lock

- [https://github.com/AnisJiang/Shark-Neo](https://github.com/AnisJiang/Shark-Neo) : ![starts](https://img.shields.io/github/stars/AnisJiang/Shark-Neo.svg) ![forks](https://img.shields.io/github/forks/AnisJiang/Shark-Neo.svg)
