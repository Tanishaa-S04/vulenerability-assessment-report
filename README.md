# vulenerability-assessment-report

## Overview
This project is a qualitative vulnerability assessment conducted for a fictional e-commerce company as part of the Google Cybersecurity Certificate program.

The assessment focuses on identifying risks associated with a publicly accessible remote database server used by employees worldwide to access customer and business-related information.

## Objectives
- Identify vulnerabilities affecting the database server
- Analyze potential threat sources and threat events
- Evaluate business risks using qualitative risk analysis
- Recommend remediation and mitigation strategies

## System Description
The organization uses a remote database server to store important business and customer-related information. Employees located around the world remotely access and query the server to support business operations and identify potential customers.

Because the server is publicly accessible through the internet, it increases the organization’s attack surface and creates significant cybersecurity risks.

## Scope
This assessment focuses on:
- Confidentiality of sensitive data
- Integrity of stored information
- Availability of the database server
- Unauthorized remote access risks

This assessment does not include:
- Physical security
- Third-party systems
- Internal infrastructure unrelated to the database server

## Threat Sources & Threat Events

| Threat Source | Threat Event |
|---|---|
| Hacker | Obtain sensitive information via exfiltration |
| Employee | Alter/Delete critical information |
| Malware | Conduct Denial of Service (DoS) attacks |

## Risk Assessment

| Threat Source | Likelihood | Severity | Risk Score |
|---|---|---|---|
| Hacker | 3 | 3 | 9 |
| Employee | 2 | 3 | 6 |
| Malware | 3 | 3 | 9 |

## Security Recommendations
- Remove public access to the database server
- Implement Multi-Factor Authentication (MFA)
- Apply Principle of Least Privilege
- Use the AAA framework
- Implement defense-in-depth security controls
- Conduct regular vulnerability assessments
- Monitor logs and suspicious activity
- Provide employee cybersecurity training

## Skills Demonstrated
- Vulnerability Assessment
- Risk Analysis
- Security Documentation
- Threat Identification
- NIST SP 800-30 Risk Assessment
- Cybersecurity Best Practices

## Tools & Frameworks
- NIST SP 800-30 Rev. 1
- Qualitative Risk Assessment Methodology

## Conclusion
This assessment identified significant risks associated with maintaining a publicly accessible database server. Implementing layered security controls and restricting unauthorized access would reduce organizational risk and improve the confidentiality, integrity, and availability of business systems.
