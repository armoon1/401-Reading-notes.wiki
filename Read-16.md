## What were the three commands used for the attack?
• Get Credentials - First command when executed obtained security
credentials known as ****-WAF-Role account (an IAM account) for an
elevated role access AWS Web Application Firewall (WAF)
• List Buckets - Second command, when executed, used the security
credentials *****-WAF-Role account to list files and folders (aka S3 buckets)
• Download Files - Third command, when executed used the *****-WAF-Role
account to download files that were accessible by the credentials.

## What misconfiguration of AWS components allowed the attacker to access sensitive data?
The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/
ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint using
http://169.254.169.254/iam/security-credentials command

## What are two of the AWS Governance practices that could have prevented such attack?
1. 	 Review all access paths and permissions from human identities or non-human identities (e.g., ec2
	 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management 		
	 (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data.
2. 	 AWS lists a few basics here https://aws.amazon.com/premiumsupport/knowledge-center/secure-	
	 s3-resources/. Zscaler Workload Posture with Cloud Security Posture Management (CSPM) 	 	
	 automates 100’s of these policies. It provides security and compliance views across all AWS, 	 	
	 including verification of the use of version 2 of the EC2 Metadata service instead of version 1 that
	 would have prevented the compromise of the credentials.

## Things I want to know more about
AWS

source: https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf



