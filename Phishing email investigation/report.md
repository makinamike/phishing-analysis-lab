# Phishing Email Analysis Report

## Summary
A phishing email impersonating a quotation request ("Request for Quotation (RFQ)") 
was sent from a domain registered by the attacker, carrying a malicious .7z 
attachment that installs the "VIP Recovery" infostealer.

## Verdict
Phishing  High Confidence

## Evidence

### Email Headers
- From: "Ms. Maggie Wu" <postmaster@morecft.shop>
- Return-Path: postmaster@morecft.shop
- Sending server: slot0.morecft.shop (195.54.161.236)
- Subject: Request for Quotation (RFQ) -RFQ/2026/10/26
- Date sent: 9 Jan 2026 06:55:06 UTC

SPF, DKIM, and DMARC all **passed** but this only proves the email came 
from morecft.shop, not that morecft.shop is trustworthy. The attacker 
registered and properly configured their own domain. The receiving mail 
server still flagged the message with `X-Recommended-Action: reject`.

(See: header-analysis-spf-dkim-dmarc.png, header-analysis-delivery-path.png)

### Attachment
- File name: Request for Quotation (RFQ) -RFQ20261026.7z
- SHA256: a51ec9b082b024d863e53505e2bd2276ce2e4f575bf2b8cb3356124a662bfacd
- Contains a VBS script (Documented_Invoice_305.vbs) that downloads and 
  runs the VIP Recovery infostealer

### Domain Reputation (morecft.shop)
- 2/92 VirusTotal vendors flagged as malicious (alphaMountain.ai, VIPRE)
- Domain created approximately 1 year before this campaign

(See: virustotal-domain-morecft-shop.png)

### IP Reputation (195.54.161.236)
- 1/92 VirusTotal vendors flagged as malicious
- Hosted by Clouvider Limited, a legitimate UK VPS provider — the 
  attacker likely rented standard infrastructure rather than using 
  dedicated malicious hosting

(See: virustotal-ip-195-54-161-236.png)

## Indicators of Compromise (IOCs)
| Type | Value |
|------|-------|
| Sender domain | morecft.shop |
| Sender IP | 195.54.161.236 |
| Attachment hash (SHA256) | a51ec9b082b024d863e53505e2bd2276ce2e4f575bf2b8cb3356124a662bfacd |
| Data exfil email | rejump@eraqron.shop |

## Recommended Action
- Block sender domain (morecft.shop) and IP (195.54.161.236) at email gateway/firewall
- Block attachment hash at endpoint security
- If opened: isolate the affected machine, reset credentials, scan for 
  the VIP Recovery infostealer

## What I Learned
Passing SPF/DKIM/DMARC does not mean an email is safe — it only confirms 
the sender controls the domain they claim to send from. Attackers can 
register and fully authenticate their own malicious domains. Detection 
rates on VirusTotal (2/92, 1/92) were low, showing that low scores don't 
mean "safe," context matters more than the raw number.