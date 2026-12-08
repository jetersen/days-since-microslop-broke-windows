---
title: "October update grays out Smart App Control, protecting you from turning it on"
date: 2026-10-13
kb: "KB5127648"
severity: annoyance
affected: ["Security", "Smart App Control", "Applications"]
fixed: true
fixDate: 2026-10-28
sources:
  - "https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-smart-app-control-broken-by-october-windows-update/"
---

After the October security update, the Smart App Control toggle on Windows 11 24H2 and later was grayed out on affected devices, so protection could not be turned on. Devices that already had it enabled were unaffected. Microsoft's workaround was two registry values under the FeatureManagement overrides key, or a pair of Group Policy feature preview packages, and the underlying problem was resolved by updates released from October 28 onward, including the KB5127936 preview. Anyone who already had it enabled kept it, so the toggle only locked out newcomers.
