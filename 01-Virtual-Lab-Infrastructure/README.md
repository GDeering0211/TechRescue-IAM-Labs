# Virtual Lab Infrastructure

**Status:** FOUNDATIONAL WORK COMPLETED — EVIDENCE TO BE ADDED

## Objective

Built a virtualized Windows Server and Windows 11 environment using Oracle VirtualBox.

## Tools and technologies

VirtualBox; Windows Server 2025; Windows 11

## Work documented so far

- Deployed Windows Server 2025 in a virtual lab.
- Prepared a Windows 11 workstation for domain-based testing.

## Validation and evidence

- [X] Added screenshots of DC01 Active Directory server settings
- [X] Added screenshots of HR PC01 sedttings
      

## Evidenc## Technical Challenge — Incorrect Windows Server ISO

### Problem
During the initial deployment of my virtual lab, I encountered Windows Server installation media that would not boot correctly.

### Root Cause
The ISO I initially downloaded contained supplemental language and optional features packages instead of the bootable Windows Server operating system.

### Resolution
I identified the correct Windows Server evaluation ISO, replaced the incorrect installation media, and proceeded with the installation.

### Results
Successfully established the Windows Server virtual environment for my enterprise IAM lab.

### Lessons Learned
- Verify installation media before deploying an operating system.
- Understand the difference between bootable ISO images and supplemental packages.
- Investigate the root cause before rebuilding a virtual machine.

### Skills Demonstrated
Virtualization, operating system deployment, root cause analysis, and technical troubleshooting.e to collect / next steps

- Add a sanitized VirtualBox VM overview.
- Document VM network adapter modes and resource allocations after checking the current configuration.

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
