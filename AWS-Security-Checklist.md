#### Table of Contents
1. [Credentials and Authentication](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#1-credentials-and-authentication)
2. [Human Access](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#2-human-access)
3. [Programmatic Access](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#3-programmatic-access)
4. [Security Events](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#4-security-events)
5. [Emerging Security Threats](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#5-emerging-security-threats)
6. [Networks](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#6-networks)
7. [Compute Resources](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#7-compute-resources)
8. [Data](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#8-data)
9. [Data At Rest](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#9-data-at-rest)
10. [Data In Transit](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#10-data-in-transit)
11. [Incidents](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#11-incidents)
12. [AWS Auditing](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#12-aws-auditing)

- [Reference](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#reference)
  - AWS Shared Responsibility Model

## 1. Credentials and Authentication
How do you manage credentials and authentication? 
- [ ] **Define identity and access management requirements**: Identity and access management configurations need to be defined to meet your organizational, legal, and compliance requirements.
- [ ] **Secure AWS root user**: Secure the AWS root user with MFA, no access keys, and limit its use to help secure your AWS account.
- [ ] **Enforce use of multi-factor authentication**: Enforce multi-factor authentication (MFA) with software or hardware mechanisms to provide additional access control.
- [ ] **Automate enforcement of access controls**: Enforce access controls through automated tools and by reporting irregularities. This helps you maintain your credential management requirements.
- [ ] **Integrate with centralized federation provider**: Integrate with a federated identity provider or directory service to authenticate all users in a centralized place. This reduces the requirement for multiple credentials and reduces management complexity.
- [ ] **Enforce password requirements**: Enforce a strong password policy requiring minimum of 14 characters containing at least one number, one upper case letter, and one symbol. Apply a password reset policy that prevents users from using a password they may have used in their last 24 password resets.
- [ ] **Rotate credentials regularly**: Rotate credentials regularly to help reduce the risk of old credentials being used by unauthorized systems or users.
- [ ] **Audit credentials periodically**: Audit credentials to ensure the defined controls (for example, MFA) are enforced, rotated regularly, and have appropriate access level.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 2. Human Access
How do you control human access?
- [ ] **Define human access requirements**: Clearly define access requirements for users based on job function to reduce the risks from unnecessary privileges.
- [ ] **Grant least privileges**: Grant users only the minimum privileges you have defined to reduce the risk of unauthorized access.
- [ ] **Allocate unique credentials for each individual**: Credentials are not shared between any users to help segregation of users and traceability.
- [ ] **Manage credentials based on user lifecycles**: Integrate access management with user lifecycle. For example, decommission a user to revoke unused and unnecessary credentials when a user leaves or changes roles.
- [ ] **Automate credential management**: Automate credential management to enforce minimum privileges and disable unused credentials. Automate auditing, reporting, and management of the lifecycle of users.
- [ ] **Grant access through roles or federation**: Use IAM roles instead of IAM users or static access keys to allow for secure cross-account access and federated users.
 
[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 3. Programmatic Access
How do you control programmatic access?
- [ ] **Define programmatic access requirements**: Clearly define access requirements for automated or programmatic access to reduce the risks from unnecessary privileges.
- [ ] **Grant least privileges**: Grant automated or programmatic access only the minimum privileges you have defined to reduce the risk of unauthorized access.
- [ ] **Automate credential management**: Automate credential management to enforce minimum privileges and disable unused credentials. Automate auditing, reporting, and management of dynamic authentication.
- [ ] **Allocate unique credentials for each component**: Credentials are not shared between any component to help segregation and traceability. For example, use different IAM roles for AWS Lambda functions and EC2 instances.
- [ ] **Grant access through roles or federation**: Use IAM roles or federation instead of IAM users or static access keys to allow for secure programmatic access.
- [ ] **Implement dynamic authentication**: Credentials are dynamically acquired and frequently rotated by a service or system.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 4. Security Events
How do you detect and investigate security events?
- [ ] **Define requirements for logs**: Define requirements for retention and access control for logs to meet your organizational, legal, and compliance requirements.
- [ ] **Define requirements for metrics**: Collecting metrics and defining baselines allows you to gain insights to potential security threats.
- [ ] **Define requirements for alerts**: Define who should receive alerts and what they should do with the alerts they receive.
- [ ] **Configure service and application logging**: Configure logging throughout the workload, including application logs, AWS services logs, and resource logs.
- [ ] **Analyze logs centrally**: All logs should be collected centrally and automatically analyzed to detect anomalies and indicators of malicious activity or compromise.
- [ ] **Automate alerting on key indicators**: Key indicators, including metrics and events related to security, should be monitored and trigger automated alerts based on thresholds.
- [ ] **Develop investigation processes**: Develop processes to investigate different types of events, including escalation paths for incident response processes.
 
[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 5. Emerging Security Threats
How do you defend against emerging security threats? 

- [ ] **Keep up to date with organizational, legal, and compliance requirements**: Stay up to date with organizational, legal, and compliance requirements that enable you to adjust your security posture to comply.
- [ ] **Keep up to date with security best practices**: Stay up to date with both AWS and industry security best practices to evolve protection of the workload.
- [ ] **Keep up to date with security threats**: Understand attack vectors by staying up to date with the latest security threats. This helps you implement detective and preventive controls.
- [ ] **Evaluate new security services and features regularly**: Evaluate security services from both AWS and APN Partners, including new features to limit risk of threats.
- [ ] **Define and prioritize risks using a threat model**: Use a threat model to identify and maintain an up to date register of potential threats. Prioritize your threats and adjust your security posture to respond.
- [ ] **Implement new security services and features**: Adopt security services and features to implement controls that help protect your workload.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 6. Networks
How do you protect your networks?

- [ ] **Define network protection requirements**: Define controls for protection of your networks to meet your organizational, legal, and compliance requirements.
- [ ] **Limit exposure**: Limit the exposure of the workload to the internet and internal networks by only allowing minimum required access.
- [ ] **Automate configuration management**: Enforce and validate secure configurations automatically by using a configuration management service or tool to reduce human error.
- [ ] **Automate network protection**: Automate protection mechanisms to provide a self-defending network based on threat intelligence and anomaly detection.
- [ ] **Implement inspection and protection**: Inspect and filter your traffic at the application level; for example, by using a web application firewall, to help protect against threats.
- [ ] **Control traffic at all layers**: Apply controls for controlling both ingress and egress traffic, including data loss prevention. For Amazon Virtual Private Cloud (VPC) this includes security groups, Network ACLs, and subnets. For AWS Lambda, consider running in your private VPC to control traffic.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 7. Compute Resources
How do you protect your compute resources?

- [ ] **Define compute protection requirements**: Define the protection controls for your compute resources to meet your organizational, legal, and compliance requirements.
- [ ] **Scan for and patch vulnerabilities**: Frequently scan for and patch vulnerabilities in your code base and in your infrastructure to help protect against new threats.
- [ ] **Automate configuration management**: Enforce and validate secure configurations automatically by using a configuration management service or tool to reduce human error.
- [ ] **Automate compute protection**: Automate defense with intrusion prevention, including the ability to protect against unknown threats; for example, use virtual patching.
- [ ] **Reduce attack surface**: Reduce the attack surface, including hardening EC2 operating systems and configuring container and serverless resources, to help limit exposure.
- [ ] **Implement managed services**: Implement services that manage resources, such as Amazon RDS, AWS Lambda, and Amazon ECS, to reduce security maintenance tasks.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 8. Data
How do you classify your data?

- [ ] **Define data classification requirements**: Define data classification requirements to meet your organizational, legal, and compliance requirements.
- [ ] **Define data protection controls**: Protect data according to its classification level; for example, secure publicly accessible data by using best practices while protecting sensitive data with additional controls.
- [ ] **Implement data identification**: Classify data with easily identifiable indicators; for example, use tags for Amazon S3 buckets and objects that classify the data in the buckets.
- [ ] **Automate identification and classification**: Automate identification and classification of data to reduce the risk of human error.
- [ ] **Identify the types of data**: Be aware of the types of data in your workload to help you implement controls to meet organizational, legal, and compliance requirements.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 9. Data At Rest
How do you protect your data at rest? 

- [ ] **Define data management and protection at rest requirements**: Define data management and protection at rest requirements, such as encryption and data retention, to meet your organizational, legal, and compliance requirements.
- [ ] **Implement secure key management**: Encryption keys must be stored securely, and rotated with strict access control; for example, by using a key management service such as AWS Key Management Service. Consider using different keys for segregation of different data classification levels and retention requirements.
- [ ] **Enforce encryption at rest**: Enforce your defined encryption requirements based on the latest standards and best practices to help protect your data at rest.
- [ ] **Enforce access control**: Enforce access control with least privileges and mechanisms, including backups, isolation, and versioning, to help protect your data at rest. Consider what data you have that is publicly accessible.
- [ ] **Provide mechanisms to keep people away from data**: Keep all users away from directly accessing sensitive data. For example, provide a dashboard instead of direct access to a data store, and provide tools to indirectly manage the data.
- [ ] **S3 bucket access**: Ensure that no S3 Buckets are publicly readable/writeable unless required by the business.
- [ ] **EBS**: Encrypt data stored in EBS as an added layer of security.
- [ ] **RDS**: Encrypt Amazon RDS as an added layer of security.
- [x] **Restrict access to RDS instances**: Decrease the risk of malicious activities such as brute force attacks, SQL injections, or DoS attacks.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 10. Data In Transit
How do you protect your data in transit?

- [ ] **Define data protection in transit requirements**: Define data protection in transit requirements, such as encryption standards, based on data classification to meet your organizational, legal, and compliance requirements. Best practices are to encrypt and authenticate all traffic, and to enforce the latest standards and ciphers.
- [ ] **Implement secure key and certificate management**: Store encryption keys and certificates securely and rotate them with strict access control; for example, by using a certificate management service such as AWS Certificate Manager.
- [ ] **Enforce encryption in transit**: Enforce your defined encryption requirements based on the latest standards and best practices to help you meet your organizational, legal, and compliance requirements.
- [ ] **Automate detection of data leak**: Use a tool or detection mechanism to automatically detect attempts to move data outside of defined boundaries; for example, to detect a database system that is copying data to an unknown host.
- [ ] **Authenticate network communications**: Verify the identity of communications by using protocols, such as Transport Layer Security (TLS) or IPsec, to reduce the risk of data tampering or loss.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 11. Incidents
How do you respond to an incident?

- [ ] **Identify key personnel and external resources**: Identify internal and external personnel and resources that would help your organization respond to an incident.
- [ ] **Identify tooling**: Identify tooling that would help your organization respond to an incident.
- [ ] **Develop incident response plans**: Create incident response plans, starting with the most likely scenarios for your workload and organization. Include how you would communicate and escalate both internally and externally.
- [ ] **Automate containment capability**: Automate containment of an incident to reduce response times and organizational impact.
- [ ] **Identify forensic capabilities**: Identify the forensic investigation capabilities that are available, including external specialists.
- [ ] **Pre-provision access**: Ensure that security personnel have the correct access pre-provisioned into AWS so that an appropriate response can be made to an incident.
- [ ] **Pre-deploy tools**: Ensure that security personnel have the right tools pre-deployed into AWS so that an appropriate response can be made to an incident.
- [ ] **Run game days**: Practice incident response game days (simulations) regularly, incorporate lessons learned into plans, and continuously improve responses and plans.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## 12. AWS Auditing
This capability allows organizations to continuously monitor activities in AWS for compliance auditing and post-incident forensic investigations.

- [ ] **Enable CloudTrail**: Across all geographic regions and AWS services to prevent activity monitoring gaps.
- [ ] **Turn on CloudTrail log file validation**: Any changes made to the log file itself after it has been delivered to the S3 bucket is trackable to ensure log file integrity.
- [ ] **Enable access logging for CloudTrail S3 bucket**: Track access requests and identify potentially unauthorized or unwarranted access attempts.
- [ ] **Turn on multifactor authentication (MFA)**: To delete CloudTrail S3 buckets, and encrypt all CloudTrail log files in flight and at rest.

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)

## Reference
[AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
![Shared Responsibility Model](https://github.com/rojosnow/meta/blob/master/assets/aws-shared-responsibility.jpg)

[^ Top](https://github.com/rojosnow/meta/wiki/AWS-Security-Checklist-(Full)#table-of-contents)