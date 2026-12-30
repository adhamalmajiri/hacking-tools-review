# Four security scenarios for a payroll company: tools, findings and defences

For my Ethical Hacking module (Year 3, LJMU) I acted as an independent consultant to CloudPay Ltd, a fictional cloud payroll provider handling the personal and financial data of over 6,000 people. I worked through four realistic scenarios and explained each in terms a business could act on.

## The scenarios

**1. Living off the land in Active Directory**
Using only native tools, no hacking toolkit, I enumerated:
- accounts with Domain Admin rights
- Kerberoastable service accounts (SPNs)
- scripts sitting in the SYSVOL share
- users in three or more security groups

The point: an attacker inside the network doesn't need malware to map your weak spots.

**2. Static analysis of a suspicious PDF ("payslip.pdf")**
Safe handling first, then triage with pdfid (and why its output can mislead you), structural analysis with pdf-parser, a look at the metadata used as a disguise, and de-obfuscation of the hidden payload.

**3. Web server logs and path traversal**
I decoded the attacker's requests, reproduced the local file inclusion, and explained why some requests returned 200 and others 403. Then I compared two different types of defensive tool.

**4. Vulnerability chaining with Apache Struts (CVE-2017-5638)**
How chaining small weaknesses creates a big one, a theoretical route from the Struts flaw to ransomware, and two different ways to detect unpatched Struts.

I closed with the legal, ethical and social issues of ethical hacking.

**Skills:** Active Directory enumeration · malware triage · log analysis · LFI · vulnerability chaining · security communication
