# Update 2026-12-29
## CVE-2021-1905

- [https://github.com/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell](https://github.com/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell) : ![starts](https://img.shields.io/github/stars/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell.svg) ![forks](https://img.shields.io/github/forks/Zaffox/GalaxyS7-KGSL-Tempoary-root-shell.svg)

## CVE-2021-44832

- [https://github.com/Amansinghrawat42/log4j](https://github.com/Amansinghrawat42/log4j) : ![starts](https://img.shields.io/github/stars/Amansinghrawat42/log4j.svg) ![forks](https://img.shields.io/github/forks/Amansinghrawat42/log4j.svg)

## CVE-2023-25690

- [https://github.com/scale-org-A/CVE-2023-25690_lab](https://github.com/scale-org-A/CVE-2023-25690_lab) : ![starts](https://img.shields.io/github/stars/scale-org-A/CVE-2023-25690_lab.svg) ![forks](https://img.shields.io/github/forks/scale-org-A/CVE-2023-25690_lab.svg)

## CVE-2024-0044

- [https://github.com/founder4/cve-2024-0044-coloros](https://github.com/founder4/cve-2024-0044-coloros) : ![starts](https://img.shields.io/github/stars/founder4/cve-2024-0044-coloros.svg) ![forks](https://img.shields.io/github/forks/founder4/cve-2024-0044-coloros.svg)

## CVE-2025-24071

- [https://github.com/00x777/CVE-2025-24071](https://github.com/00x777/CVE-2025-24071) : ![starts](https://img.shields.io/github/stars/00x777/CVE-2025-24071.svg) ![forks](https://img.shields.io/github/forks/00x777/CVE-2025-24071.svg)

## CVE-2025-5548

- [https://github.com/saulftw/stack-bof-freefloat-cve-2025-5548](https://github.com/saulftw/stack-bof-freefloat-cve-2025-5548) : ![starts](https://img.shields.io/github/stars/saulftw/stack-bof-freefloat-cve-2025-5548.svg) ![forks](https://img.shields.io/github/forks/saulftw/stack-bof-freefloat-cve-2025-5548.svg)

## CVE-2026-113824

- [https://github.com/marciomendes-cmd/CVE-2026-113824-microsoft-clarity](https://github.com/marciomendes-cmd/CVE-2026-113824-microsoft-clarity) : ![starts](https://img.shields.io/github/stars/marciomendes-cmd/CVE-2026-113824-microsoft-clarity.svg) ![forks](https://img.shields.io/github/forks/marciomendes-cmd/CVE-2026-113824-microsoft-clarity.svg)

## CVE-2026-114938

- [https://github.com/CG-Security/java4shell-audit-tools](https://github.com/CG-Security/java4shell-audit-tools) : ![starts](https://img.shields.io/github/stars/CG-Security/java4shell-audit-tools.svg) ![forks](https://img.shields.io/github/forks/CG-Security/java4shell-audit-tools.svg)

## CVE-2026-120028

- [https://github.com/superslop/CVE-2026-120028](https://github.com/superslop/CVE-2026-120028) : ![starts](https://img.shields.io/github/stars/superslop/CVE-2026-120028.svg) ![forks](https://img.shields.io/github/forks/superslop/CVE-2026-120028.svg)

## CVE-2026-120029

- [https://github.com/superslop/CVE-2026-120029](https://github.com/superslop/CVE-2026-120029) : ![starts](https://img.shields.io/github/stars/superslop/CVE-2026-120029.svg) ![forks](https://img.shields.io/github/forks/superslop/CVE-2026-120029.svg)

## CVE-2026-127227
> A flaw was found in Keycloak. When completing an identity provider broker login flow, Keycloak records that the flow was finished in the authentication session without tracking which user completed it. A remote attacker with a valid brokered account can manipulate the active user in the session to bypass authentication, allowing them to log in as any local user—including realm administrators—without requiring the victim&#x27;s password or multi-factor authentication (MFA).

- [https://github.com/majinet/CVE-2026-127227](https://github.com/majinet/CVE-2026-127227) : ![starts](https://img.shields.io/github/stars/majinet/CVE-2026-127227.svg) ![forks](https://img.shields.io/github/forks/majinet/CVE-2026-127227.svg)

## CVE-2026-141323

- [https://github.com/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc](https://github.com/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc) : ![starts](https://img.shields.io/github/stars/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc.svg) ![forks](https://img.shields.io/github/forks/Sirbu-Boeti-Eduard/better-auth-cve-2026-141323-poc.svg)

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

## CVE-2026-160840

- [https://github.com/jennofrie/CVE-2026-160840-PoC](https://github.com/jennofrie/CVE-2026-160840-PoC) : ![starts](https://img.shields.io/github/stars/jennofrie/CVE-2026-160840-PoC.svg) ![forks](https://img.shields.io/github/forks/jennofrie/CVE-2026-160840-PoC.svg)

## CVE-2026-161174

- [https://github.com/ph0neh0me/CVE-2026-161174](https://github.com/ph0neh0me/CVE-2026-161174) : ![starts](https://img.shields.io/github/stars/ph0neh0me/CVE-2026-161174.svg) ![forks](https://img.shields.io/github/forks/ph0neh0me/CVE-2026-161174.svg)

## CVE-2026-161211

- [https://github.com/googlesky/CVE-2026-161211](https://github.com/googlesky/CVE-2026-161211) : ![starts](https://img.shields.io/github/stars/googlesky/CVE-2026-161211.svg) ![forks](https://img.shields.io/github/forks/googlesky/CVE-2026-161211.svg)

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
