# Email Header Triage: Spoofed Invoice Notification

## Scenario
A user reported an urgent invoice email appearing to come from a vendor billing domain.

## Header Indicators Checked
- `From`: `billing@vendor-example.com`
- `Return-Path`: `bounce@mailer-temp.example.net` (mismatch with visible sender)
- `Authentication-Results`: `spf=fail`, `dkim=none`, `dmarc=fail`
- `Received` chain: earliest hop originates from an unexpected ASN outside the vendor's mail infrastructure.

## Verdict & Actions
- **Verdict:** High-confidence phishing / spoofing attempt.
- **Actions:** Quarantine message, block sender IP/domain at mail gateway, check if any recipient clicked links, and notify affected users.
