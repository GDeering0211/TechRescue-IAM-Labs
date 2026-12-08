# Active Directory Domain Services

**Status:** FOUNDATIONAL WORK COMPLETED — EVIDENCE ADDED

## Objective

Deployed AD DS and established a lab Active Directory domain.

## Tools and technologies

Windows Server 2025; AD DS; Active Directory Users and Computers

## Work documented so far

- Established the `techrescue.local` domain.
- Administered organizational units (OUs), user accounts, security groups, and computer objects through ADUC.
- Used a domain controller named `DC01`.

## Validation and evidence

- [ ] Server Manager Dashboard
 <img width="1042" height="777" alt="Server Mgmt Dashboard" src="https://github.com/user-attachments/assets/aa2b8690-842f-4ef5-84c7-8432cdd4c3f0" />

- [ ] Configured Windows Server 2025 Standard Evaluation with the following settings:

- Server name: DC01
- Domain: techrescue.local
- IPv4 address: 192.168.56.10
- Domain firewall: Enabled
- Remote management: Enabled
- Remote Desktop: Disabled
 
 <img width="1066" height="777" alt="Techrescue under DC01" src="https://github.com/user-attachments/assets/1168145f-363a-4a45-b8f4-e6b29e0a0193" />
 <img width="1020" height="737" alt="Techrescue under DC01-2" src="https://github.com/user-attachments/assets/84c1cb24-d031-4d32-8393-db542fe4fc10" />
 <img width="1012" height="742" alt="Techrescue under DC01-3" src="https://github.com/user-attachments/assets/75a3fa22-9fca-4d19-8f85-3b324304317a" />

- [ ] Describe the test performed and its observed result.

## Evidence to collect / next steps

- ADUC screenshot showing OU structure and groups.
  <img width="1065" height="756" alt="ADUC-OU-Structure" src="https://github.com/user-attachments/assets/0f4ee6c9-5673-4172-ac98-689f0872f9d2" />
- Created a test employee account, Angela Brooks, within the Human Resources organizational unit.
  <img width="1042" height="767" alt="ADUC-HR-Users-Angela-Brooks" src="https://github.com/user-attachments/assets/5b6729c9-f5ca-48f6-b8e9-10b24a42d2db" />
## Security Group Membership Verification 
<img width="1042" height="767" alt="ADUC-HR-Users-Angela-Brooks" src="https://github.com/user-attachments/assets/3936da2c-68b9-478d-8ff3-261a2625b482" />
Verified that the test employee Angela Brooks, located in the Human Resources Organizational Unit (OU), is a member of the GG-HR-Users Global Security Group.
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
