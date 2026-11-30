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

- [X] Screenshot of DC01 Active Directory server settings
- [ ] <img width="1910" height="986" alt="TR DC-01-AD" src="https://github.com/user-attachments/assets/40e6362f-e9a4-49fc-a562-b835a03bb6ae" />
- [X] Screenshot of HR PC01 sedttings
- [ ] <img width="1912" height="1122" alt="HR-PC01" src="https://github.com/user-attachments/assets/11265fae-0d72-4902-9e85-563800dc198a" />
- [X] Screenshot of DC01 Active Directory Basic settings
- [ ] <img width="1907" height="1132" alt="DC01_Settings1" src="https://github.com/user-attachments/assets/fe6dc4bd-845c-4e67-9af7-1a7640278251" />
- [ ] <img width="1651" height="1030" alt="DC01_Settings2" src="https://github.com/user-attachments/assets/9f11d5f1-94aa-42dd-9e7e-8b7b1fb1e635" />


      

## Technical Challenge — Incorrect Windows Server ISO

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

### What I learned
Similar looking files are not the same. Paying attention to detail matters. Verify the correct type of file being used. Setbacks happen, stay calm and research the mistake, and correct it.



## Recruiter takeaway

This lab area demonstrates foundational experience relevant to identity administration, enterprise Windows support, and documented troubleshooting.
[← Back to portfolio](../README.md)
