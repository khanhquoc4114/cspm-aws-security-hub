---
sidebar_position: 1
---

# Cloud Security Posture Management with AWS Security Hub

## What is CSPM?

Cloud Security Posture Management tools find and fix misconfigurations in cloud environments (IaaS, PaaS and SaaS). They provide:

- **Visibility** into cloud resources and their configuration
- **Continuous monitoring** against security standards
- **Threat detection**
- **Remediation workflows**, manual or automated

## Scope

This project uses AWS Security Hub, and only AWS, to:

1. Run automated security checks that detect misconfigured AWS resources.
2. Remediate the resulting findings automatically with [Automated Security Response on AWS](https://github.com/aws-solutions/automated-security-response-on-aws) (ASR).

Security standards evaluated in Security Hub:

| Standard | Security checks | Automated remediation (ASR v2.0.2) |
|---|---|---|
| CIS AWS Foundations Benchmark v1.2.0 | ✅ | ✅ |
| PCI DSS v3.2.1 | ✅ | ✅ |
| NIST SP 800-53 Rev. 5 | ✅ | ❌ (no playbook in this ASR version) |

The setup uses a multi-account model: one Security Hub **administrator** account and one or more **member** accounts.

## Repository structure

```
.
├── README.md
├── aws-sharr-deploy.template        # ASR v2.0.2 – administrator stack (CloudFormation)
├── aws-sharr-member.template        # ASR v2.0.2 – member account stack
├── aws-sharr-member-roles.template  # ASR v2.0.2 – remediation IAM roles for member accounts
└── securittyHub_detectVirus.json    # Security Hub finding imported from GuardDuty
```

The three `.template` files are the unmodified CloudFormation templates published by AWS Solutions for ASR v2.0.2 (formerly *AWS Security Hub Automated Response & Remediation*, SHARR).

### Deploying the templates

1. **Administrator account:** deploy `aws-sharr-deploy.template` and choose which playbooks to load (AFSBP, CIS 1.2.0, CIS 1.4.0, PCI DSS 3.2.1, Security Control).
2. **Each member account** (including the administrator account if you want it to be remediated):
   - Deploy `aws-sharr-member-roles.template` once per account, and pass the administrator account ID in `SecHubAdminAccount`.
   - Deploy `aws-sharr-member.template` in each Region you want to remediate.

> **Note:** `aws-sharr-deploy.template` sends anonymous usage metrics to AWS by default (`sendAnonymousMetrics: Yes`). Change this mapping before deploying if you don't want that.

## AWS Security Hub

![Security Hub architecture used in this project](<./img/Security Hub architecture used in this project.png>)

### Key terms

| Term | Meaning |
|---|---|
| **AWS Config rule** | A rule that evaluates whether an AWS resource's configuration matches the desired setting. |
| **Security control** | A Security Hub check, usually backed by an AWS Config rule, that maps to requirements in one or more security standards. |
| **Finding** | A potential security issue that a security check or an integrated service (such as GuardDuty) produces. |
| **Playbook** | A set of remediations for the controls of one security standard. |

### Example security control: EC2.13

| Field | Value |
|---|---|
| Title | Security groups should not allow ingress from 0.0.0.0/0 or ::/0 to port 22 |
| Severity | High |
| AWS Config rule | `restricted-ssh` |
| Parameters | None |

![restricted-ssh Config rule](<./img/restricted-ssh Config rule.png>)

The control fails if an EC2 security group allows inbound traffic from `0.0.0.0/0` or `::/0` to port 22.

Security groups filter inbound and outbound traffic to AWS resources, and they are stateful. Unrestricted SSH access exposes instances to brute-force attacks and exploitation, so no security group should allow it.

**Remediation:** remove the inbound rule that allows port 22 from `0.0.0.0/0` or `::/0` in every affected security group.

### Security control list

![Security control list](<./img/Security control list.png>)

### Standalone findings

![Standalone findings](<./img/Standalone findings.png>)

### Standard security check: PCI DSS v3.2.1

![PCI DSS summary](<./img/PCI DSS summary.png>)
![PCI DSS controls](<./img/PCI DSS controls.png>)
![PCI DSS control details](<./img/PCI DSS control details.png>)

## Malware detection on EC2 with GuardDuty

Security Hub also aggregates findings from other AWS security services, such as GuardDuty:

1. Malware samples (from an ELF malware-analysis training set) were placed on an EC2 instance.
2. GuardDuty **Malware Protection for EC2** scanned the instance's EBS volume.
3. GuardDuty reported the detected malware, and Security Hub imported the finding automatically.

![GuardDuty malware scan setup](<./img/GuardDuty malware scan setup.png>)

### GuardDuty report

![GuardDuty finding](<./img/GuardDuty finding.png>)

### The same finding in Security Hub

![Security Hub finding from GuardDuty](<./img/Security Hub finding from GuardDuty.png>)

**Console view**

![Security Hub console](<./img/Security Hub console.png>)

**JSON (AWS Security Finding Format)**

The full finding is in [`securittyHub_detectVirus.json`](https://github.com/khanhquoc4114/CSPM-with-AWS-Security-Hub/blob/main/securittyHub_detectVirus.json). It reports 8 malicious files (6 unique threats, for example `Trojan.GenericKD.43521836`) with HIGH severity.

> **Warning:** do not run real malware samples in a production account. Use an isolated sandbox account and terminate the instance after the test.

## Automated Security Response on AWS

[Automated Security Response on AWS](https://github.com/aws-solutions/automated-security-response-on-aws) is an AWS Solution that remediates Security Hub findings automatically, using AWS Step Functions and AWS Systems Manager (SSM) Automation runbooks.

![ASR architecture](<./img/ASR architecture.png>)

### Key terms

| Term | Meaning |
|---|---|
| **Orchestrator** | A Step Functions state machine in the administrator account. It receives findings and starts remediations in the target account. |
| **Control runbook** | An SSM Automation document. It parses a finding for one control and routes it to the right remediation runbook. |
| **Remediation runbook** | An SSM Automation document that performs the steps to fix the finding. |
| **Playbook** | The set of control runbooks for one security standard. |

### Prerequisites

![Prerequisites](https://github.com/PNg-HA/CSPM-with-AWS-Security-Hub/assets/93396414/9c0f3edc-805b-40f7-b1fc-85c723a9eab0)

### Orchestrator workflow

![Orchestrator workflow](<./img/Orchestrator workflow.png>)

### Example: remediating EC2.13

When a security group allows port 22 from `0.0.0.0/0`, Security Hub reports a failed EC2.13 finding and ASR removes the offending inbound rule using the runbooks below.

#### Control runbook for EC2.13

<img width="30%" src={require('./img/Control runbook for EC2.13.png').default} alt="EC2.13 control runbook" />

**Purpose:** removes public access to remote administration ports from an EC2 security group.

**Input parameters**

- `Finding`: the Security Hub finding, in JSON.
- `AutomationAssumeRole`: the ARN of the IAM role that the automation assumes.

**Output parameters**

- `Remediation.Output`: the output of the `AWS-DisablePublicAccessForSecurityGroup` runbook.

**Step 1 – ParseInput:** a Python script extracts the security group ID and other details from the finding.

![ParseInput step](<./img/ParseInput step.png>)

**Step 2 – Remediation:** runs the `AWS-DisablePublicAccessForSecurityGroup` runbook with the group ID and the assume-role ARN.

![Remediation step](<./img/Remediation step.png>)

#### Remediation runbook: AWS-DisablePublicAccessForSecurityGroup

The runbook takes the security group ID and the IP permissions to revoke:

<img width="30%" src={require('./img/Remediation runbook inputs.png').default} alt="Remediation runbook inputs" />

It then calls the EC2 `RevokeSecurityGroupIngress` API to remove the public SSH and RDP rules:

![RevokeSecurityGroupIngress](<./img/RevokeSecurityGroupIngress.png>)

## References

- [AWS Security Hub User Guide](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)
- [Security Hub controls reference](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-controls-reference.html)
- [Automated Security Response on AWS (source)](https://github.com/aws-solutions/automated-security-response-on-aws)
- [GuardDuty Malware Protection for EC2](https://docs.aws.amazon.com/guardduty/latest/ug/malware-protection.html)
