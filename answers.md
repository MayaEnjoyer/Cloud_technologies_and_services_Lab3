<h1 align="center">
 <img src="images/intro2.png">
  <br />
Cloud Computing and services
</h1>

#### In this work, we will do the job about cloud technologies and services. This work was created for the purpose of educational content, as an assignment for the discipline "Cloud Technologies" of the Kyiv College of Communications.

Topic: Registration and introduction to the AWS cloud environment

#### Goal: Registration and familiarization with the popular cloud provider AWS, account registration and review of its interface

>The work was performed by: Bilous Maya, Hubar Maksym, Slyusarchuk Anton, Mykhalyov Vladislav

---

![Cloud Computing](images/Cloud_Computing1.gif)

<h1 align="center">

    Before we start, let's do some preliminary preparation tasks:

</h1>

>Performed by Mykhalyov Vladislav:

### 1) The main concepts and terms that were discussed in the first video:

#### Global Infrastructure: 

| Term                   | Definition                                                                                                                  |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Region                 | A geographic area containing multiple, isolated Availability Zones and acting as a data residency boundary.                 |
| Availability Zone (AZ) | An isolated data center (or group) within a Region with independent power, cooling, and networking for high availability.   |
| Edge Location          | A global PoP used by edge services (e.g., CloudFront, Route 53) to cache content and reduce latency.                        |
| Local Zone             | An AWS extension close to large population/industry centers to deliver single-digit-ms latency.                             |
| Wavelength Zone        | AWS infrastructure embedded in telecom networks to enable ultra-low-latency mobile edge computing.                          |
| Outposts               | Fully managed AWS hardware installed on-premises, bringing native AWS services to your data center.                         |

#### VPC Networking:

| Term                             | Definition                                                                                       |
|----------------------------------|--------------------------------------------------------------------------------------------------|
| VPC (Virtual Private Cloud)      | A logically isolated virtual network in AWS where you define IP ranges, subnets, and routing.    |
| Subnet (Public/Private)          | An IP range inside a VPC; public subnets route to the Internet Gateway, private subnets do not.  |
| Route Table                      | Rules that determine how traffic from subnets is directed (e.g., to IGW, NAT, peering).          |
| Internet Gateway (IGW)           | A horizontally scaled component that connects a VPC to the public internet.                      |
| NAT Gateway                      | A managed NAT service that lets private subnets initiate outbound internet connections securely. |
| VPC Endpoint (Gateway/Interface) | Private connectivity from a VPC to AWS services over the AWS network, not the public internet.   |
| Elastic IP                       | A persistent public IPv4 address you can remap between resources in a Region.                    |

#### Network Security:

| Term                | Definition                                                                                            |
|---------------------|-------------------------------------------------------------------------------------------------------|
| Security Group (SG) | A stateful instance-level firewall that allows inbound/outbound traffic on specified ports/protocols. |
| Network ACL (NACL)  | A stateless subnet-level filter with ordered allow/deny rules for inbound and outbound traffic.       |

#### Compute: 

| Term                            | Definition                                                                                  |
|---------------------------------|---------------------------------------------------------------------------------------------|
| EC2                             | Resizable virtual machines with numerous instance families and sizes.                       |
| AMI                             | A bootable image (OS + software) used to launch EC2 instances.                              |
| EBS                             | Persistent block storage volumes for EC2 with snapshot support and performance classes.     |
| Elastic Load Balancer (ALB/NLB) | Managed L7/L4 load balancing across targets with health checks and autoscaling integration. |
| Auto Scaling                    | Automatic horizontal scaling of EC2 fleets based on metrics or schedules.                   |

#### Containers & Serverless:

| Term              | Definition                                                                          |
|-------------------|-------------------------------------------------------------------------------------|
| ECS               | Managed container orchestration supporting EC2 and serverless Fargate launch types. |
| EKS               | Managed Kubernetes control plane with native AWS integrations.                      |
| Fargate           | Serverless compute engine for running containers without managing servers.          |
| Lambda            | Event-driven serverless functions with millisecond billing and automatic scaling.   |
| Elastic Beanstalk | PaaS that provisions and manages infrastructure for application deployments.        |
| Lightsail         | Simplified VPS/containers/databases with predictable pricing for small projects.    |

#### Storage:

| Term                     | Definition                                                                                 |
|--------------------------|--------------------------------------------------------------------------------------------|
| S3 (Standard/IA/Glacier) | Durable object storage with multiple storage classes and lifecycle tiering.                |
| Lifecycle Policy         | Rules that transition/expire S3 objects across storage classes over time.                  |
| EFS                      | Elastic NFS file system for shared POSIX access across instances/containers.               |
| FSx (Windows/Lustre)     | Managed file systems for SMB/Active Directory (Windows) and high-performance HPC (Lustre). |

#### Databases:

| Term                          | Definition                                                                                               |
|-------------------------------|----------------------------------------------------------------------------------------------------------|
| RDS                           | Managed relational databases (MySQL, PostgreSQL, SQL Server, Oracle, MariaDB) with backups and patching. |
| Aurora                        | Cloud-native, MySQL/PostgreSQL-compatible database with decoupled storage and high performance.          |
| DynamoDB                      | Fully managed NoSQL key-value/document database with single-digit-ms latency and on-demand scaling.      |
| ElastiCache (Redis/Memcached) | Managed in-memory cache to reduce database load and latency.                                             |

#### Analytics & Data:

| Term       | Definition                                                                   |
|------------|------------------------------------------------------------------------------|
| Redshift   | Managed, columnar data warehouse for petabyte-scale analytics using SQL.     |
| Athena     | Serverless SQL queries directly on data in S3 (e.g., Parquet/CSV/JSON).      |
| Glue       | Serverless ETL, Data Catalog, and workflow orchestration for data pipelines. |
| EMR        | Managed big-data clusters for Spark/Hadoop/Hive/Presto.                      |
| QuickSight | Cloud BI for dashboards, visuals, and embedded analytics.                    |

#### Identity & Access:

| Term                       | Definition                                                                           |
|----------------------------|--------------------------------------------------------------------------------------|
| IAM (users/roles/policies) | Fine-grained permissions and identities for people and services using JSON policies. |
| Organizations / SCP        | Multi-account governance with centralized billing and service control policies.      |
| IAM Identity Center (SSO)  | Single sign-on to AWS accounts and apps with role-based access.                      |

#### Observability & Governance:

| Term                             | Definition                                                                    |
|----------------------------------|-------------------------------------------------------------------------------|
| CloudWatch (Metrics/Logs/Alarms) | Metrics collection, log aggregation, dashboards, and alerting.                |
| CloudTrail                       | Audit trail of API calls, who-did-what-and-when across your accounts.         |
| Config                           | Continuous recording of resource configurations and compliance against rules. |
| Systems Manager (SSM)            | Fleet management (Run Command, Session Manager, Patch, Parameter Store).      |

#### Edge & Global Services:

| Term               | Definition                                                                                         |
|--------------------|----------------------------------------------------------------------------------------------------|
| CloudFront         | Global CDN that caches and delivers content securely with low latency.                             |
| Route 53           | Authoritative DNS with health checks and advanced routing policies.                                |
| Global Accelerator | Anycast front door that routes user traffic over the AWS network for performance and availability. |

#### Security & Encryption:

