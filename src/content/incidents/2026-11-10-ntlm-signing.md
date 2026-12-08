---
title: "NTLM gets stricter in November, and some third-party sign-ins fail the new exam"
date: 2026-11-10
kb: "KB5132061"
severity: broken
affected: ["Authentication", "NTLM", "Enterprise", "Security", "Networking"]
fixed: false
sources:
  - "https://www.notebookcheck.net/Microsoft-confirms-November-Windows-updates-break-NTLM-sign-ins.1460977.0.html"
  - "https://rain-city.tech/blog/november-2026-patch-tuesday-known-issues/"
---

November's security updates, KB5132061 and its siblings for other Windows 11 releases, tightened NTLM message signing. Some third-party authentication proxies, single sign-on tools, and application packaging software send an empty or incomplete TargetInfo field, which Windows now rejects with `STATUS_LOGON_FAILURE`. Microsoft documented the issue in KB5135557. The workaround is the `ClientAllowUnsignedNtlm` registry value, which also switches off the new relay protection, so Microsoft's recommended route is Kerberos or a vendor update. There is no Windows-side fix, and the next phase of enforcement is planned for May 2027. Vendors now have an exact error message to read and until May 2027 to read it.
