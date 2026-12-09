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

-### Windows 11 Workstation Configuration

Configured a Windows 11 Enterprise virtual workstation named HR-PC01 to simulate an employee workstation within the TechRescue
enterprise lab environment.

Workstation configuration:

- Hypervisor: Oracle VirtualBox
- Operating System: Windows 11 Enterprise
- Memory: 4 GB
- Processors: 2
- Virtual Storage: 80 GB
- TPM: 2.0
- Secure Boot: Enabled
- Network: Host-only Adapter
<img width="1900" height="1030" alt="HR-PC01 VM" src="https://github.com/user-attachments/assets/0b7f9035-94b5-4320-bf51-bf6bf6e4b026" />

### Domain User Sign-In

Configured HR-PC01 to support employee authentication within the techrescue.local Active Directory domain.
The screenshot shows the Windows sign-in screen displaying the HR test employee, Angela Brooks.
This demonstrates the workstation sign-in stage of the employee identity lifecycle.
<img width="1577" height="1077" alt="Angela_Brooks-PC01 Login" src="https://github.com/user-attachments/assets/c10fbbf2-1459-4069-a77f-4150aa4ca290" />

Verified the HR-PC01 workstation network configuration and signed-in employee identity.

- Employee: Angela Brooks
- User Principal Name: abrooks@techrescue.local
- Workstation: HR-PC01
- IPv4 Address: 192.168.56.101/24
- DNS Server: 192.168.56.10
- Active Directory Domain: techrescue.local

The workstation is configured to use DC01 as its DNS server, supporting internal domain name resolution and Active Directory services.
<img width="1132" height="836" alt="HR-PC01-DNS-Proof" src="https://github.com/user-attachments/assets/49b16d98-e312-4766-9d29-97d4ce576f89" />


**Result:** Confirmed the employee's domain identity within Windows Settings and verified the workstation's internal DNS configuration.

### Domain User Authentication and DNS Validation

Verified the Windows 11 workstation identity, domain user session,
domain membership, and configured logon server using Windows
command-line utilities.

- Workstation: HR-PC01
- Domain user: TECHRESCUE\abrooks
- Active Directory domain: techrescue.local
- Reported logon server: DC01
- DNS resolution: DC01.techrescue.local resolved to 192.168.56.10
  following an initial DNS timeout.

<img width="1046" height="697" alt="CMD Proof1" src="https://github.com/user-attachments/assets/31253c48-220b-47d5-a170-78bcc8121797" />

### Network Configuration

Validated the workstation's IPv4 addressing, DHCP configuration,
DNS server assignment, and domain DNS suffix.

- Client IP: 192.168.56.101/24
- DHCP server: 192.168.56.100
- DNS server: 192.168.56.10
- Domain DNS suffix: techrescue.local
<img width="716" height="542" alt="CMD Proof2" src="https://github.com/user-attachments/assets/df5d6c40-909b-4eab-bbf9-d5a4141e282f" />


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