| Term                                         | Definition                                                                                    |
|----------------------------------------------|-----------------------------------------------------------------------------------------------|
| KMS                                          | Managed keys and cryptographic operations for data encryption at rest/in transit.             |
| Secrets Manager / Parameter Store            | Secure storage and rotation/versioning of secrets and configuration.                          |
| AWS WAF / Shield                             | Managed web application firewall and DDoS protection for internet-facing apps.                |
| GuardDuty / Inspector / Macie / Security Hub | Threat detection, vulnerability scanning, sensitive-data detection, and findings aggregation. |

#### Migration & Data Transfer:

| Term                            | Definition                                                            |
|---------------------------------|-----------------------------------------------------------------------|
| DMS                             | Database migration/replication with minimal downtime.                 |
| Snow Family                     | Physical appliances for offline bulk data transfer to/from AWS.       |
| DataSync                        | Accelerated online data movement between on-prem and AWS storage.     |
| Transfer Family (SFTP/FTPS/FTP) | Managed file transfer endpoints backed by S3/EFS (no servers to run). |

#### DevOps / CI-CD:

| Term         | Definition                                                                |
|--------------|---------------------------------------------------------------------------|
| CodeCommit   | Managed, private Git repositories in AWS.                                 |
| CodeBuild    | Serverless build service for compiling, testing, and packaging code.      |
| CodeDeploy   | Automated deployments to EC2/ECS/Lambda with health checks and rollbacks. |
| CodePipeline | Orchestrated CI/CD pipelines across build/test/deploy stages.             |
| Cloud9       | Browser-based IDE with native AWS/IAM integration.                        |

#### Cost & Control:

| Term               | Definition                                                                                      |
|--------------------|-------------------------------------------------------------------------------------------------|
| Free Tier          | Limited free usage quotas to explore and learn AWS services.                                    |
| On-Demand          | Pay-as-you-go pricing with no long-term commitments.                                            |
| Reserved Instances | Commit to instance families/terms (1–3 years) for significant discounts.                        |
| Savings Plans      | Flexible commitment ($/hour) for EC2/Fargate/Lambda discounts across instance families/Regions. |
| Spot Instances     | Deeply discounted spare capacity with interruption risk.                                        |
| Cost Explorer      | Visualization and analysis of historical and forecasted AWS costs.                              |
| AWS Budgets        | Budget thresholds with alerts for cost/usage/RI-SP coverage.                                    |

### 2) Why do you need MFA, how to set it up in AWS:

#### Why MFA in AWS?
Multi-factor authentication (MFA) is a login process that consists of multiple steps and requires the user to provide additional information beyond their password. For example, in addition to their password, the system may ask the user to provide a code sent to an email address, answer a security question, or scan their fingerprint. This second form of authentication can help prevent unauthorized access to an account if the system password has been compromised.

MFA is required to add a second factor to your password/keys and significantly reduces the risk of account compromise (phishing, password reuse, leaked keys). AWS explicitly recommends and gradually requires MFA for root.

Supported MFA options in AWS:

- Virtual MFA (TOTP app): Google/Microsoft Authenticator, 1Password, etc. Easy to deploy, reserve a second device.

- FIDO2 / Passkey / Security key: Hardware keys (YubiKey, passkey platforms on laptop/smartphone), resistant to phishing.

- Hardware TOTP tokens (key fob): Separate OTP (OATH) key fobs. Suitable for strict requirements.

####  How to enable MFA:

🟣 To enable MFA for the root user, we need to log in as root, then click Account name (top right) and Security credentials. Next, in the Multi-factor authentication (MFA) block, select Assign MFA device, and select the type (Virtual / Security key / Hardware token), and then scan the QR or register the key by entering 2 OTPs, then click Assign.

🟣 And in order to enable MFA for an IAM user, we need to go to the IAM console → Users → <user> → Security credentials → Assign MFA device (similar to root). And for users to manage MFA themselves, we need to provide a policy with access only to their own MFA.

🟣 But in order to enable MFA for AWS IAM Identity Center (SSO), you need to do almost nothing, because MFA is enabled by default in Identity Center, and the administrator can choose MFA types, require MFA when logging in from a new device/IP, etc. To do this, you need to go to Settings → Authentication → Multi-factor authentication.

### 3) What is Amazon Budgets for and what are the configuration options:

#### Amazon Budgets is an “early warning” for financial discipline in AWS: where we set spending or usage limits, and the service constantly compares actual and forecasted figures with our thresholds and instantly notifies when the budget is approaching or has already been exceeded. It helps to see where exactly costs are growing (by account, service, region, tag), monitor the effectiveness of Reserved Instances/Savings Plans commitments (coverage/utilization), and, if necessary, automatically apply “brakes” — for example, temporarily prohibiting the creation of new resources or launching optimization processes. In addition, Budgets sends regular reports to the team, so managers and FinOps/DevOps have transparency of the state of funds without manual routine.

#### When setting up a budget, we choose the type (in money - Cost, in units - Usage, or for RI/Savings Plans - Coverage/Utilization/Cost), frequency (daily, monthly, quarterly, annually), model (one-time or recurring), and we can also set a plan for several periods or enable automatic adjustment of the amount based on history/forecast. Next, the scope and filters are defined: the entire account or individual slices by Service, Region, Availability Zone, Linked account, Usage/Instance type or Tag (for example, our project, `Project=AIMeetMate`). Thresholds for notifications are set as actual or forecast values ​​in percentages or in absolute values, and alerts are delivered to email and/or via SNS (further easily set up in Slack/Teams via AWS Chatbot). In addition to notifications, Budget Actions are available: attach/remove an IAM policy that blocks the creation of expensive resources, or trigger your runbooks via SNS/Automation/Lambda. For reporting, you can enable daily/weekly/monthly reports to multiple addresses. But keep in mind that Budgets data is updated several times a day (this is a monitoring tool, not “real-time” telemetry). This combination of parameters allows you to precisely adjust the budget to the project, environment, and team processes.

### 4) What is the purpose of IAM policy and how do I configure permissions for different users?

An IAM policy is a JSON-based rule description that defines who (identity or resource principal) can do what (AWS service actions) on what (specific or generalized resources) and under what conditions (Context/Condition). By default, AWS uses an “implicit deny” policy: nothing is allowed unless explicitly allowed, so any “explicit deny” takes precedence over “allow.” Policies come in several types and are applied at different levels:

- identity-based (AWS managed, customer managed, inline) are attached to users/groups/roles;
- resource-based are placed on the resources themselves (S3, KMS, SQS, SNS, API Gateway) and determine who can access this resource externally;
- permissions boundaries narrow the “ceiling” of rights that an administrator or user can assign to themselves or others; session policies temporarily narrow permissions within an STS session;
- SCPs (Service Control Policies) are applied at the AWS Organizations/OU level as "rails" that will not allow you to go beyond corporate boundaries (even if individual accounts try to expand their rights).

#### How to set permissions for different users: 

Start by separating identities into “human” and “machine”. For humans, the best practice is SSO via AWS IAM Identity Center: users authenticate to your IdP (Google/Microsoft/Okta), gain access not directly, but by assigning permission sets (policy sets) to specific accounts and roles. This immediately gives MFA, centralized account shutdown, and an attributive access model. For machine identities, use roles: EC2/ECS/EKS/Lambda get instance/task roles with temporary credentials instead of static keys.

