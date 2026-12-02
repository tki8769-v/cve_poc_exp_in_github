# Update 2026-12-02
## CVE-2007-6483

- [https://github.com/Lucreza/sentinel_exploit](https://github.com/Lucreza/sentinel_exploit) : ![starts](https://img.shields.io/github/stars/Lucreza/sentinel_exploit.svg) ![forks](https://img.shields.io/github/forks/Lucreza/sentinel_exploit.svg)

## CVE-2019-14287

- [https://github.com/vyndatahq/Sudo-Security-Bypass-CVE-2019-14287](https://github.com/vyndatahq/Sudo-Security-Bypass-CVE-2019-14287) : ![starts](https://img.shields.io/github/stars/vyndatahq/Sudo-Security-Bypass-CVE-2019-14287.svg) ![forks](https://img.shields.io/github/forks/vyndatahq/Sudo-Security-Bypass-CVE-2019-14287.svg)

## CVE-2021-41773

- [https://github.com/SyedHanzilaHatim/Apache_CVE-2021-41773](https://github.com/SyedHanzilaHatim/Apache_CVE-2021-41773) : ![starts](https://img.shields.io/github/stars/SyedHanzilaHatim/Apache_CVE-2021-41773.svg) ![forks](https://img.shields.io/github/forks/SyedHanzilaHatim/Apache_CVE-2021-41773.svg)

## CVE-2022-43239

- [https://github.com/alevario47/ChainFuzz-Artifact](https://github.com/alevario47/ChainFuzz-Artifact) : ![starts](https://img.shields.io/github/stars/alevario47/ChainFuzz-Artifact.svg) ![forks](https://img.shields.io/github/forks/alevario47/ChainFuzz-Artifact.svg)

## CVE-2024-3094
> Malicious code was discovered in the upstream tarballs of xz, starting with version 5.6.0. 
Through a series of complex obfuscations, the liblzma build process extracts a prebuilt object file from a disguised test file existing in the source code, which is then used to modify specific functions in the liblzma code. This results in a modified liblzma library that can be used by any software linked against this library, intercepting and modifying the data interaction with this library.

- [https://github.com/Seif-Abdelhamid/tarball-tag-audit](https://github.com/Seif-Abdelhamid/tarball-tag-audit) : ![starts](https://img.shields.io/github/stars/Seif-Abdelhamid/tarball-tag-audit.svg) ![forks](https://img.shields.io/github/forks/Seif-Abdelhamid/tarball-tag-audit.svg)

## CVE-2026-102256
> Post-authentication Improper Neutralization of Special Elements used in an OS Command (&#x27;OS Command Injection&#x27;) vulnerability has been identified in the SMA1000 appliance which in specific conditions could potentially enable a remote authenticated attacker as administrator to execute arbitrary OS commands, resulting in remote code execution.

- [https://github.com/CompleteTech-Security/sonicwall-sma1000-cve-2026-102256-check](https://github.com/CompleteTech-Security/sonicwall-sma1000-cve-2026-102256-check) : ![starts](https://img.shields.io/github/stars/CompleteTech-Security/sonicwall-sma1000-cve-2026-102256-check.svg) ![forks](https://img.shields.io/github/forks/CompleteTech-Security/sonicwall-sma1000-cve-2026-102256-check.svg)

## CVE-2026-102257
> A Zip Slip vulnerability in the in the SMA1000 Appliance Management Console (AMC) interface allows an attacker to extract files outside the intended destination directory using a specially crafted archive, resulting in remote code execution.

- [https://github.com/CompleteTech-Security/sonicwall-sma1000-cve-2026-102257-check](https://github.com/CompleteTech-Security/sonicwall-sma1000-cve-2026-102257-check) : ![starts](https://img.shields.io/github/stars/CompleteTech-Security/sonicwall-sma1000-cve-2026-102257-check.svg) ![forks](https://img.shields.io/github/forks/CompleteTech-Security/sonicwall-sma1000-cve-2026-102257-check.svg)

## CVE-2026-106803
> A stack-based buffer overflow exists in Kamailio v6.1.3 and v6.1.4 in the ims_registrar_pcscf module. When processing a crafted application/reginfo+xml NOTIFY message, process_contact() copies an attacker-controlled port value from the alias parameter into a fixed 5-byte stack buffer without validating its length. An unauthenticated remote attacker can trigger stack corruption and terminate the P-CSCF process, resulting in denial of service.

- [https://github.com/googlesky/CVE-2026-106803](https://github.com/googlesky/CVE-2026-106803) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-106803.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-106803.svg)

## CVE-2026-114171

- [https://github.com/googlesky/CVE-2026-114171](https://github.com/googlesky/CVE-2026-114171) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-114171.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-114171.svg)

## CVE-2026-114938

- [https://github.com/grgnes/PoC-CVE-2026-114938](https://github.com/grgnes/PoC-CVE-2026-114938) : ![starts](https://img.shields.io/github/stars/grgnes/PoC-CVE-2026-114938.svg) ![forks](https://img.shields.io/github/forks/grgnes/PoC-CVE-2026-114938.svg)

## CVE-2026-115935
> The app/process-api-response-headers action accepts fake Craft API response headers from any authenticated control panel user.



A non-admin user with only accessCp can place newline characters in X-Craft-Plugin-Licenses. Craft passes this value to its .env writer without removing the newlines.



This lets the user insert a new attacker-known CRAFT_SECURITY_KEY into .env. After Craft loads that key, the user can forge a signed login redirect containing a Twig system() callback.



This is diff

- [https://github.com/googlesky/CVE-2026-115935](https://github.com/googlesky/CVE-2026-115935) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-115935.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-115935.svg)

## CVE-2026-115938
> Craft CMS allows any authenticated control panel user to submit an element-search condition whose element selector is evaluated as a sandboxed Twig object template. Craft’s allowed column filter delegates property lookup to Yii ArrayHelper, outside Twig’s SecurityPolicy. Repeated single-segment lookups therefore bypass the sandbox’s empty property/method allowlists.



The vulnerable condition value is ultimately cast to an integer. That does not protect the secret: the template can return autho

- [https://github.com/googlesky/CVE-2026-115938](https://github.com/googlesky/CVE-2026-115938) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-115938.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-115938.svg)

## CVE-2026-116196
> Rclone before v1.75.2 contains a credential exposure vulnerability in the b2 backend that leaks the live account Authorization token and SSE-C keys on HTTP redirects from --b2-download-url hosts. Attackers can observe a same-host HTTPS-to-HTTP downgrade redirect to capture the cleartext B2 token, or receive cross-host redirects disclosing SSE-C customer encryption keys.

- [https://github.com/googlesky/CVE-2026-116196](https://github.com/googlesky/CVE-2026-116196) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-116196.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-116196.svg)

## CVE-2026-116692
> MLflow is an open source AI engineering platform for agents, large language models, and machine learning models. From 3.12.0rc0 until 3.17.0, third-party scorer deserialization in mlflow/genai/scorers/base.py accepts request-selected descendants of THIRD_PARTY_SCORER_ALLOWED_MODULES rather than requiring an exact allowed module. A caller can use MLflow artifact endpoints to place a Python module beneath a writable allowed package and submit its module and class through /ajax-api/3.0/mlflow/score

- [https://github.com/googlesky/CVE-2026-116692](https://github.com/googlesky/CVE-2026-116692) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-116692.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-116692.svg)

## CVE-2026-118787

- [https://github.com/D7EAD/CVE-2026-118787](https://github.com/D7EAD/CVE-2026-118787) : ![starts](https://img.shields.io/github/stars/D7EAD/CVE-2026-118787.svg) ![forks](https://img.shields.io/github/forks/D7EAD/CVE-2026-118787.svg)

## CVE-2026-118788

- [https://github.com/D7EAD/CVE-2026-118788](https://github.com/D7EAD/CVE-2026-118788) : ![starts](https://img.shields.io/github/stars/D7EAD/CVE-2026-118788.svg) ![forks](https://img.shields.io/github/forks/D7EAD/CVE-2026-118788.svg)

## CVE-2026-119983

- [https://github.com/googlesky/CVE-2026-119983](https://github.com/googlesky/CVE-2026-119983) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-119983.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-119983.svg)

## CVE-2026-119985

- [https://github.com/googlesky/CVE-2026-119985](https://github.com/googlesky/CVE-2026-119985) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-119985.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-119985.svg)

## CVE-2026-120213
> @fastify/http-proxy is a Fastify plugin that proxies HTTP requests to an upstream server under a configured prefix. In versions 9.0.0 through 11.6.5, when an application uses parameterized prefix and rewritePrefix options to pin clients to a fixed upstream path, the plugin substitutes URL-decoded route parameters into rewritePrefix without re-encoding them. A parameter value that encodes a path separator together with a fragment or query delimiter therefore decodes into real separators and delim

- [https://github.com/googlesky/CVE-2026-120213](https://github.com/googlesky/CVE-2026-120213) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120213.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120213.svg)

## CVE-2026-120338
> Prefab UI&#x27;s Generative UI sandbox runs caller-supplied Python inside Pyodide, Python compiled to WebAssembly, in a Deno subprocess. The feature is documented as isolation for untrusted code, including LLM-written UI. From prefab-ui 0.14.0 through 0.20.2 the launcher starts Deno with unrestricted --allow-read, --allow-write, and --allow-net, and the runner leaves the Deno API on the JavaScript global object. Pyodide&#x27;s js module proxies that global, so the Python can call Deno.readTextFileSync and

- [https://github.com/googlesky/CVE-2026-120338](https://github.com/googlesky/CVE-2026-120338) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120338.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120338.svg)

## CVE-2026-120432
> Netpbm before 10.86.51, 11.02.30, and 11.15.08 contains an integer overflow vulnerability in winicontopam that allows attackers to corrupt heap memory via oversized ICO/CUR dimensions. Attackers can supply a crafted icon file with width or height above 32767, wrapping int16_t loop counters into negative row buffer indices to cause crashes or potential code execution.

- [https://github.com/googlesky/CVE-2026-120432](https://github.com/googlesky/CVE-2026-120432) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120432.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120432.svg)

## CVE-2026-120436
> Netpbm before 10.86.51, 11.x before 11.02.30, and 11.03 before 11.15.08 contains an integer overflow in jbigtopnm that causes heap buffer overflow when computing output buffer size. Attackers can supply a crafted multi-plane JBIG file with large header dimensions so jbg_dec_merge_planes() overflows the undersized buffer, causing crashes or potentially code execution.

- [https://github.com/googlesky/CVE-2026-120436](https://github.com/googlesky/CVE-2026-120436) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120436.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120436.svg)

## CVE-2026-120437
> Netpbm before 10.86.51, 11.x before 11.02.30, and 11.03 before 11.15.08 contains an out-of-bounds read vulnerability in the tgatoppm converter&#x27;s get_pixel() function that uses unchecked pixel values as color map indexes. Attackers can supply a crafted color-mapped Targa file whose pixel values exceed the declared color map bounds to crash the converter or leak adjacent memory into the output image.

- [https://github.com/googlesky/CVE-2026-120437](https://github.com/googlesky/CVE-2026-120437) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120437.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120437.svg)

## CVE-2026-120439
> QuickJS-NG before 0.16.0 contains an integer overflow in js_typed_array_sort() in quickjs.c that allows attackers to cause a heap buffer overflow on 32-bit hosts. Attackers who can run JavaScript can call TypedArray.prototype.sort with a comparator on a typed array near 2^30 elements, wrapping the allocation size and writing indices past the buffer to crash or potentially execute code.

- [https://github.com/googlesky/CVE-2026-120439](https://github.com/googlesky/CVE-2026-120439) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120439.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120439.svg)

## CVE-2026-120705

- [https://github.com/googlesky/CVE-2026-120705](https://github.com/googlesky/CVE-2026-120705) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120705.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120705.svg)

## CVE-2026-120779

- [https://github.com/googlesky/CVE-2026-120779](https://github.com/googlesky/CVE-2026-120779) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120779.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120779.svg)

## CVE-2026-120780

- [https://github.com/googlesky/CVE-2026-120780](https://github.com/googlesky/CVE-2026-120780) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120780.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120780.svg)

## CVE-2026-120782

- [https://github.com/googlesky/CVE-2026-120782](https://github.com/googlesky/CVE-2026-120782) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-120782.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-120782.svg)

## CVE-2026-123007
> This issue affects NGINX Plus or NGINX Open Source configurations that use HTTP/2. When NGINX processes undisclosed traffic, the flow control window can exceed the allowed threshold, potentially resulting in a heap buffer overflow typically followed by an NGINX worker segmentation fault. Additionally, attackers can execute code on systems with Address Space Layout Randomization (ASLR) disabled or when the attacker can bypass ASLR.

Impact: An attacker could leverage this vulnerability to crash t

- [https://github.com/0xBlackash/CVE-2026-123007](https://github.com/0xBlackash/CVE-2026-123007) : ![starts](https://img.shields.io/github/stars/0xBlackash/CVE-2026-123007.svg) ![forks](https://img.shields.io/github/forks/0xBlackash/CVE-2026-123007.svg)

## CVE-2026-123918

- [https://github.com/DEVILvenusxD/CVE-2026-123918](https://github.com/DEVILvenusxD/CVE-2026-123918) : ![starts](https://img.shields.io/github/stars/DEVILvenusxD/CVE-2026-123918.svg) ![forks](https://img.shields.io/github/forks/DEVILvenusxD/CVE-2026-123918.svg)

## CVE-2026-133445

- [https://github.com/piratemoo/CVE-2026-133445-nday-gdmoo](https://github.com/piratemoo/CVE-2026-133445-nday-gdmoo) : ![starts](https://img.shields.io/github/stars/piratemoo/CVE-2026-133445-nday-gdmoo.svg) ![forks](https://img.shields.io/github/forks/piratemoo/CVE-2026-133445-nday-gdmoo.svg)

## CVE-2026-137190

- [https://github.com/googlesky/CVE-2026-137190](https://github.com/googlesky/CVE-2026-137190) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-137190.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-137190.svg)

## CVE-2026-138092

- [https://github.com/googlesky/CVE-2026-138092](https://github.com/googlesky/CVE-2026-138092) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-138092.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-138092.svg)

## CVE-2026-139877

- [https://github.com/Xeyalm/CVE-2026-139877](https://github.com/Xeyalm/CVE-2026-139877) : ![starts](https://img.shields.io/github/stars/Xeyalm/CVE-2026-139877.svg) ![forks](https://img.shields.io/github/forks/Xeyalm/CVE-2026-139877.svg)

## CVE-2026-139996

- [https://github.com/googlesky/CVE-2026-139996](https://github.com/googlesky/CVE-2026-139996) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-139996.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-139996.svg)

## CVE-2026-140123

- [https://github.com/begzaad/CVE-2026-140123-poc](https://github.com/begzaad/CVE-2026-140123-poc) : ![starts](https://img.shields.io/github/stars/begzaad/CVE-2026-140123-poc.svg) ![forks](https://img.shields.io/github/forks/begzaad/CVE-2026-140123-poc.svg)

## CVE-2026-14265

- [https://github.com/googlesky/CVE-2026-14265](https://github.com/googlesky/CVE-2026-14265) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-14265.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-14265.svg)

## CVE-2026-23921

- [https://github.com/RichJJ98/CVE-2026-23921-Zabbix-Analysis](https://github.com/RichJJ98/CVE-2026-23921-Zabbix-Analysis) : ![starts](https://img.shields.io/github/stars/RichJJ98/CVE-2026-23921-Zabbix-Analysis.svg) ![forks](https://img.shields.io/github/forks/RichJJ98/CVE-2026-23921-Zabbix-Analysis.svg)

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

- [https://github.com/lsteiner13/ghostlock-70pus7906](https://github.com/lsteiner13/ghostlock-70pus7906) : ![starts](https://img.shields.io/github/stars/lsteiner13/ghostlock-70pus7906.svg) ![forks](https://img.shields.io/github/forks/lsteiner13/ghostlock-70pus7906.svg)
- [https://github.com/www741327947-lang/Some-Redmi-4-series-models-temp-root](https://github.com/www741327947-lang/Some-Redmi-4-series-models-temp-root) : ![starts](https://img.shields.io/github/stars/www741327947-lang/Some-Redmi-4-series-models-temp-root.svg) ![forks](https://img.shields.io/github/forks/www741327947-lang/Some-Redmi-4-series-models-temp-root.svg)
- [https://github.com/zfgysyuef/CVE-2026-43499-ALN](https://github.com/zfgysyuef/CVE-2026-43499-ALN) : ![starts](https://img.shields.io/github/stars/zfgysyuef/CVE-2026-43499-ALN.svg) ![forks](https://img.shields.io/github/forks/zfgysyuef/CVE-2026-43499-ALN.svg)

## CVE-2026-61689
> XWiki Platform is a generic wiki platform. From 4.3-milestone-1 until 16.10.18, 17.10.5, and 18.2.0, the /rest/wikis/{wikiName}/query REST endpoint permits HQL query construction that can combine blind conditions with FROM-clause injection to join BaseObject and StringProperty, bypassing the SELECT-column whitelist. An unauthenticated attacker can recover database values from inaccessible pages, including salted SHA1 password hashes and passwords stored in configuration properties. It should be 

- [https://github.com/googlesky/CVE-2026-61689](https://github.com/googlesky/CVE-2026-61689) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-61689.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-61689.svg)

## CVE-2026-70094

- [https://github.com/googlesky/CVE-2026-70094](https://github.com/googlesky/CVE-2026-70094) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-70094.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-70094.svg)

## CVE-2026-70229

- [https://github.com/CypherHippie/KerbForge](https://github.com/CypherHippie/KerbForge) : ![starts](https://img.shields.io/github/stars/CypherHippie/KerbForge.svg) ![forks](https://img.shields.io/github/forks/CypherHippie/KerbForge.svg)

## CVE-2026-98232
> In the Linux kernel, the following vulnerability has been resolved:

scsi: core: Validate MODE SENSE lengths in scsi_cdl_enable()

scsi_cdl_enable() uses length fields returned by MODE SENSE to locate
the ATA feature mode page in a 64-byte stack buffer. A target can report
a total length shorter than its mode header and block descriptors. The
unsigned subtraction used for the MODE SELECT length can wrap, and the
separately computed buf_data can point beyond buf.

During automatic scan, enable is

- [https://github.com/0xBlackash/CVE-2026-98232](https://github.com/0xBlackash/CVE-2026-98232) : ![starts](https://img.shields.io/github/stars/0xBlackash/CVE-2026-98232.svg) ![forks](https://img.shields.io/github/forks/0xBlackash/CVE-2026-98232.svg)
- [https://github.com/Pauloxc6/usb2shell-check](https://github.com/Pauloxc6/usb2shell-check) : ![starts](https://img.shields.io/github/stars/Pauloxc6/usb2shell-check.svg) ![forks](https://img.shields.io/github/forks/Pauloxc6/usb2shell-check.svg)
- [https://github.com/suominen/CVE-2026-98232](https://github.com/suominen/CVE-2026-98232) : ![starts](https://img.shields.io/github/stars/suominen/CVE-2026-98232.svg) ![forks](https://img.shields.io/github/forks/suominen/CVE-2026-98232.svg)

## CVE-2026-98260
> In the Linux kernel, the following vulnerability has been resolved:

exec: Cleanup POSIX timers right after de_thread()

A per-thread CPU timer holds a reference to the PID of the thread it is
attached to and, while it is armed, its node is queued in that thread&#x27;s
posix_cputimers. The task is looked up by that PID.

When a non-leader thread exec()s, de_thread() changes which task owns
that PID. pid_task(timer-&gt;it.cpu.pid, PIDTYPE_PID) then returns NULL,
but the node is still queued on tsk, which

- [https://github.com/GSvegetable/TimerRoot-vivo](https://github.com/GSvegetable/TimerRoot-vivo) : ![starts](https://img.shields.io/github/stars/GSvegetable/TimerRoot-vivo.svg) ![forks](https://img.shields.io/github/forks/GSvegetable/TimerRoot-vivo.svg)
- [https://github.com/whz52skw/LkyRT](https://github.com/whz52skw/LkyRT) : ![starts](https://img.shields.io/github/stars/whz52skw/LkyRT.svg) ![forks](https://img.shields.io/github/forks/whz52skw/LkyRT.svg)
