# DNS and Windows 11 Domain Join

**Status:** FOUNDATIONAL WORK COMPLETED — EVIDENCE TO BE ADDED

## Objective

Configured Windows 11 network settings, verified DNS resolution, and joined a client to the domain.

## Tools and technologies

Windows 11; Windows Server DNS; ipconfig; ping; nslookup

## Work documented so far

- Configured `HR-PC01` to use domain DNS.
- Verified `nslookup DC01.techrescue.local` succeeded.
- Joined `HR-PC01` to `techrescue.local` and validated domain sign-in.
- Previously recorded lab network: DC01/DNS `192.168.56.10`; HR-PC01 `192.168.56.101/24`; DHCP `192.168.56.100`. These are private lab addresses and should be rechecked before publishing.

## Validation and evidence

- [ ] Add dated, sanitized screenshots or command output.
- [ ] Confirm the current environment still matches these notes.
- [ ] Describe the test performed and its observed result.

## Evidence to collect / next steps

- Add redacted `ipconfig /all` and `nslookup` output.
- Add a sanitized domain-membership screenshot.

## Troubleshooting notes

**Issue:** _Describe an actual problem encountered._

**Investigation:** _Commands, checks, or hypotheses used._

**Resolution:** _What changed, if anything._

**Verification:** _How the result was confirmed._

## What I learned

_Write 3–5 sentences in your own words about the skills practiced and their relevance to IAM operations._

## Recruiter takeaway

This lab area demonstrates foundational experience relevant to identity administration, enterprise Windows support, and documented troubleshooting. It does not represent production IAM experience.

[← Back to portfolio](../README.md)