Next, you need to define personas and environment levels. A typical matrix:
```
Developer (deploy to dev/stage),
Operator (operate prod without changing policies),
Analyst/ReadOnly (read metrics/logs/data),
Auditor (audit configurations/CloudTrail without changing resources).
```
Each person has a separate permission set with the minimum required actions (least privilege) and a clear scope (e.g., only project resources). To separate environments, create separate "Dev/Stage/Prod" roles with different restrictions and require MFA to elevate privileges in the production role, and you also need to reduce session duration in prod.

In order not to “sew” permissions manually for each resource, you need to switch to ABAC (attribute-based access control): and consistently tag resources (for example, Project=AIMeetMate, Env=Prod|Stage|Dev, Owner=TeamX) and use these tags in policy conditions (allowing access only to resources with matching tags). This way we will immediately get a scalable model where new resources will automatically fall under the correct permissions if they are correctly tagged.

For delegation and self-service of developers, you need to set permissions boundary: this is the “upper limit” beyond which a user or automation will not be able to go even if it has the right to attach other policies. A useful template is “allow to create/delete only those resources that are marked with certain tags, and also prohibit IAM/Organizations/KMS-high risk operations”. At the organization level, enable SCP guardrails: limit the allowed regions, also require KMS encryption, and prohibit actions like iam:*.

Also, don’t forget about resource-based policies on data and integration:

🟣 for S3, we use bucket policy to allow access only to certain roles or accounts;

🟣 for KMS — key policy with a clear list of key administrators and consumer roles;

🟣 for SQS/SNS/API Gateway — ban “*” and open only to the necessary principals or VPC endpoints. At the policy condition level, we use context keys: we require aws:MultiFactorAuthPresent=true for sensitive operations.

We can also verify the quality of the settings using CloudTrail, IAM Access Analyzer, IAM Policy Simulator/Access Advisor, and periodic reviews of least privilege rights. To do this, minimize IAM users with passwords/keys: it is recommended to prefer SSO and roles with temporary credentials.

### 5) What are the options for adding IAM policy when creating a new user:

| Option in the wizard                    | Short description                                                                                                           | When to use                                                                                  | Benefits                                                              | Risks / notes                                                                         |
|-----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Add user to group**                   | Adds a user to one/several IAM groups with already attached policies (AWS Managed / Customer Managed).                      | Basic and recommended way to manage rights by roles (Developers, Operators, ReadOnly, etc.). | Centralized management, scalability, easy auditing.                   | Need to maintain up-to-date policies at the group level.                              |
| **Copy permissions from existing user** | Clones group membership and directly attached policies of another user.                                                     | Fast onboarding for typical roles.                                                           | Saves time when creating similar accounts.                            | Easy to "inherit" unnecessary rights; subsequent review/cleanup is required.          |
| **Attach policies directly**            | Attaches policies directly to the user (AWS Managed or custom).                                                             | Exceptional/temporary access when groups are not applicable.                                 | Point-in-time control in non-standard cases.                          | Poorly scales, makes auditing and cleaning up excessive permissions difficult.        |
| **Set permissions boundary**            | Defines a “ceiling” of permissions: above which the user will not be able to rise, even if they are given broader policies. | Delegation with control (dev self-service, restrictions by tags/actions).                    | Prevents escalation of permissions, provides safe delegation.         | Does not grant permissions by itself; requires a thoughtful model of conditions/tags. |
| **Create user without permissions**     | Creates a user without policies; permissions are assigned later (via groups/roles/IaC processes).                           | Controlled onboarding when access is determined by other processes.                          | Minimizes initial risks, forces permission to be granted consciously. | Clear follow-up steps with access assignment are required.                            |

>Performed by Slyusarchuk Anton:

### 6) Description of how you can write and set policies for access control through IAM Policies:

An IAM policy is a formal description of permissions: who can perform which actions on which resources and under what conditions. By default, everything is denied (implicit deny), an explicit deny takes precedence over permission. Policies can be identity-based (attached to users/groups/roles) and resource-based (stored on a resource — S3, KMS, SQS, SNS, API Gateway), and there are also permissions boundaries, session policies, and organizational SCPs. When writing policies, follow the principle of least privilege: define personas (Developer/Operator/ReadOnly), environments (Dev/Stage/Prod), precise actions and resources, and set fine-grained restrictions through conditions (MFA, allowed regions, access source — IP/VPC endpoint, TLS, tag matching). To scale the model, use ABAC: consistently tag resources (`Project`, `Env`, `Owner`) and bind access to these attributes — new resources will automatically fall into the correct scope.

#### How to apply policies in the organization:
- For people — SSO via IAM Identity Center with MFA and assignment of roles (permission sets) to the necessary accounts;
- For applications/automation — roles (EC2/ECS/EKS/Lambda) with temporary credentials, without long-lived keys.

And for safe delegation, you need to use permissions boundaries (for example, it is allowed to create resources only with certain tags, but without rights to IAM/Organizations). At the organization level, you need to turn off SCP as “rails”: allowed regions, mandatory encryption, prohibition of dangerous services/actions. Apply resource policies where natural: S3 bucket policy for cross-account access only to the necessary roles, KMS key policy with separation of administrators and consumers, SQS/SNS/API Gateway — without wide “*”.

#### Quality Control and Operations:
It is important to test policies in Policy Simulator, track actions via CloudTrail, look for overexposed resources using Access Analyzer, periodically clean up unused privileges (Access Advisor). Also, require MFA for elevated roles, reduce session duration in prod, keep a “break-glass” role with strict MFA and a short TTL.

### 7) Description of how to switch between roles for secure access to different resources using Switching IAM Roles:

#### What is Switching IAM Roles?
Switching IAM Roles is a secure way to temporarily "try on" another role with a different set of permissions, without creating extra users or using root. It is used in multi-account (prod/stage/dev), for separation of duties (read vs. operate), "break-glass" access, and cross-account tasks.

1) In order to switch using the console, without SSO, we need to click on our name in the upper right corner of the console → Switch role → specify Account ID/alias and Role name → (optional) color/label → Switch Role. The console will change the header (role name and color). After that, all actions are now performed on behalf of this role. To return, in the profile menu again, click Back to or select another role. For frequent switching, it is convenient to save “favorites” or use direct links to the switch-URL.
2) In order to switch through AWS IAM Identity Center (SSO), you need to go to the SSO portal, after which we will see a list of accounts and roles (permission sets) and click to open the desired role in the console. Advantages of this method: MFA "out of the box", centralized sessions, fewer local keys.
3) In order to switch via CLI/SDK, you need to configure a profile that "trusts" the source profile and performs AssumeRole, specifying the MFA serial number if necessary. Then you need to run commands with this profile. But the main thing to remember is that role chaining limits the duration of the session, and long role chains complicate auditing.

### 8) Description of how to limit maximum permissions for IAM roles and users using Permissions Boundary:

Permissions Boundary is the “maximum ceiling” of rights for a specific user or IAM role. It does not grant access, but only restricts what is already allowed by other policies. Effective permissions = intersection of what our identity-based policies allow and what the boundary allows. Any explicit deny elsewhere (resource policy, SCP, identity policy) always wins. Boundary does not apply to root, and you cannot attach it to service-linked roles — it works for regular users/roles.
This is necessary when delegation with control (so that devs/CI can create resources "within the fence"), temporary access for the project, cutting off escalation risks (so that no one gets iam:* or access to "expensive" services), separation of environments (prod/stage/dev).

In order to build a boundary (logic, without JSON), you need to formulate the “maximum that is allowed” for this role/user: what services and actions are generally permissible. Everything that is not in the boundary will be cut off even if “somewhere” it is allowed. Next, you need to add conditions (Conditions) as safety rails. The boundary can “Allow, but only if…”:

- resource/request tags are present (ABAC: Project=AIMeetMate, Env=Dev|Stage|Prod),

- calls come from the desired region,

- user login — with MFA,

- access to services — only through VPC endpoints / private network.

This is what gives fine-grained control without manually listing each ARN.

You should also disable risk planes by default. That is, they simply should not be included in the boundary category like iam:*, organizations:*, uncontrolled kms:*, full of admins for "expensive" services (for example, launching large GPU instances). If the actions are not in the boundary, they are impossible.

Next, you just need to divide the boundary by environments. For example, in the Prod-boundary, only reading logs and limited exploitation, and in the Dev-boundary, a wider space for experiments. This reduces the temptation to "work as a pro as a dev."

#### Where and how to apply boundary:

The first thing to do is to create a boundary policy (IAM → Policies): this is what describes the “maximum allowed” + conditions (tags, regions, MFA, network).

Next, you need to attach a boundary to the principal: IAM → Users/Roles → Permissions boundary → and choose your policy. From now on, all permissions of this user/role are limited by the boundary.

After that, you need to force all new principals to have a boundary:

To do this, you need to give the dev administrator the right to create users/roles only if they specify our boundary when creating them.

At the organization level, you need to add SCP guardrails, which blocks the creation of roles/users without your boundary. This removes the “loophole” to bypass the framework.

But in the end, we need to move the boundary to CI/CD: this will make the pipelines receive roles from the boundary, and on behalf of such roles, IaC will be able to create/modify only what is included in our "maximum".

### 9) How to track and analyze user and service activity in AWS using CloudTrail:

To track and analyze the actions of users and services in AWS, the third video suggests relying on AWS CloudTrail as a “source of truth” about who did what, when, and from where in our account. It will look something like this: to quickly view events, we use Event history in the console (the last 90 days of management events — logins, resource creation/deletion, configuration changes, etc.), filter by Event name/User/Resource/IP/time and immediately see the details of the request/response — this is enough for quick checks and micro-investigations. For a more consistent audit, we create a Trail “for all regions” (enable global service events) and write logs to a separate S3 bucket (with SSE-KMS, log file validation, and preferably with Object Lock WORM and lifecycles for economy) and stream in parallel to CloudWatch Logs, where based on metrics we set alarms for critical events: ConsoleLogin (success/error), root activity, stopping or changing CloudTrail (StopLogging/UpdateTrail), attempts at unauthorized actions (UnauthorizedOperation/AccessDenied), changes to S3/KMS policies, etc. When more flexible analysis is needed, we can connect CloudTrail Lake (SQL queries on events) or Athena/OpenSearch for investigations into a longer history, and if we need to detect unusual patterns, we can enable CloudTrail Insights, which highlights anomalies based on the rate of API calls/errors.

The most expensive layer — Data events (data access, such as s3:GetObject or Lambda calls) — is enabled selectively: only on critical buckets/functions/tables to see “who read/wrote data”.

Basic security “benchmark”: one organizational multi-region Trail for all accounts with centralized S3 storage and KMS, separate roles for read-only auditing, mandatory MFA for any actions on CloudTrail/S3/KMS and CloudWatch alarms for key events and finally regular checks that logging is not stopped.

A typical incident runbook is built like this: first, we record the time/IP/identity, then we look for events in Event history/Lake, and look at requestParameters/responseElements, then we correlate with CloudWatch/GuardDuty and recreate the chain of actions (where rights were raised, what was created/modified/deleted), after which we revoke sessions/keys, temporarily set deny/SCP, and rotate secrets/KMS and draw up a postmortem.

### 10) Purpose of Policy Simulator:

IAM Policy Simulator is a tool for securely checking permissions before we apply policies in production. It simulates AWS authorization and shows whether a specific action (service API call) will be Allow or Deny for the selected user/role, taking into account the attached policies and conditions. In practice, it is used to:

🟣 find reasons for AccessDenied/excessive rights;

🟣 check “least privilege” before deployment (including with new conditions on MFA, IP, VPC endpoint, tags);

🟣 compare different versions of policies and answer “why is it allowed/denied”.

How the checks work:
We choose a principal (user/role), specify the service and actions, set the Resource ARN(s) and substitute the context if necessary (for example, `aws:MultiFactorAuthPresent=true`, `aws:SourceIp`, `aws:ResourceTag/Project`, etc.). The simulator applies standard AWS authorization logic (implicit deny → explicit allow → explicit deny wins) and returns a detailed verdict for each action, including an explanation of which policy/condition was affected.

---

<h1 align="center">

    Practical tasks:

</h1>

>Performed by Hubar Maksym:

### 1) Register an AWS Free Tier account:

#### To do this, we need to go to the AWS home page: `aws.amazon.com`. Then in the upper right corner, click Create an AWS Account.

![Cloud Computing](images/Cloud_Computing1.png)

#### Next, we need to enter the Email and account name. After that, we need to click Verify email address. After that, we need to enter the code from the email, and click Verify.

![Cloud Computing](images/Cloud_Computing2.png)

#### After successful verification, we are taken to a form where we must select the account type and contact information.

![Cloud Computing](images/Cloud_Computing3.png)

![Cloud Computing](images/Cloud_Computing4.png)

####  Next, we are redirected to payment information, at this point we need to add a bank card and AWS will perform a temporary small authorization (reversible).

![Cloud Computing](images/Cloud_Computing5.png)

#### Next, we check the phone number.

![Cloud Computing](images/Cloud_Computing6.png)

#### After we have verified the phone number, all we have to do is click Go to the AWS Management Console and log in as the Root user.

### 2) To set up MFA for an account:

#### In order to enable MFA for the root account, we need to log in as root, for this we can go to the site: `https://aws.amazon.com/console/` then click Sign in → Root user → Email → Password. After logging in, we need to go to the security page, to do this we need to click on the account name in the upper right corner and then My Security Credentials. Next, we need to add an MFA device in the Multi-factor authentication (MFA) section in Assign MFA device.

After that, we can select the type:

- Authenticator app (Virtual MFA device)

- Security key (FIDO2/U2F, Passkey)

- Hardware TOTP token

🟣 If we choose Authenticator app (TOTP), then a QR code will be generated, for which we need to open an application, such as: Google/Authy/1Password and click “Add account / Scan QR”. After that, it remains to enter two codes (6-digit), which will change every 30 seconds, after which we need to click Add MFA.

🟣 If we choose Security key (FIDO2/Passkey), then for this we need to click Register security key, then insert the key or select the built-in Passkey, then set the PIN, after which we need to touch the sensor and click Finish.

In order to check the MFA status, we will look at the status, which should change to Assigned.

#### And in order to enable MFA for an IAM user, we need to log in to the account as an IAM user. Then click IAM Console → Users → and our user, then we open the Security credentials tab, go to the Assigned MFA device and Manage sections. After that, we just need to repeat the steps for binding MFA (Authenticator app or Security key) as we described above.

### 3) Creating your first “Zero Spend Budget”: 

#### In order to create our first budget, we need to open Budgets, to do this we need to log in to the AWS Management Console under our user, and in the menu at the top find Billing and Cost Management and go to Budgets. Next we create a Cost budget, to do this we need to click Create budget, and select Cost budget and click Next.

#### Next, we need to configure the general budget parameters, such as:

- Name: ZeroSpend-Monthly-All (or another option).

- Period: Monthly.

- Budget renewal type: Recurring.

- Budgeting method: Fixed and Amount = 0 (allowed).

- If the interface does not accept 0 in the account, then you can set 0.01 and in alerts also 0.01.

- Time unit / Start month — by default.

#### Next, we have Scope and filter settings, so for the training "siren" it is most convenient to track the entire account, so we leave All services, All regions, All usage types everywhere. But if the project is with tags, then you need to add the filter Tag → Project = AIMeetMate (then the budget reacts only to this project).

####  Next we need to configure Cost types, that is, what exactly we consider as expenses. To do this, we need to enable the following options in Include: Taxes, Subscriptions, Support. Then in Exclude we need to disable Credits, Refunds, so as not to “mask” real charges. And in Calculation we need to use the standard Unblended cost (by default).

All this is necessary so that if there are credits/discounts on the account, they can reduce the visible costs to zero, and we need to catch any “raw” charges.

#### After that, we only need to add two notifications:

Alert #1 — Actual

- Alert when: Actual >= 0.01 USD.

- Recipients: email (multiple addresses are possible).

- (Optional) SNS topic → useful for Slack/Teams via AWS Chatbot.

Alert #2 — Forecasted

- Alert when: Forecasted >= 0.01 USD.

- And the same recipients.

#### After creation, we need to confirm the “AWS Notification – Subscription Confirmation” email, if we added SNS/Chatbot.

#### Also, optionally, at the Alerts stage, we can add an Action: if Actual ≥ 0.01, temporarily attach a restrictive IAM-Policy (for example, blocking the creation of new EC2 instances).

#### But in the end, all we have to do is check the result via Create budget. To do this, we need to return to the list of budgets and make sure that ZeroSpend-Monthly-All is in the Active status.

### 4) Creating an IAM policy and a new user group:

#### In order to give the team ReadOnly option across the entire account + full rights only to the project's S3 artifacts, which applies to the infrastructure (via AWS managed ReadOnlyAccess) — where we will add team members to the group.
Therefore, for this we can use the following example policy that opens full access to S3 only for our project buckets (prefix aimmeetmate-), and the base s3:ListAllMyBuckets.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBuckets",
      "Effect": "Allow",
      "Action": ["s3:ListAllMyBuckets"],
      "Resource": "*"
    },
    {
      "Sid": "ProjectS3FullAccess",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": ["arn:aws:s3:::aimmeetmate-*"]
    },
    {
      "Sid": "ProjectS3ObjectsFullAccess",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject","s3:PutObject","s3:DeleteObject",
        "s3:AbortMultipartUpload","s3:ListBucketMultipartUploads",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": ["arn:aws:s3:::aimmeetmate-*/*"]
    }
  ]
}

```

#### Next, we create a developers group, for this we need to go to IAM → User groups → Create group. Then fill in the following data:

- Group name: developers.

- Attach policies: here you need to find and uncheck ReadOnlyAccess (AWS Managed), 1 find and uncheck our AIMeetMate-ProjectS3RW-PlusView (custom).

- And click - Create group.

#### After that, we need to create users, to do this, we need to go to IAM → Users → Add users, and add 4 logins:
```
Hubar_Maksym

Bilous_Maya

Slyusarchuk_Anton

Mykhalyov_Vladislav
```

After that, in Select AWS credential type, we need to check Provide user access to the AWS Management Console. Next, we need to set our Console password: Autogenerated and Require password reset. After that, in Permissions, we need to select Add user to group and check the box for developers. And at the end, all we have to do is click Create users and save the Sign-in URL (account alias) and temporary passwords.

#### After adding new users, we need to enable MFA for each user, to do this we need to go to IAM → Users → <user> → Security credentials → Assigned MFA device → Manage, and select Authenticator app (TOTP) and scan the QR in Google/Authy/1Password and enter 2 codes and click Assign (and we do this for all 4 users).

#### And in order to check access, we can log in as one of the new users, and after changing the password, check that he can see the resources (ReadOnly), but can only write/delete in the S3 buckets aimmeetmate-*.

### 5) Creation via AWS IAM Identity Center:

#### The first thing we do is create groups (developers, readonly), for this we go to IAM Identity Center → Groups → Create group, and select:

- Group name: developers → Create.

- And repeat for the second Group name: readonly → Create.

#### After that we create users. For this we need to go to People → Users → Add user (four times or Add users in batch). Next, for each user we need to specify the following settings:

- Username: without spaces.

- Email address: working (for invitation).

- First name / Last name: with spaces, like in a passport.

- Password options: Send an email to the user with password setup link or Set a one-time password (if mail does not work).

#### Next, we create an account for:
```
Hubar Maksym → hubar.maksym
Bilous Maya → bilous.maya
Slyusarchuk Anton → slyusarchuk.anton
Mykhalyov Vladislav → mykhalyov.vladyslav
```
#### Next we need to add users to the developers group. To do this we need to go to Groups → developers → Assigned users → Assign users, and check all 4 users and then click Assign.

#### After that, we create a readonly group and add one of the “developers”. To do this, we need to go to Groups → Create group → readonly. Then in Groups, go to readonly, then to Assigned users and Assign users, and select one of the four users (for example, Bilous Maya) and click Assign.

#### And then we just have to see which groups the selected user is in, to do this, we can go to People → Users → and click on Bilous Maya (bilous.maya), for example. After that, the Groups tab should open — where we will see a list of groups that this user is a member of, namely:

- developers
- readonly

### 6) Installing AWS CLI on a PC:

#### To install on Windows 10/1, we can simply use PowerShell on our behalf and run the following commands:
```
winget install --id Amazon.AWSCLI -e
# Check version:
aws --version
```

![Cloud Computing](images/Cloud_Computing7.png)

![Cloud Computing](images/Cloud_Computing8.png)

#### We can also use the official MSI installer, for this we can download AWSCLIV2.msi (Windows x86_64), and run the installer → Next → Accept → Install.

#### To install on macOS via Homebrew, we can use the following commands:

```
brew update
brew install awscli
aws --version
```

#### But we can also do it via the official .pkg installer, for this we need to download AWSCLIV2.pkg (universal or arm64/x86_64 for the desired chip), and install via the installer.

#### But to install on Linux via the official installer (v2), we can use the following commands:

```
# dependencies:
sudo apt-get update && sudo apt-get install -y unzip curl
# download and installation (x86_64):
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

#### But we can also do it via the package manager, for this we need to use the following commands:

```
sudo apt-get install -y awscli
aws --version
```
#### Next, we have the initial setup via SSO (IAM Identity Center), for which we need to use the following commands:

```
aws configure sso
aws sso login --profile sso-dev
aws sts get-caller-identity --profile sso-dev
```

![Cloud Computing](images/Cloud_Computing9.png)

#### For a minimal check of the operation, we can use the following commands:
```
aws --version
aws s3 ls
aws sts get-caller-identity
```

### 7) AWS CLI configuration with access via your Access Key ID and Secret Access Key:

The easiest way to do this is to use the following command interactively:
```
aws configure
```
Or for a named profile:
```
aws configure --profile <profile-name>
```

The CLI will then ask you to enter:

- AWS Access Key ID

- AWS Secret Access Key

- Default region name (e.g. us-east-1)

- Default output format (json/table/text)

### 8) Viewing the running virtual machines:

#### To check if we have any EC2 instances (virtual machines) running, we can use the AWS CLI, for example, using the following command at a minimum:
```
aws ec2 describe-instances \
--filters Name=instance-state-name,Values=running
```
And for a more convenient output, we can use the following command:
```
aws ec2 describe-instances \
--filters Name=instance-state-name,Values=running \
--query 'Reservations[].Instances[].{ID:InstanceId,Name:Tags[?Key==`Name`]|[0].Value,State:State.Name,Type:InstanceType,AZ:Placement.AvailabilityZone,PublicIP:PublicIpAddress}' \
--output table
```
#### And if we see an empty result, it means that there are no running instances.

### 9) Exploring the AWS CLI Help Center:

#### 1) Access to help and resources:

| What it looks for             | Command                           | Explanation                                                   |
|-------------------------------|-----------------------------------|---------------------------------------------------------------|
| General CLI Help              | `aws help`                        | Structure description, global options, examples.              |
| Service Help                  | `aws ec2 help`                    | List of service subcommands (operations).                     |
| Operation-specific Help       | `aws ec2 describe-instances help` | All parameters (required/optional), examples.                 |
| JSON Input Structure Examples | `--generate-cli-skeleton`         | Generates a JSON “skeleton” for complex parameters.           |
| Online Documentation          | AWS CLI Command Reference         | Full Description: *docs.aws.amazon.com/cli/latest/reference/* |
| View Active Configuration     | `aws configure list`              | Shows keys from which sources (env/files).                    |
| Profile List                  | `aws configure list-profiles`     | What profiles are configured in `~/.aws/*`.                   |

#### 2) Command structure in the AWS CLI:

| Element       | Example                                  | Explanation                                           |
|---------------|------------------------------------------|-------------------------------------------------------|
| Basic form    | `aws <service> <operation> [parameters]` | Service (ec2, s3, iam…), operation (describe, list…). |
| Region        | `--region us-east-1`                     | Overrides profile region.                             |
| Profile       | `--profile dev`                          | Select credentials/settings.                          |
| Output format | `--output json                           | table                                                 |
| Filtering     | `--query '<JMESPath>'`                   | Response projection/filter (JMESPath).                |
| JSON input    | `--cli-input-json file://payload.json`   | Pass complex parameters in a file.                    |
| No pager      | `AWS_PAGER=""`                           | To prevent output from opening in less/more.          |                                            

#### 3) Basic settings and profiles:

| Task                     | Command                           | Note                                                |
|--------------------------|-----------------------------------|-----------------------------------------------------|
| Initial configuration    | `aws configure`                   | Enters Access Key, Secret Key, Region, Output.      |
| Profile config           | `aws configure --profile dev`     | Writes to `~/.aws/config` and `~/.aws/credentials`. |
| Who am I? (account/role) | `aws sts get-caller-identity`     | To verify rights/profile.                           |
| Enable SSO               | `aws configure sso`               | IAM Identity Center Connection Wizard.              |
| SSO Login                | `aws sso login --profile sso-dev` | Refreshes temporary tokens.                         |

#### 4) JMESPath — useful `--query` examples:

| Task                 | Query Example                                                                            |
|----------------------|------------------------------------------------------------------------------------------|
| Names of all buckets | `Buckets[].Name` (call: `aws s3api list-buckets --query 'Buckets[].Name' --output text`) |
| IDs of running EC2s  | `Reservations[].Instances[?State.Name=='running'].InstanceId`                            |            

#### 5) Typical problems and diagnostics:

| Symptom                                 | Cause            | What to do                          |
|-----------------------------------------|------------------|-------------------------------------|
| `AccessDenied`, `UnauthorizedOperation` | No rights        | Check IAM role/policy, profile.     |
| `ExpiredToken`                          | Token expired    | `aws sso login` or update STS/keys. |
| “Nothing found”                         | Different region | Add `--region` or set in profile.   |
| `InvalidClientTokenId`                  | Invalid keys     | `aws configure list`, replace keys. |
| “Paging” in less/more                   | Pager enabled    | `export AWS_PAGER=""`.              |


#### 6) Useful files and variables:

| Element          | Where / How                                       | Why                                    |
|------------------|---------------------------------------------------|----------------------------------------|
| Config           | `~/.aws/config`                                   | Region, format, SSO, profiles.         |
| Credentials      | `~/.aws/credentials`                              | Access/Secret keys by profile.         |
| Disable pager    | `AWS_PAGER=""` or `cli_pager=` in `~/.aws/config` | Clean output to console.               |
| Default profile. | `export AWS_PROFILE=dev`                          | Convenient switching between accounts. |

---

<h1 align="center">

    Answers to the control questions:

</h1>

>Performed by Bilous Maya:

### 1) The essence of TOTP authentication:

TOTP (Time-based One-Time Password) is a multifactor authentication mechanism in which a short one-time code (typically 6–8 digits) is calculated locally on the user's device using a shared secret and the current time at a fixed interval (typically 30 seconds). The server and client share the same secret, and the client generates the code via a cryptographic function (HMAC) from a "time counter", while the server independently replicates this calculation and accepts the code if it matches within a narrow time window. The essence of TOTP is to tie the code's validity to time so that it automatically "expires", to work offline without SMS/network, to scale easily as a second factor, and at the same time to require correct clock synchronization and secure storage of the secret.

#### Usage examples:

- Secure login to AWS IAM, GCP, Azure for cloud-accessible accounts.

- GitHub/GitLab/Bitbucket, Atlassian (Jira/Confluence) — enable 2FA with TOTP.

- VPN and Zero-Trust portals (OpenVPN, Cloudflare Access) with additional code verification.

- Login to Linux/Unix via PAM modules (additional TOTP after password).

- Password managers (1Password, Bitwarden) as TOTP generators.

- Mobile generator applications (Google Authenticator, Microsoft Authenticator, Authy, FreeOTP).

### 2) JSON format and where it is used, and what are its features:

JSON (JavaScript Object Notation) is a lightweight text-based data interchange format standardized in RFC 8259 and ECMA-404. It is designed to serialize structured data as a UTF-8 string and is language-agnostic (not tied to JavaScript, although it comes from there). Basic entities: object (unordered set of key-value pairs), array (ordered list of values), string, number, boolean, null. Strings are written in double quotes with escape sequences, and in strict JSON there are no comments, no `NaN`/`Infinity`, no extra commas are allowed. Semantically, the order of the object fields is not guaranteed, so it should not be relied upon. Typical practices are to use UTF-8 encoding, MIME type `application/json`, ISO 8601 for dates/times, and validation against schemas (e.g. JSON Schema) to control structure, types, and required fields. Advantages of JSON - simplicity, readability and compatibility with almost all languages/platforms, also common options for streams - NDJSON/JSON Lines (one JSON object per line).

>Limitations: lack of comments and notations typical for config languages, strict syntax (no "trailing" commas), potential problems with numerical accuracy (money is better passed as strings/objects in minimal units), as well as the need for an explicit schema and versioning policies for contract evolution. For security reasons, JSON should be parsed by standard libraries (not executed), size/depth of nesting should be limited, key order should not be relied on, correctly escaped when embedded in HTML, and for signatures/hashing - canonicalization should be applied.

#### Where used:

JSON is used in REST/HTTP-API (requests/responses), service configurations and metadata, events and logs (especially in SIEM/ELK/OpenSearch), messages in queues/buses (Kafka, SQS), in data warehouses and data lakes as a file format, in manifests and states of infrastructure tools (OpenAPI/Swagger, Terraform state, etc.), and in CLI tools as a machine output format.

#### Examples of where JSON is used in AWS:

🟣 IAM policies and trust policies (SCP/permission policy/assume-role policy) — declarative JSON access documents.

🟣 AWS CloudFormation — infrastructure templates can be in JSON (along with YAML); SAM/CDK eventually generates CFN-JSON.

🟣 AWS Step Functions — workflow definition in Amazon States Language (JSON).

🟣 Amazon EventBridge / CloudWatch Events — events in JSON, rules will match JSON fields.

🟣 AWS CloudTrail — audit logs with API events in JSON.

🟣 Amazon CloudWatch Logs — often logs in JSON for structured parsing and metrics.

🟣 AWS CLI/SDK — output format --output json, for many commands accept JSON input (e.g. policy parameters).

🟣 Amazon API Gateway & AWS Lambda — typical request/response payloads in JSON, proxy integrations pass events as JSON.

🟣 Amazon DynamoDB / S3 / Glue / Athena — storage and processing of JSON documents, JSON schemas for ETL.

🟣 AWS AppConfig / Secrets Manager / SSM Parameter Store — configs/secrets are often stored as JSON objects.

🟣 Amazon ECS/EKS/OpenSearch/WAF — task-definition, configs/policies/queries and responses — also in JSON.

### 3) Types of Amazon APIs:

| Aspect                                    | **REST API**                                                                         | **HTTP API**                                                                                | **WebSocket API**                                                                                        |
|-------------------------------------------|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Purpose                                   | Full-featured REST services with advanced access and traffic control                 | Lightweight and cheaper REST endpoints with a minimum of features                           | Two-way real-time communication (chat, collaboration, notifications)                                     |
| Endpoint types                            | **Edge-optimized**, **Regional**, **Private**                                        | **Regional**                                                                                | **Regional**                                                                                             |
| Authentication/authorization              | IAM, **Resource policies**, Amazon Cognito, Lambda authorizer (can verify JWT)       | IAM, Amazon Cognito, **JWT/OIDC authorizer**, Lambda authorizer (without resource policies) | Authorization is performed on the **$connect** route; then the connection holds the context              |
| Perimeter Security                        | **AWS WAF** supported                                                                | **AWS WAF** not directly supported (CloudFront+WAF can be placed in front)                  | No private endpoint type; protection — at the $connect authorization and architecture level              |
| mTLS for clients                          | Yes (via custom domain)                                                              | Yes (via custom domain)                                                                     | Yes (via custom domain)                                                                                  |
| Certificates to backends (client certs)   | Supported                                                                            | No                                                                                          | N/A                                                                                                      |
| Client Management                         | **API Keys**, **Usage Plans**, **per-client rate limiting/quotas**                   | No API Keys/Usage Plans                                                                     | N/A                                                                                                      |
| Transformations                           | **Parameter mapping + VTL body mapping** (full request/response transformation)      | **parameter mapping** only (no VTL body mapping)                                            | Message routing by `routeSelectionExpression`; transformations — in the backend                          |
| Request validation                        | **Request validation** (models/schemas)                                              | No                                                                                          | N/A                                                                                                      |
| Gateway Caching                           | **Yes** (Response Caching)                                                           | No                                                                                          | N/A                                                                                                      |
| Deployment                                | Manual deployments, **canary releases**, custom gateway responses, test-invoke       | **Autodeploy** (optional), simplified model                                                 | Depends on route configuration                                                                           |
| Monitoring/tracing                        | CloudWatch metrics/logs, **Execution logs**, **AWS X-Ray**                           | CloudWatch metrics + access logs (without execution logs/X-Ray)                             | CloudWatch metrics/logs                                                                                  |
| Integrations (public)                     | Lambda, HTTP, **AWS services**, Mock                                                 | Lambda, HTTP, **AWS services**                                                              | Lambda, HTTP (via `$connect/$disconnect/$default` routes and custom)                                     |
| Private integrations (VPC Link)           | Via **NLB**                                                                          | Via **ALB, NLB**, **AWS Cloud Map**                                                         | Private endpoint type is missing, but private integration via VPC Link to resources in VPC is possible   |
| Typical latency/price                     | More features → higher latency/price                                                 | Designed as **lower latency and price** (approximately significantly cheaper than REST)     | Depends on duration and number of connections                                                            |
| When to choose                            | Need WAF, API Keys/Usage Plans, cache, validation, private APIs (Private endpoint)   | Need simple, fast, cheap REST endpoints without "heavy" features                            | Need two-way interaction and push from server to client                                                  |

### 4) How install AWS CLI on different operating systems?

| **Platform / Method**                                      | **When to Choose**                                                                       | **Commands / Steps (very detailed)**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
|------------------------------------------------------------|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| **Linux (x86_64 / ARM64) — official installer (`.zip`)**   | Prod servers and workstations; you want a predictable install path and version control   | **1)** Detect architecture: `uname -m` → expect `x86_64` or `aarch64` (ARM64).<br>**2)** Download the matching archive (example for x86_64): `curl -L "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip` *(for ARM64, replace with `...-aarch64.zip`).*<br>**3)** *(Optional)* Verify signature/hash per your org’s security policy.<br>**4)** Unzip: `unzip awscliv2.zip` → a folder `aws/` with the installer should appear.<br>**5)** Install: `sudo ./aws/install` (run from the directory holding `aws/`). The installer places files under `/usr/local/aws-cli` and creates symlinks `/usr/local/bin/aws` and `aws_completer`.<br>**6)** Ensure the path is in `PATH`: `echo $PATH   | 
| **Linux (Snap)**                                           | Developer workstations; you want auto-updates without manual downloads                   | **1)** Ensure `snapd` is installed: `snap version` (if not: Ubuntu `sudo apt install snapd`; for other distros, follow vendor docs).<br>**2)** Start the service: `sudo systemctl enable --now snapd` (on Debian, often also `sudo ln -s /var/lib/snapd/snap /snap`).<br>**3)** Install CLI: `sudo snap install aws-cli --classic` (`--classic` grants access to system paths).<br>**4)** Verify: `snap list aws-cli`; `aws --version` → shows 2.x.<br>**5)** (Optional) Configure shell completion like with the official installer.                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
| **macOS (official `.pkg`)**                                | Recommended on macOS 11+; official installer without third-party managers                | **1)** Download: `curl -L "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o AWSCLIV2.pkg`.<br>**2)** Install: `sudo installer -pkg AWSCLIV2.pkg -target /` (admin password required).<br>**3)** The installer places files in `/usr/local/aws-cli` and creates symlinks `/usr/local/bin/aws` and `aws_completer`.<br>**4)** Verify availability: `which aws` → `/usr/local/bin/aws`; `aws --version` → `aws-cli/2.x ...`.<br>**5)** (Optional) zsh completion: add `complete -C '/usr/local/bin/aws_completer' aws` to `~/.zshrc`, then `source ~/.zshrc`.                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
| **macOS (Homebrew)**                                       | You already manage software with Homebrew; want an easy install                          | **1)** Ensure brew is present: `brew --version` (Apple Silicon typically `/opt/homebrew`).<br>**2)** Install CLI: `brew install awscli`.<br>**3)** Verify: `aws --version` (if not found, add brew to `PATH`, e.g. `echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile && source ~/.zprofile`).<br>**4)** (Optional) Add shell completion as in the `.pkg` row.                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
| **Windows (MSI)**                                          | Corporate standard; works with GPO/SCCM/Intune; 64-bit Windows                           | **1)** Download (browser) or via PowerShell: `Invoke-WebRequest -Uri https://awscli.amazonaws.com/AWSCLIV2.msi -OutFile $env:TEMP\AWSCLIV2.msi`.<br>**2)** Install via GUI (double-click) **or** silently from an elevated PowerShell: `msiexec /i $env:TEMP\AWSCLIV2.msi /qn`.<br>**3)** Open a new PowerShell/CMD session (refreshes `PATH`).<br>**4)** Verify: `Get-Command aws` (PowerShell) or `where aws` (CMD) → path under `C:\Program Files\Amazon\AWSCLIV2\`; `aws --version` → 2.x.<br>**5)** If not found, check the system `PATH` variable (System → Advanced → Environment Variables).                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
| **Container (Docker / ECR Public)**                        | CI/CD and ephemeral environments; you don’t want to install tools on the host            | **1)** Ensure Docker runs: `docker version`.<br>**2)** One-off check: `docker run --rm -it amazon/aws-cli --version` (nothing is installed on the host).<br>**3)** Use your credentials by mounting the folder: `docker run --rm -it -v ~/.aws:/root/.aws -e AWS_DEFAULT_REGION=eu-central-1 amazon/aws-cli sts get-caller-identity` (container reads host `~/.aws/credentials` and `~/.aws/config`).<br>**4)** On Windows (PowerShell) mount with Windows paths: `-v "$env:UserProfile\.aws:/root/.aws"`.                                                                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
| **AWS CloudShell (in the browser)**                        | Need immediate actions without local installation; demos/admin tasks                     | **1)** Open **CloudShell** from the AWS Console (select the target region).<br>**2)** Wait for the environment to provision (~1 minute on first use).<br>**3)** Verify: `aws --version` — CLI v2 is already installed.<br>**4)** Credentials are sourced from your current IAM console session (usually no `aws configure` needed). To set a default region: `aws configure set region eu-central-1`.<br>**5)** Your home directory in CloudShell persists across sessions (backed by persistent storage).                                                                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        


### 5) Basic AWS CLI commands:

#### Start and help: 

```
# check version:
aws --version

# set keys, region and output format (json/table/text):
aws configure

# show available profiles:
aws configure list-profiles

# temporarily use the "dev" profile:
AWS_PROFILE=dev aws sts get-caller-identity 

# CLI help:
aws help 

# service-specific help:
aws ec2 help
```
Global options:

- `--region <us-east-1>` – force region

- `--profile <name>` – choose another profile

- `--output json|table|text` – output format

- `--query '<JMESPath-expression>'` – filter results


#### Commands for Identity and Security:
```
# Returns the Account, Arn, UserId of the current account/role:

aws sts get-caller-identity

aws sts assume-role \ 
--role-arn arn:aws:iam::<ACCOUNT_ID>:role/<RoleName> \ 
--role-session-name cli-demo

aws iam list-users
aws iam create-user --user-name <user>
aws iam attach-user-policy \ 
--user-name <user> \ 
--policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

aws iam list-roles
aws iam list-policies --scope AWS --only-attached
```

#### S3 — object storage:
```
# buckets:
aws s3 ls 

# objects in bucket/prefix:
aws s3 ls s3://<bucket>/prefix/ 

# create bucket:
aws s3 mb s3://<new-bucket> 
aws s3 cp ./file.txt s3://<bucket>/file.txt
aws s3 cp s3://<bucket>/file.txt ./file.txt
aws s3 sync ./dist s3://<bucket>/<prefix> --delete
aws s3 rm s3://<bucket>/<prefix> --recursive
aws s3 presign s3://<bucket>/file.txt --expires-in 3600
```

#### EC2 — virtual machines:
```
aws ec2 describe-instances \ 
--query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,AZ:Placement.AvailabilityZone,Name:Tags[?Key==`Name`]|[0].Value}' \ 
--output table

aws ec2 start-instances --instance-ids <i-0123456789abcdef0>
aws ec2 stop-instances --instance-ids <i-0123456789abcdef0>
aws ec2 terminate-instances --instance-ids <i-0123456789abcdef0>

aws ec2 create-tags \ 
--resources <i-0123456789abcdef0> \ 
--tags Key=Name,Value=web-1

# run the instance (dry-run to check permissions):

aws ec2 run-instances \ 
--image-id <ami-xxxx> --instance-type t3.micro \ 
--subnet-id <subnet-xxx> --security-group-ids <sg-xxx> \ 
--key-name <keypair> --count 1 --dry-run
```

#### VPC/network:

```
aws ec2 describe-vpcs --query 'Vpcs[].{VpcId:VpcId,Cidr:CidrBlock}' --output table
aws ec2 describe-subnets --query 'Subnets[].{SubnetId:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock}' --output table
aws ec2 describe-security-groups \
  --query 'SecurityGroups[].{SG:GroupId,Name:GroupName,Desc:Description}' --output table
```

#### CloudFormation / SAM (deploy infrastructure as code):

```
aws cloudformation deploy \
  --template-file infra.yaml \
  --stack-name my-stack \
  --capabilities CAPABILITY_NAMED_IAM

aws cloudformation describe-stacks \
  --stack-name my-stack \
  --query 'Stacks[0].StackStatus'
```

#### SSM (Parameter Store / Remote):

```
aws ssm put-parameter --name "/app/DB_PASSWORD" --value "secret" --type SecureString
aws ssm get-parameter --name "/app/DB_PASSWORD" --with-decryption

# If Session Manager is available:
aws ssm start-session --target <instance-id>
```

---

#### Conclusions: In Lab #3, we completed the full cycle of initial onboarding in AWS: registered a Free Tier account, went through basic security and billing settings, and mastered a minimum set of operations in the console and via the CLI. In particular, we enabled multi-factor authentication (TOTP) to protect management access, set up a “Zero-Spend” budget with notifications to form spending discipline from day one, and created an access structure: a developers group, individual IAM users, and policies with the principle of least privilege. Additionally, we worked on the AWS IAM Identity Center: created groups, assigned users, verified membership, and identified how SSO simplifies rights management in multi-user environments. We installed AWS CLI v2, configured the profile and region, confirmed our identity with the sts get-caller-identity command, checked for running instances via ec2 describe-instances, and also studied the reference sections on the command structure and help mechanisms. In the block of control questions, we systematized: the essence of TOTP and its applications, the JSON format and its role in AWS services, types of access interfaces (console, CLI, SDK/HTTP API), practical ways to install CLI under different OSes and basic patterns of working with it, and also separately analyzed Switching IAM Roles, Permissions Boundary, and auditing actions via CloudTrail as tools for safe operation.
