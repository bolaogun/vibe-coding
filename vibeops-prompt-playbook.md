# The VibeOps Prompt Playbook
## 50 Production-Ready Infrastructure Prompts That Actually Work

**By Bola Ogunlana**
*Companion resource to "Vibe Coding: Build Cloud Infrastructure at the Speed of Thought"*

---

## How to Use This Playbook

Each prompt pattern includes:

- **Use case** — When to use this prompt
- **Template** — Copy-paste ready with `[PLACEHOLDERS]` to customize
- **Customization tips** — How to adapt for your environment
- **Red flags to check** — What to verify in the AI output
- **Chains with** — Which patterns to use before/after this one

### The 5 Components of Every Good Infrastructure Prompt

Every prompt should include:

1. **Context** — What you're building, why, and for whom
2. **Requirements** — Functional and non-functional (scale, latency, uptime)
3. **Specifics** — Exact numbers, not approximations ("100 req/sec" not "moderate traffic")
4. **Preferences** — Technology choices, trade-off priorities, team constraints
5. **Output Format** — What you want back (code, diagrams, documentation, cost estimates)

### Security Overlay (Append to ANY Prompt)

```
SECURITY REQUIREMENTS (apply to all infrastructure):
- Encryption at rest (RDS, S3, EBS) using KMS
- Encryption in transit (TLS 1.2+)
- Least-privilege IAM policies (no wildcards)
- Private subnets for databases and backend services
- No hardcoded credentials (use Secrets Manager)
- Audit logging enabled (CloudTrail, VPC Flow Logs)
- Backup configured with tested restore procedures
- Security group restrictions (no 0.0.0.0/0 except HTTP/HTTPS)
```

---

# 🟢 STARTER TIER — First Day Prompts

*For engineers using AI for infrastructure for the first time.*

---

## Pattern 1: Architecture Design

**Use case:** Starting a new project and need to design the overall architecture.

**Template:**

```
I need to design cloud infrastructure for [PROJECT DESCRIPTION].

BUSINESS CONTEXT:
- Purpose: [What problem does this solve?]
- Users: [Who uses this? How many?]
- Scale: [Expected traffic, data volume, growth rate]
- Budget: [Monthly budget constraint]
- Timeline: [When does this need to be ready?]

TECHNICAL REQUIREMENTS:
- Functionality: [What does the system do?]
- Performance: [Latency, throughput requirements]
- Availability: [Uptime SLA]
- Data: [What data is stored? How much? How long?]
- Integration: [What systems does this connect to?]

CONSTRAINTS:
- Platform preference: [AWS/Azure/GCP/multi-cloud]
- Team expertise: [What technologies does team know?]
- Compliance: [GDPR/HIPAA/SOC2/PCI/etc.]
- Security: [Sensitivity level, special requirements]

PREFERENCES:
- Managed services vs self-managed
- Serverless vs containers vs VMs
- Cost vs performance trade-offs
- Operational complexity tolerance

Please provide:
1. High-level architecture with component diagram
2. Technology choices with rationale for each
3. Alternative approaches considered and why rejected
4. Cost estimate broken down by component
5. Risk analysis with mitigation strategies
6. Phased implementation plan
7. Operational considerations (monitoring, scaling, backups)

Ask clarifying questions if needed.
```

**Customization tips:**
- Be specific about scale — use numbers not adjectives ("10,000 req/sec" not "high traffic")
- Include real constraints (budget, compliance, team skills)
- Mention must-haves vs nice-to-haves
- Reference existing systems if applicable

**Red flags to check:**
- Single points of failure with no redundancy
- Missing cost estimate or unrealistic pricing
- Over-engineered solution for stated scale
- Missing security considerations

**Chains with:** Pattern 2 (Infrastructure Code Generation) → Pattern 3 (Security Review) → Pattern 6 (Monitoring Setup)

---

## Pattern 2: Infrastructure Code Generation

**Use case:** Converting architecture design into deployable infrastructure code.

**Template:**

```
Generate Terraform code for [ARCHITECTURE DESCRIPTION].

INFRASTRUCTURE REQUIREMENTS:
- Components: [List of resources needed]
- Networking: [VPC, subnets, connectivity requirements]
- Security: [Authentication, encryption, access control]
- Scaling: [Auto-scaling rules, capacity planning]
- Monitoring: [What to monitor, alert thresholds]

CODE REQUIREMENTS:
- Well-organized modules (separate concerns)
- Production-grade (not tutorial code)
- Parameterized (variables for different environments)
- Documented (comments explaining decisions)
- Secure by default (encryption, private subnets, least privilege)
- Cost-optimized (right-sized for [SCALE DESCRIPTION])

SPECIFIC REQUIREMENTS:
- Provider: [AWS/Azure/GCP]
- Region: [Primary region, DR region if needed]
- Environment: [dev/staging/production]
- Tagging: [Required tags for cost allocation]

SECURITY STANDARDS:
- All storage encrypted at rest (KMS)
- All data in transit uses TLS 1.2+
- No hardcoded credentials (use Secrets Manager)
- IAM policies follow least privilege
- Resources in private subnets unless public required
- Security groups restricted to necessary ports only

Please provide:
1. Complete Terraform code organized into logical modules
2. README explaining architecture and deployment
3. Variables file with examples
4. Outputs file with important values
5. Cost estimate for this configuration
6. Security review checklist
```

**Customization tips:**
- Reference specific cloud services if you know them
- Include organizational standards (naming conventions, tagging)
- Specify multi-region/multi-AZ requirements
- Mention existing infrastructure to integrate with

**Red flags to check:**
- `Resource: "*"` in IAM policies
- `publicly_accessible = true` on databases
- Missing encryption configuration
- Hardcoded values that should be variables
- Missing lifecycle/backup configuration

**Chains with:** Pattern 1 (Architecture Design) → Pattern 3 (Security Review) → Pattern 7 (Multi-Environment Setup)

---

## Pattern 3: Basic Security Review

**Use case:** Reviewing infrastructure for security vulnerabilities after initial generation.

**Template:**

```
Review my infrastructure for security issues:

[PASTE YOUR TERRAFORM CODE]

SECURITY REQUIREMENTS:
- Add URL/input validation to prevent malicious inputs
- Add rate limiting (max [N] requests per IP per hour)
- Add input validation for all functions
- Add CloudWatch alarms (errors, latency, throttling)
- Add backup configuration
- Add budget alarm ($[AMOUNT] threshold)

Check for:
- IAM policies (least privilege? wildcards?)
- Network security (public resources? security groups?)
- Encryption (at rest? in transit?)
- Secrets management (hardcoded credentials?)
- Logging and monitoring (audit trail?)
- Backup and recovery (configured? tested?)

For each issue found, provide:
- Severity (critical/high/medium/low)
- Specific vulnerability
- Remediation code
- Testing approach

Can you update the code to include these fixes?
```

**Red flags to check:**
- Wildcard IAM permissions (`s3:*`, `Resource: *`)
- Public databases (`publicly_accessible = true`)
- Hardcoded credentials or API keys
- Missing encryption on any storage
- Overly broad security groups (`0.0.0.0/0`)
- Missing rate limiting on public endpoints

**Chains with:** Pattern 2 (Code Generation) → Pattern 32 (IAM Hardening) → Pattern 34 (Secrets Management)

---

## Pattern 4: Cost Estimation

**Use case:** Getting detailed cost projections at multiple scales before deployment.

**Template:**

```
Calculate detailed monthly cost estimates at three scales:

Scale 1 - Launch ([N] customers, [X] events/second):
- All services at minimum viable capacity
- Actual usage-based costs

Scale 2 - 6 months ([N] customers, [X] events/second):
- Services scaled appropriately
- Growth in storage and data transfer

Scale 3 - 1 year ([N] customers, [X] events/second):
- Peak anticipated scale
- Include reserved instance savings opportunities

For each scale provide:
- Itemized costs by service
- Total monthly cost
- Cost per customer
- Recommendations for cost optimization

Here's my infrastructure: [PASTE TERRAFORM CODE]
```

**Customization tips:**
- Use real projected customer/traffic numbers from your business plan
- Include data transfer estimates (often the hidden cost)
- Ask about free tier eligibility if relevant
- Include storage growth projections

**Red flags to check:**
- Missing data transfer costs
- Ignoring NAT Gateway charges
- Underestimating CloudWatch/logging costs
- Not accounting for multi-AZ pricing

**Chains with:** Pattern 1 (Architecture Design) → Pattern 12 (Cost Optimization Sweep) → Pattern 23 (Monthly Cost Review)

---

## Pattern 5: Monitoring Setup

**Use case:** Adding comprehensive monitoring and alerting to infrastructure.

**Template:**

```
Add comprehensive monitoring to [INFRASTRUCTURE].

Current infrastructure: [paste Terraform]

I need:
1. CloudWatch dashboard showing:
   - Request count, error rate, latency (p50, p95, p99)
   - [Service] duration, errors, concurrent executions
   - Costs by day

2. Alarms for:
   - Error rate > [THRESHOLD]% (critical)
   - P95 latency > [THRESHOLD] seconds (warning)
   - [Service] errors > [N] per minute (critical)
   - Monthly cost > $[AMOUNT] (warning)

3. Notifications:
   - Critical: [PagerDuty/SMS/email]
   - Warning: [Slack/email]
   - Info: [Log only]

Use best practices for alarm configuration.
Include proper alarm descriptions and runbook links.
```

**Red flags to check:**
- Alarms with no notification action
- Missing composite alarms for correlated failures
- No cost alarms configured
- Dashboard missing key business metrics

**Chains with:** Pattern 2 (Code Generation) → Pattern 19 (Performance Optimization) → Pattern 16 (Incident Response)

---

## Pattern 6: Documentation Generation

**Use case:** Creating comprehensive documentation for infrastructure.

**Template:**

```
Create comprehensive documentation for my infrastructure.

Include:
- Architecture diagram (in Mermaid format)
- What each component does and why it was chosen
- How to deploy from scratch (step-by-step)
- How to make common changes (add endpoint, increase capacity, change region)
- How to troubleshoot common issues
- Estimated costs and how to optimize them
- Security considerations and compliance notes
- Disaster recovery procedures

Here's my infrastructure: [paste code]

Format as a README.md suitable for a Git repository.
```

**Red flags to check:**
- Missing deployment prerequisites
- No rollback instructions
- Incomplete troubleshooting section
- Missing contact/escalation information

**Chains with:** Any pattern → Pattern 6 (always document after building)

---

## Pattern 7: Multi-Environment Setup

**Use case:** Setting up dev/staging/production with appropriate configurations.

**Template:**

```
I need to set up [INFRASTRUCTURE] across three environments: dev, staging, production.

ENVIRONMENT-SPECIFIC CONFIGS:

Dev:
- Instance type: [TYPE]
- Min/max instances: [N]/[M]
- Budget: $[AMOUNT]/month
- Auto-shutdown at night: yes
- Relaxed security (allow team IP ranges)

Staging:
- Instance type: [TYPE]
- Min/max instances: [N]/[M]
- Budget: $[AMOUNT]/month
- Production-like security settings
- Synthetic monitoring enabled

Production:
- Instance type: [TYPE]
- Min/max instances: [N]/[M]
- Budget: $[AMOUNT]/month
- Full security hardening
- Multi-AZ deployment
- Auto-scaling enabled

Create Terraform using workspaces pattern with:
- Shared module for infrastructure
- Environment-specific variable files (dev.tfvars, staging.tfvars, prod.tfvars)
- Appropriate tagging for each environment
- Budget alerts configured per environment
- Different retention policies per environment
```

**Red flags to check:**
- Production and dev sharing the same database
- Dev environment with production-level resources (cost waste)
- Missing environment tags for cost allocation
- Same IAM permissions across all environments

**Chains with:** Pattern 2 (Code Generation) → Pattern 8 (Deployment Workflow) → Pattern 25 (Auto-Shutdown)

---

## Pattern 8: Basic Deployment Workflow

**Use case:** Establishing a safe, repeatable deployment process.

**Template:**

```
Create a deployment workflow for my Terraform infrastructure.

Requirements:
- Deploy to staging first, then production after validation
- Include manual approval gate before production
- Run terraform plan and show diff before apply
- Include automated tests after deployment
- Rollback procedure if tests fail

Workflow steps:
1. Initialize Terraform
2. Select workspace (staging/production)
3. Run terraform plan
4. Review plan output
5. Apply to staging
6. Run validation tests
7. [Manual approval for production]
8. Apply to production
9. Run production smoke tests
10. Monitor for 30 minutes

Provide:
- GitHub Actions workflow YAML
- Validation test script
- Rollback procedure
- Monitoring checklist
```

**Red flags to check:**
- No approval gate before production
- Missing rollback procedure
- No post-deployment validation
- Terraform apply without plan review

**Chains with:** Pattern 7 (Multi-Environment) → Pattern 45 (Deployment Guardian) → Pattern 5 (Monitoring)

---

# 🔵 BUILDER TIER — Production Patterns

*For engineers building real production infrastructure.*

---

## Pattern 9: Three-Phase Refactoring

**Use case:** Improving existing infrastructure code in a structured, safe way.

**Phase 1 — Understanding:**

```
I have existing Terraform that needs refactoring.

CURRENT STATE: [paste code]

CONTEXT:
- [What it does]
- [How long in production]
- [Number of environments]
- [Team size managing it]

PROBLEMS:
- [Issue 1: e.g., single 800-line main.tf]
- [Issue 2: e.g., duplicated code across environments]
- [Issue 3: e.g., hardcoded values everywhere]

Before we refactor, help me understand:
1. What are the main components and dependencies?
2. What are the biggest risks in refactoring?
3. What should we preserve vs redesign?
```

**Phase 2 — Design:**

```
Based on your analysis, here's what I'm thinking:

GOALS:
1. Separate dev/staging/prod into distinct workspaces
2. Extract common patterns into reusable modules
3. Parameterize everything environment-specific
4. Fix security issues (private databases, scoped IAM)
5. Add comprehensive tagging for cost allocation

CONSTRAINTS:
- Zero downtime required (production can't go down)
- Can't change existing resource names (other systems reference them)
- Must be backward compatible with current deployment process
- Budget for this work: [N] days

Propose:
1. Refactoring plan (what order to tackle things)
2. Module structure (how to organize the code)
3. Migration strategy (how to transition safely)
4. Testing approach (how to validate nothing breaks)
```

**Phase 3 — Implementation:**

```
Let's start with Step [N] of your plan: [SPECIFIC STEP].

Current code for this section: [paste relevant code]

Create the refactored version that:
- Takes environment-specific variables
- Outputs [IDs/ARNs] for use by other modules
- Follows current naming conventions (can't change existing names)
- Includes proper tagging

Provide:
1. Module code (modules/[name]/main.tf, variables.tf, outputs.tf)
2. How to call this module from the root
3. Terraform state migration commands
4. Testing steps to verify nothing changed
```

**Red flags to check:**
- State migration commands that could destroy resources
- Changed resource names (causes recreation)
- Missing outputs that other modules depend on
- Circular dependencies between modules

**Chains with:** Pattern 10 (Monolithic Refactoring) → Pattern 13 (Module Creation) → Pattern 6 (Documentation)

---

## Pattern 10: Monolithic Code Refactoring

**Use case:** Breaking apart large, unwieldy Terraform files.

**Template:**

```
This Terraform file has grown to [N] lines and is hard to maintain:

[paste code]

Refactor into logical modules:
- Identify cohesive groups of resources
- Extract each group into a module
- Preserve all existing resource names (can't change in production)
- Add variables for environment differences
- Document each module's purpose

Provide:
1. Proposed module structure (directory layout)
2. Module code for each module
3. Root configuration calling modules
4. terraform state mv commands to migrate without recreation
5. Testing steps to verify zero changes in terraform plan
```

**Red flags to check:**
- `terraform plan` shows any destroy/create after migration
- Module boundaries that split tightly coupled resources
- Missing `terraform state mv` commands
- Lost outputs or references between modules

**Chains with:** Pattern 9 (Three-Phase Refactoring) → Pattern 7 (Multi-Environment) → Pattern 6 (Documentation)

---

## Pattern 11: Comprehensive Security Hardening

**Use case:** Deep security review with compliance requirements.

**Template:**

```
Review this infrastructure for security vulnerabilities:

[paste Terraform code]

COMPLIANCE REQUIREMENTS: [GDPR/HIPAA/SOC2/PCI]
DATA SENSITIVITY: [Public/Internal/Confidential/Restricted]

Check for:

Network Security:
- Resources in appropriate subnets (public vs private)
- Security groups follow least privilege
- Network ACLs configured if needed
- No unintended public exposure
- VPC endpoints for AWS service access

Data Protection:
- Encryption at rest for ALL storage (RDS, S3, EBS, EFS)
- Encryption in transit (TLS/SSL)
- Secrets management (no hardcoded credentials)
- Backup encryption with separate KMS key

Access Control:
- IAM policies follow least privilege
- No overly broad wildcard permissions
- Service roles properly scoped
- MFA required where appropriate
- Cross-account access properly configured

Logging & Monitoring:
- CloudTrail enabled (all regions)
- VPC flow logs configured
- Application logs captured and retained
- Audit trail for sensitive operations
- Security event alerting

For each finding, provide:
1. Severity (critical/high/medium/low)
2. Specific resource affected
3. Security risk explanation
4. Remediation code
5. Compliance impact if applicable

Prioritize findings by severity and blast radius.
```

**Red flags to check:**
- ANY `Resource: "*"` in IAM policies
- S3 buckets without encryption or public access blocks
- RDS instances with `publicly_accessible = true`
- Security groups with `0.0.0.0/0` on non-HTTP ports
- Missing CloudTrail or VPC Flow Logs

**Chains with:** Pattern 3 (Basic Security) → Pattern 32 (IAM Hardening) → Pattern 36 (Compliance Automation)

---

## Pattern 12: Cost Optimization Sweep

**Use case:** Systematic cost reduction across infrastructure.

**Template:**

```
Review this infrastructure for cost optimization:

[paste Terraform code]

Current monthly cost: $[AMOUNT]
Target: Reduce by [N]% without impacting functionality

Look for:
- Over-provisioned resources (CPU/memory usage < 40%)
- Missing Reserved Instance / Savings Plan opportunities
- Storage that could use lifecycle policies or intelligent tiering
- Resources running 24/7 that could shutdown off-hours
- Data transfer that could be reduced (VPC endpoints, CloudFront)
- Alternative services that are cheaper for this workload
- Unattached EBS volumes, unused Elastic IPs
- Old snapshots and AMIs

For each opportunity provide:
- What to change
- Current cost → Optimized cost
- Estimated monthly savings
- Risk level (low/medium/high)
- Implementation code
- Testing approach to verify no functionality impact
```

**Red flags to check:**
- Suggestions that reduce redundancy below acceptable levels
- Spot instances for stateful workloads
- Removing monitoring to save costs
- Aggressive right-sizing without usage data

**Chains with:** Pattern 4 (Cost Estimation) → Pattern 23 (Monthly Cost Review) → Pattern 25 (Auto-Shutdown)

---

## Pattern 13: Reusable Module Creation

**Use case:** Building production-ready, shareable Terraform modules.

**Template:**

```
Create a reusable Terraform module for [INFRASTRUCTURE TYPE].

The module should deploy:
- [Component 1]
- [Component 2]
- [Component 3]

Make it:
- Highly configurable (instance type, count, scaling params)
- Secure by default (private subnets, encryption, least-privilege IAM)
- Well-documented (README with examples)
- Production-ready (error handling, validation, lifecycle rules)
- Testable (output values for verification)

Include input validation:
- Variable types and descriptions
- Validation rules (e.g., instance_type must be from approved list)
- Sensible defaults for optional variables

Provide:
1. Module code (main.tf, variables.tf, outputs.tf, versions.tf)
2. README.md with usage examples for dev and production
3. Example implementation (examples/basic, examples/production)
4. CHANGELOG.md template
```

**Red flags to check:**
- Missing variable validation rules
- No default values for optional variables
- Outputs that expose sensitive data
- Missing `versions.tf` with provider constraints

**Chains with:** Pattern 10 (Monolithic Refactoring) → Pattern 7 (Multi-Environment) → Pattern 44 (Template Library)

---

## Pattern 14: External Dependencies

**Use case:** Referencing resources managed by other teams.

**Template:**

```
My infrastructure depends on resources I don't control:

External dependencies:
- VPC and subnets (managed by Platform team)
- DNS zone (managed by Networking team)
- KMS key (managed by Security team)
- [Other resources managed by other teams]

I need to: [describe what you're building]

Create Terraform that:
1. References external resources using data sources
2. Fails gracefully with clear errors if dependencies missing
3. Documents all external dependencies
4. Outputs values downstream consumers need

Provide:
- Data source configurations for each dependency
- Error handling for missing resources
- Documentation of what's expected to exist
- Contact info placeholders for each team
```

**Chains with:** Pattern 2 (Code Generation) → Pattern 13 (Module Creation)

---

## Pattern 15: Capacity Planning

**Use case:** Planning for known traffic events (holidays, launches, sales).

**Template:**

```
I need to plan capacity for [EVENT].

CURRENT STATE:
- [Service]: [N] instances ([SPECS])
- [Database]: [SPECS, connections, storage]
- [Cache]: [SPECS, memory, connections]
- Current traffic: [N] requests/min average, [M] peak
- Current costs: $[AMOUNT]/month

HISTORICAL DATA:
- Last [EVENT]: [N]x normal traffic
- Peak lasted [N] hours
- Issues encountered: [list any problems]

REQUIREMENTS:
- Target: Handle [N] req/min sustained for [DURATION]
- Error rate < [THRESHOLD]%
- Latency < [THRESHOLD]ms at p95
- Budget increase allowed: Up to $[AMOUNT]

Help me plan:
1. What components need scaling and by how much?
2. Pre-scaling timeline (when to scale up)
3. Estimated costs for the event period
4. Monitoring thresholds to adjust during event
5. Scale-down plan (when and how to reduce)
6. Rollback plan if scaling causes issues

Provide Terraform for the scaled configuration.
```

**Red flags to check:**
- Database connection limits not scaled with compute
- Missing cache warming strategy
- No scale-down plan (cost leak)
- Ignoring dependent service limits (API Gateway, ALB)

**Chains with:** Pattern 30 (Performance Benchmarking) → Pattern 5 (Monitoring) → Pattern 28 (Right-Sizing)

---

# 🟡 OPERATOR TIER — Day-2 Operations

*For engineers running production systems.*

---

## Pattern 16: Incident Response

**Use case:** Structured investigation of production incidents.

**Template:**

```
INCIDENT CONTEXT:
- What's broken: [Specific symptoms users are experiencing]
- When it started: [Time, timezone]
- Affected systems: [Services, user count, revenue impact]
- Severity: [SEV1/SEV2/SEV3]
- Recent changes: [Deployments, config changes in last 24h]

WHAT I'VE CHECKED:
- [Investigation 1 and results]
- [Investigation 2 and results]

CURRENT METRICS:
- Error rate: [current vs normal]
- Latency: [current vs normal]
- CPU/Memory: [current vs normal]

CONSTRAINTS:
- [Time pressure: e.g., "Black Friday, losing $X/minute"]
- [Limitations: e.g., "Can't restart production DB"]

Help me:
1. Form hypotheses about root cause (ranked by likelihood)
2. Suggest specific investigation commands to run
3. Interpret results as I share them
4. Guide me to resolution step by step

Start with the most likely hypothesis. Let's work through this.
```

**Red flags to check:**
- Jumping to solutions before diagnosis
- Ignoring recent changes as potential cause
- Not checking dependent services
- Missing correlation with deployment timeline

**Chains with:** Pattern 17 (Database Issues) → Pattern 18 (Security Investigation) → Pattern 5 (Monitoring)

---

## Pattern 17: Database Connection Exhaustion

**Use case:** Diagnosing database connection and performance issues.

**Template:**

```
INCIDENT: Database connections exhausted / queries timing out

SYMPTOMS:
- Application throwing "[CONNECTION ERROR MESSAGE]"
- Started at [TIME]
- [N] active connections (max: [M])
- Query response time: [current] vs normal [baseline]

ENVIRONMENT:
- Database: [RDS PostgreSQL/MySQL/Aurora, instance type]
- Connection pooling: [PgBouncer/RDS Proxy/application-level, config]
- Application: [Language, framework, connection pool settings]

RECENT CHANGES:
- [Any deployments, schema changes, traffic changes]

Help me investigate:
1. What's consuming the connections? (queries to run)
2. Are there long-running transactions or locks?
3. Is the connection pool configured correctly?
4. Should I increase max connections or fix the leak?
5. Immediate mitigation steps
6. Long-term fix
```

**Chains with:** Pattern 16 (Incident Response) → Pattern 19 (Performance Optimization)

---

## Pattern 18: Security Investigation

**Use case:** Investigating suspicious activity or security alerts.

**Template:**

```
I received a security alert: [ALERT DETAILS]

Context:
- User/resource: [Affected entity]
- Normal behavior: [What this entity normally does]
- Suspicious activity: [What triggered the alert]
- Timeline: [When activity started]

I need to:
1. Assess if this is malicious or a false positive
2. Determine scope of access (what could have been compromised)
3. Decide on immediate actions (block? revoke? isolate?)
4. Identify what was accessed or modified
5. Prevent this in the future

Provide:
- AWS CLI commands to investigate (CloudTrail queries, etc.)
- Decision framework for containment
- Remediation steps based on findings
- Post-incident hardening recommendations
```

**Red flags to check:**
- Assuming false positive without investigation
- Not checking for lateral movement
- Forgetting to preserve forensic evidence
- Not notifying security team/management

**Chains with:** Pattern 37 (Security Monitoring) → Pattern 32 (IAM Hardening) → Pattern 40 (Audit Logging)

---

## Pattern 19: Performance Optimization

**Use case:** Investigating and resolving latency or throughput issues.

**Template:**

```
PERFORMANCE ISSUE:
- Metric: [Latency/throughput/error rate]
- Current: [Value]
- Target: [Value]
- Degradation timeline: [When it started getting worse]

INFRASTRUCTURE:
- Architecture: [Components involved in the request path]
- Current configuration: [Instance types, scaling settings]
- Database: [Type, size, query patterns]

DATA:
- Request volume: [Current traffic]
- Slowest endpoints: [List with response times]
- Database query times: [Slow queries if known]

Help me:
1. Identify the bottleneck (is it compute, database, network, or code?)
2. Propose optimizations ranked by impact vs effort
3. Provide implementation for top 3 recommendations
4. Design a load test to validate improvements
5. Set up monitoring to catch future degradation
```

**Chains with:** Pattern 16 (Incident Response) → Pattern 30 (Performance Benchmarking) → Pattern 28 (Right-Sizing)

---

## Pattern 20: Log Analysis

**Use case:** Structured log investigation and improvement.

**Template:**

```
I need to improve logging and investigate issues using logs.

CURRENT STATE:
- Log destinations: [CloudWatch/S3/ELK/Datadog]
- Log format: [Structured JSON / unstructured text]
- Retention: [Current policy]
- Known gaps: [What's NOT being logged]

INVESTIGATION NEED:
- Looking for: [Specific events, errors, patterns]
- Time range: [Start to end]
- Affected services: [List]

Provide:
1. CloudWatch Insights queries to find [ISSUE]
2. Recommendations for improving log structure
3. Log-based metric alarms I should create
4. Cost-effective retention policy
5. Log aggregation architecture if needed

Also help me add structured logging to [SERVICE]:
- Request/response logging with correlation IDs
- Error logging with stack traces and context
- Performance logging (duration, memory usage)
- Security event logging (auth failures, permission denials)
```

**Chains with:** Pattern 5 (Monitoring) → Pattern 16 (Incident Response) → Pattern 40 (Audit Logging)

---

## Pattern 21: Backup and Recovery

**Use case:** Designing and testing disaster recovery procedures.

**Template:**

```
Design backup and disaster recovery for my infrastructure.

INFRASTRUCTURE:
- Databases: [List with sizes and change rates]
- File storage: [S3 buckets, EFS volumes with sizes]
- Application state: [Where is state stored?]
- Configuration: [How is config managed?]

REQUIREMENTS:
- RPO (Recovery Point Objective): [Max acceptable data loss]
- RTO (Recovery Time Objective): [Max acceptable downtime]
- Compliance: [Any regulatory retention requirements]
- Budget for DR: $[AMOUNT]/month

Provide:
1. Backup strategy for each component
2. Retention policies (daily/weekly/monthly/yearly)
3. Cross-region replication configuration if needed
4. Terraform code for all backup resources
5. Documented restore procedures (step-by-step)
6. DR test plan (quarterly testing checklist)
7. Estimated recovery time for each scenario
```

**Chains with:** Pattern 11 (Security Hardening) → Pattern 35 (Encryption) → Pattern 6 (Documentation)

---

## Pattern 22: Migration Planning

**Use case:** Moving from legacy infrastructure to modern architecture.

**Template:**

```
Plan migration from [CURRENT STATE] to [TARGET STATE].

CURRENT INFRASTRUCTURE:
- Components: [List with versions, sizes, dependencies]
- Data: [Volume, sensitivity, compliance requirements]
- Integrations: [What connects to this system?]
- Traffic: [Current load, peak times]

TARGET STATE:
- Architecture: [Desired end state]
- Platform: [AWS/Azure/GCP]
- Timeline: [Deadline, phases allowed]

CONSTRAINTS:
- Maximum downtime: [Duration or zero-downtime required]
- Data must not be lost
- Rollback must be possible at each phase
- Budget: $[AMOUNT] for migration

Provide:
1. Migration phases (what moves when)
2. Risk assessment for each phase
3. Data migration strategy (bulk + CDC if needed)
4. Testing plan for each phase
5. Rollback procedure for each phase
6. Communication plan (stakeholders, users)
7. Terraform for target infrastructure
8. Cutover runbook
```

**Chains with:** Pattern 1 (Architecture Design) → Pattern 15 (Capacity Planning) → Pattern 8 (Deployment Workflow)

---

## Pattern 23: Monthly Cost Review

**Use case:** Systematic monthly cost analysis and optimization.

**Template:**

```
Review my AWS bill for optimization opportunities.

Current monthly cost: $[AMOUNT]

Top spending:
- [Service 1]: $[AMOUNT] ([%]%)
- [Service 2]: $[AMOUNT] ([%]%)
- [Service 3]: $[AMOUNT] ([%]%)

Details:
- [Service 1]: [Configuration: instance types, count, usage pattern]
- [Service 2]: [Configuration: storage, data transfer, requests]
- [Service 3]: [Why might this be higher than expected?]

Environment breakdown:
- Production: [Usage pattern, e.g., "24/7, 60% of spend"]
- Staging: [Usage pattern, e.g., "business hours, 25% of spend"]
- Dev: [Usage pattern, e.g., "sporadic, 15% of spend"]

Month-over-month change: [+/-$AMOUNT, +/-N%]

Help me find savings without impacting production reliability.
Prioritize by savings amount and ease of implementation.
```

**Chains with:** Pattern 12 (Cost Optimization) → Pattern 24 (Reserved Instance Analysis) → Pattern 25 (Auto-Shutdown)

---

## Pattern 24: Reserved Instance Analysis

**Use case:** Identifying workloads suitable for committed pricing.

**Template:**

```
Analyze my infrastructure for Reserved Instance / Savings Plan opportunities.

STABLE WORKLOADS (running 24/7 for 6+ months):
- [Service 1]: [Instance type, count, region]
- [Service 2]: [Instance type, count, region]
- [Database]: [Instance class, multi-AZ, region]

CURRENT PRICING:
- All on-demand currently
- Monthly cost for stable workloads: $[AMOUNT]

CONSTRAINTS:
- Commitment comfort: [1 year / 3 year]
- Payment preference: [All upfront / Partial / No upfront]
- Flexibility needs: [Can we change instance families?]

Provide:
1. Which workloads are good RI/SP candidates
2. Recommended commitment type for each
3. Monthly savings calculation
4. Break-even analysis
5. Risk assessment (what if we need to change?)
6. Implementation timeline
```

**Chains with:** Pattern 23 (Monthly Cost Review) → Pattern 28 (Right-Sizing) → Pattern 29 (Predictive Capacity)

---

# 🟠 OPTIMIZER TIER — Cost & Performance

*For engineers focused on efficiency and optimization.*

---

## Pattern 25: Auto-Shutdown Configuration

**Use case:** Reducing costs by stopping non-production resources off-hours.

**Template:**

```
Set up auto-shutdown for non-production environments.

Dev environment:
- Resources to manage: [EC2 instances, RDS, ECS services]
- Auto-stop at [TIME] [TIMEZONE] on weekdays
- Auto-start at [TIME] [TIMEZONE] on weekdays
- Fully stopped on weekends
- Override tag: "KeepRunning=true" to exclude specific resources

Staging environment:
- Resources to manage: [EC2 instances, RDS, ECS services]
- Auto-stop at [TIME] [TIMEZONE] daily
- Auto-start at [TIME] [TIMEZONE] daily
- Running on weekends only during release cycles

Provide:
1. Lambda function for start/stop with tag-based filtering
2. EventBridge schedules for each environment
3. IAM role with minimum required permissions
4. SNS notifications when resources are stopped/started
5. CloudWatch dashboard showing cost savings
6. Override mechanism for on-call or late-night work
```

**Red flags to check:**
- Stopping databases without connection draining
- Missing override mechanism for emergencies
- Not accounting for timezone/DST changes
- Forgetting to stop associated resources (NAT Gateways, endpoints)

**Chains with:** Pattern 12 (Cost Optimization) → Pattern 43 (Lifecycle Management) → Pattern 42 (Budget Enforcement)

---

## Pattern 26: Data Transfer Optimization

**Use case:** Reducing cross-region, cross-AZ, and internet transfer costs.

**Template:**

```
Analyze and reduce data transfer costs in my infrastructure.

Current data transfer costs: $[AMOUNT]/month

Architecture: [Describe components and their communication patterns]

Investigate:
1. Cross-region transfers: What's being replicated and is it necessary?
2. Cross-AZ transfers: Can services be co-located?
3. Internet egress: Are there caching opportunities (CloudFront)?
4. VPC endpoints: Would they reduce NAT Gateway transfer costs?
5. Log duplication: Are logs being shipped to multiple destinations?
6. Backup transfers: Can backups stay in the same region?

For each finding, provide:
- Current monthly cost for this transfer
- Optimized cost after change
- Architecture change required
- Terraform implementation
- Risk assessment
```

**Chains with:** Pattern 23 (Monthly Cost Review) → Pattern 12 (Cost Optimization)

---

## Pattern 27: Storage Lifecycle Policies

**Use case:** Optimizing storage costs with intelligent tiering and cleanup.

**Template:**

```
Optimize storage costs across my infrastructure.

Current storage:
- S3: [N] buckets, [SIZE] total, $[COST]/month
- EBS: [N] volumes, [SIZE] total, $[COST]/month
- RDS: [N] instances, [SIZE] storage, $[COST]/month
- Snapshots: [N] snapshots, [SIZE] total, $[COST]/month

Implement:
1. S3 lifecycle policies:
   - Move to Infrequent Access after [N] days
   - Move to Glacier after [N] days
   - Delete after [N] days (for non-critical data)
   - Intelligent tiering for unpredictable access patterns

2. EBS optimization:
   - Delete unattached volumes
   - Convert gp2 to gp3 (better price/performance)
   - Right-size based on actual IOPS/throughput usage

3. Snapshot management:
   - Delete snapshots older than [N] days
   - Keep [N] monthly snapshots for compliance
   - Automated cleanup Lambda

4. RDS optimization:
   - Adjust storage type based on IOPS needs
   - Enable storage autoscaling with limits
   - Optimize backup retention

Provide Terraform for all changes with cost savings estimates.
```

**Chains with:** Pattern 12 (Cost Optimization) → Pattern 43 (Lifecycle Management)

---

## Pattern 28: Right-Sizing Analysis

**Use case:** Matching resource allocation to actual usage.

**Template:**

```
Right-size my infrastructure based on actual usage.

RESOURCES TO ANALYZE:
- [Resource 1]: [Current type/size] — Usage: [CPU/Memory/IOPS metrics]
- [Resource 2]: [Current type/size] — Usage: [CPU/Memory/IOPS metrics]
- [Resource 3]: [Current type/size] — Usage: [CPU/Memory/IOPS metrics]

USAGE DATA (last 30 days):
- Average CPU: [N]% (peak: [M]%)
- Average Memory: [N]% (peak: [M]%)
- Network: [Throughput]
- Disk IOPS: [Average] (peak: [Max])

CONSTRAINTS:
- Must handle peak traffic without degradation
- Keep [N]% headroom for unexpected spikes
- Can't downsize during business hours
- Downtime window: [TIME] to [TIME]

Provide:
1. Recommended instance types with justification
2. Current vs recommended cost comparison
3. Migration plan (how to resize safely)
4. Monitoring to validate after resize
5. Rollback plan if performance degrades
```

**Chains with:** Pattern 24 (Reserved Instance) → Pattern 15 (Capacity Planning) → Pattern 30 (Benchmarking)

---

## Pattern 29: Predictive Capacity Planning

**Use case:** Forecasting resource needs before they become problems.

**Template:**

```
Set up predictive capacity monitoring for my infrastructure.

RESOURCES TO MONITOR:
- Database storage: [Current usage, growth rate]
- API traffic: [Current volume, trend]
- Cache memory: [Current usage, hit rate trends]
- Compute capacity: [Current scaling, utilization trends]

THRESHOLDS:
- Alert when projected to hit capacity in < [N] days
- Recommend action when projected to hit in < [N] days
- Auto-scale when projected to hit in < [N] hours

Provide:
1. CloudWatch metrics and math expressions for projections
2. Lambda function for weekly capacity forecasting
3. SNS notifications with actionable recommendations
4. Dashboard showing current usage + 90-day projection
5. Automated remediation for predictable growth patterns
```

**Chains with:** Pattern 15 (Capacity Planning) → Pattern 5 (Monitoring) → Pattern 28 (Right-Sizing)

---

## Pattern 30: Performance Benchmarking

**Use case:** Load testing and baseline establishment.

**Template:**

```
Design and execute a performance benchmark for [SYSTEM].

SYSTEM UNDER TEST:
- Architecture: [Components in the request path]
- Current baseline: [Known performance numbers]
- SLA requirements: [Latency, throughput, error rate targets]

TEST SCENARIOS:
1. Steady state: [N] req/min for [DURATION]
2. Ramp up: 0 to [N] req/min over [DURATION]
3. Spike: [N]x normal traffic for [DURATION]
4. Soak: [N] req/min for [LONG DURATION]

VERIFY:
- Error rate < [THRESHOLD]% at each scenario
- P95 latency < [N]ms
- No resource exhaustion (connections, memory, CPU)
- Auto-scaling triggers correctly
- Costs at peak load

Provide:
1. Load test script (k6/Locust/Artillery)
2. Monitoring dashboard for the test
3. Success/failure criteria
4. Results analysis template
5. Recommendations based on findings
```

**Chains with:** Pattern 15 (Capacity Planning) → Pattern 19 (Performance Optimization) → Pattern 8 (Deployment Workflow)

---

# 🔴 GUARDIAN TIER — Security & Compliance

*For engineers hardening infrastructure and preparing for audits.*

---

## Pattern 31: Infrastructure Security Checklist

**Use case:** Comprehensive security audit of all infrastructure.

**Template:**

```
Perform a complete security audit of this infrastructure.

[PASTE ALL TERRAFORM CODE]

AUDIT AGAINST:

Network Security:
□ All databases in private subnets
□ Security groups follow least privilege
□ No unnecessary public endpoints
□ VPC Flow Logs enabled
□ Network ACLs as defense in depth

Encryption:
□ All storage encrypted at rest (S3, EBS, RDS, EFS)
□ All data in transit uses TLS 1.2+
□ KMS keys with rotation enabled
□ Certificate management automated

Access Control:
□ IAM policies follow least privilege
□ No wildcard permissions
□ Service accounts use roles, not keys
□ MFA enforced for human access
□ Cross-account access properly configured

Logging & Monitoring:
□ CloudTrail enabled (all regions, all events)
□ VPC Flow Logs retained for [N] days
□ Application logs centralized
□ Security event alerts configured
□ Log integrity validation enabled

Backup & Recovery:
□ Automated backups for all data stores
□ Cross-region backup replication
□ Backup encryption enabled
□ Restore procedures documented and tested
□ RPO/RTO requirements met

Data Protection:
□ PII identified and classified
□ Data retention policies enforced
□ Data deletion procedures documented
□ GDPR/HIPAA/SOC2 requirements met

Generate a compliance report with pass/fail for each item
and remediation code for failures.
```

**Chains with:** Pattern 11 (Security Hardening) → Pattern 36 (Compliance Automation) → Pattern 40 (Audit Logging)

---

## Pattern 32: IAM Policy Hardening

**Use case:** Eliminating overly broad permissions.

**Template:**

```
Review and harden IAM policies for least privilege.

Current policy: [paste policy JSON]

This [Lambda/ECS task/EC2 instance] needs to:
- [Specific action 1] on [Specific resource ARN]
- [Specific action 2] on [Specific resource ARN]
- [Specific action 3] on [Specific resource ARN]

Requirements:
- Scope ALL actions to specific resource ARNs (no wildcards)
- Add conditions where appropriate (source VPC, source IP, time-based)
- Separate read-only from write permissions
- Use IAM policy variables for dynamic resource references
- Add policy descriptions explaining why each permission exists

Provide:
1. Hardened policy JSON
2. Explanation of each permission and why it's needed
3. Policy size check (under 6,144 character limit)
4. Test commands to verify permissions work correctly
5. Deny policy for guardrails (what should NEVER be allowed)
```

**Red flags to check:**
- `"Action": "*"` or `"Resource": "*"`
- `"Effect": "Allow"` without conditions
- Policies granting `iam:*` or `sts:AssumeRole` broadly
- Missing deny statements for dangerous actions

**Chains with:** Pattern 11 (Security Hardening) → Pattern 33 (Input Validation) → Pattern 34 (Secrets Management)

---

## Pattern 33: Input Validation

**Use case:** Preventing injection attacks and abuse.

**Template:**

```
Add comprehensive input validation to [SERVICE].

ENDPOINTS TO PROTECT:
- [Endpoint 1]: Accepts [data types and fields]
- [Endpoint 2]: Accepts [data types and fields]

VALIDATION REQUIREMENTS:
- Type checking (string, number, boolean, email, URL)
- Length limits (min/max for all string fields)
- Range limits (min/max for all numeric fields)
- Character sanitization (prevent XSS, SQL injection)
- Format validation (email, URL, phone, date patterns)
- Rate limiting ([N] requests per [PERIOD] per [IP/user])
- Request size limits ([N] KB max payload)

Provide:
1. Validation middleware/layer code
2. Error response format (consistent, informative but not leaky)
3. Logging for validation failures (for security monitoring)
4. Rate limiting implementation (API Gateway + DynamoDB)
5. WAF rules for common attack patterns
6. Test cases for each validation rule
```

**Chains with:** Pattern 3 (Security Review) → Pattern 37 (Security Monitoring) → Pattern 39 (Authorization)

---

## Pattern 34: Secrets Management

**Use case:** Eliminating hardcoded credentials and implementing rotation.

**Template:**

```
Implement proper secrets management for my infrastructure.

CURRENT SECRETS:
- Database password: [Currently hardcoded in Terraform / environment variable]
- API keys: [Where they're stored now]
- TLS certificates: [Current management approach]
- Service account credentials: [Current approach]

REQUIREMENTS:
- Store all secrets in AWS Secrets Manager (or Parameter Store)
- Implement automatic rotation where possible
- Reference secrets in Terraform without exposing values
- Application code retrieves secrets at runtime (not baked into images)
- Audit trail for all secret access

Provide:
1. Terraform for Secrets Manager resources with rotation
2. Random password generation (not human-chosen)
3. IAM policies for secret access (least privilege per service)
4. Application code pattern for retrieving secrets
5. Rotation Lambda functions where applicable
6. Migration plan from current approach
7. Secret access audit logging
```

**Red flags to check:**
- Secrets in Terraform state file (use `sensitive = true`)
- Secrets in environment variables visible in console
- Missing rotation for database passwords
- Same secret shared across environments

**Chains with:** Pattern 32 (IAM Hardening) → Pattern 35 (Encryption) → Pattern 40 (Audit Logging)

---

## Pattern 35: Encryption Configuration

**Use case:** Ensuring all data is encrypted at rest and in transit.

**Template:**

```
Implement comprehensive encryption for my infrastructure.

RESOURCES TO ENCRYPT:

At Rest:
- RDS instances: [List]
- S3 buckets: [List]
- EBS volumes: [List]
- EFS file systems: [List]
- DynamoDB tables: [List]
- SQS queues: [List]
- SNS topics: [List]

In Transit:
- ALB/API Gateway → Backend: [Current TLS config]
- Service-to-service: [Current encryption]
- Client → Load balancer: [Current TLS config]

Provide:
1. KMS key configuration (with key rotation)
2. Separate keys for different data classifications
3. Key policies (who can use, who can manage)
4. Terraform for encrypting each resource
5. TLS certificate management (ACM)
6. Security group rules enforcing encrypted connections
7. Compliance mapping (which requirement each addresses)
```

**Chains with:** Pattern 34 (Secrets Management) → Pattern 31 (Security Checklist) → Pattern 36 (Compliance)

---

## Pattern 36: Compliance Automation

**Use case:** Policy-as-code enforcement for organizational standards.

**Template:**

```
Implement automated compliance checks for my infrastructure.

COMPLIANCE REQUIREMENTS:
- [Framework: GDPR/HIPAA/SOC2/PCI-DSS]
- Encryption at rest: Required for all storage
- Public databases: Prohibited
- Proper tagging: Required on all resources
- Backup configuration: Required for all data stores
- Logging: Required for all services

Create policy-as-code that:
1. Runs in CI/CD pipeline before terraform apply
2. Blocks non-compliant infrastructure from deploying
3. Generates compliance reports
4. Alerts on policy violations
5. Provides remediation guidance for failures

Implement as:
- Python compliance checker classes (one per policy)
- Integration with GitHub Actions / GitLab CI
- Compliance dashboard (CloudWatch or custom)
- Weekly compliance summary report

Policies to implement:
- EncryptionAtRest: All storage resources must have encryption enabled
- NoPublicDatabases: No RDS/DynamoDB with public access
- ProperTagging: All resources must have Environment, Owner, CostCenter tags
- BackupConfigured: All data stores must have backup enabled
- LoggingEnabled: CloudTrail, VPC Flow Logs, and access logging enabled
```

**Chains with:** Pattern 31 (Security Checklist) → Pattern 44 (Template Library) → Pattern 42 (Budget Enforcement)

---

## Pattern 37: Security Monitoring

**Use case:** Detecting suspicious activity and anomalies.

**Template:**

```
Set up security monitoring and anomaly detection.

DETECTION SCENARIOS:
1. Sequential ID enumeration (someone probing for data)
2. Failed authentication attempts (brute force)
3. Unusual data access patterns (data exfiltration)
4. Privilege escalation attempts
5. API calls from unexpected regions/IPs
6. Resource creation outside approved regions
7. IAM policy changes

For each scenario, provide:
- CloudWatch Logs filter pattern
- Metric alarm configuration
- SNS notification with actionable context
- Automated response (if safe to automate)
- Investigation runbook

Also set up:
- GuardDuty integration
- Security Hub findings aggregation
- Weekly security summary report
- Escalation matrix (who gets notified for what)
```

**Chains with:** Pattern 18 (Security Investigation) → Pattern 40 (Audit Logging) → Pattern 38 (Vulnerability Scanning)

---

## Pattern 38: Vulnerability Scanning

**Use case:** Automated security hardening with severity-based response.

**Template:**

```
Set up automated vulnerability scanning and remediation.

SCAN TARGETS:
- Infrastructure code: [Terraform files]
- Container images: [ECR repositories]
- Dependencies: [Application dependencies]
- Running infrastructure: [AWS account resources]

TOOLS TO INTEGRATE:
- tfsec for Terraform scanning
- Trivy for container image scanning
- Semgrep for code security
- AWS Inspector for runtime scanning
- TruffleHog for secrets in code

RESPONSE POLICY:
- Critical: Auto-remediate if safe, escalate immediately if not
- High: Auto-remediate with testing, notify security team
- Medium: Queue for weekly security review
- Low: Queue for monthly review

Provide:
1. CI/CD integration for pre-deployment scanning
2. Lambda-based scheduled scanning for runtime
3. Auto-remediation functions for common findings
4. Security findings dashboard
5. Escalation workflow with Slack/PagerDuty integration
```

**Chains with:** Pattern 37 (Security Monitoring) → Pattern 36 (Compliance) → Pattern 31 (Security Checklist)

---

## Pattern 39: Authorization Checks

**Use case:** Preventing horizontal privilege escalation (users accessing other users' data).

**Template:**

```
Ensure users can ONLY access their own data, not other users' data.

APPLICATION ENDPOINTS:
- [Endpoint 1]: Returns [data type] for authenticated user
- [Endpoint 2]: Modifies [data type] for authenticated user
- [Endpoint 3]: Deletes [data type] for authenticated user

REQUIREMENTS:
- Extract user ID from JWT/session token
- Verify current user ID matches resource owner BEFORE any data access
- Return 403 Forbidden for unauthorized access
- Log all authorization failures (for security monitoring)
- Admin users can access cross-user data (with audit logging)
- No user enumeration (don't reveal if a resource exists for another user)

Provide:
1. Authorization middleware code
2. Database query patterns that enforce ownership
3. API Gateway authorizer configuration
4. Test cases for authorization bypass attempts
5. Audit logging for access attempts
```

**Chains with:** Pattern 33 (Input Validation) → Pattern 32 (IAM Hardening) → Pattern 37 (Security Monitoring)

---

## Pattern 40: Audit Logging

**Use case:** Implementing complete audit trail for compliance.

**Template:**

```
Implement comprehensive audit logging for compliance.

REQUIREMENTS:
- Log ALL infrastructure changes (CloudTrail)
- Log ALL network traffic (VPC Flow Logs)
- Log ALL data access (application-level)
- Log ALL authentication events
- Log ALL administrative actions

RETENTION:
- Hot storage (searchable): [N] days
- Warm storage (queryable): [N] months
- Cold storage (archival): [N] years

INTEGRITY:
- Log files must be tamper-evident
- CloudTrail log file validation enabled
- Separate log account (cross-account logging)

Provide:
1. CloudTrail configuration (all regions, all events)
2. VPC Flow Logs with retention policies
3. Application audit logging middleware
4. S3 lifecycle policies for log archival
5. Log integrity validation checks
6. Compliance report generator (who accessed what, when)
7. Cost estimate for logging infrastructure
```

**Chains with:** Pattern 37 (Security Monitoring) → Pattern 31 (Security Checklist) → Pattern 36 (Compliance)

---

# ⚡ CROSS-CUTTING PATTERNS — Governance & Automation

*Patterns that span multiple tiers and enable organizational scale.*

---

## Pattern 41: Governance Request Template

**Use case:** Standardizing infrastructure approval workflows.

**Template:**

```
Create a governance request template for infrastructure changes.

TEMPLATE SECTIONS:

1. Business Justification:
   - What business problem does this solve?
   - Expected ROI or cost avoidance
   - Requester and sponsoring team

2. Technical Requirements:
   - Architecture overview
   - Components and services needed
   - Integration points
   - Scale requirements

3. Cost Estimate:
   - Monthly running cost
   - One-time setup cost
   - Cost comparison with alternatives

4. Timeline:
   - Requested completion date
   - Phased delivery plan

5. Security & Compliance:
   - Data classification
   - Compliance requirements met
   - Security review status

6. Approval Chain:
   - Technical lead approval
   - Security team approval
   - Cost center owner approval
   - Architecture board (if > $[THRESHOLD])

Provide:
1. Notion/Confluence template
2. Automated approval workflow (Slack/Teams integration)
3. Cost estimation integration (Infracost)
4. Security scan integration (automated pre-check)
```

**Chains with:** Pattern 42 (Budget Enforcement) → Pattern 44 (Template Library) → Pattern 36 (Compliance)

---

## Pattern 42: Budget Enforcement

**Use case:** Automated cost controls to prevent bill shock.

**Template:**

```
Implement automated budget enforcement for my AWS accounts.

BUDGET TIERS:
- 50% of budget: Notify team lead via email
- 75% of budget: Warn manager via Slack, restrict new large resources
- 90% of budget: Require VP approval for any new resources
- 100% of budget: Block all resource creation (except from approved list)

PER-TEAM BUDGETS:
- Team A: $[AMOUNT]/month
- Team B: $[AMOUNT]/month
- Shared services: $[AMOUNT]/month

ENFORCEMENT MECHANISMS:
1. AWS Budgets with SNS notifications
2. Service Control Policies for hard blocks
3. Lambda-based approval workflow for exceptions
4. Daily cost anomaly detection
5. Weekly cost allocation report by team

Provide:
1. AWS Budgets Terraform configuration
2. SCP policies for resource restrictions
3. Lambda approval workflow
4. Cost anomaly detection Lambda
5. Slack integration for notifications
6. Dashboard showing budget vs actual by team
```

**Chains with:** Pattern 23 (Monthly Cost Review) → Pattern 41 (Governance) → Pattern 43 (Lifecycle Management)

---

## Pattern 43: Lifecycle Management

**Use case:** Automated cleanup of temporary and expired resources.

**Template:**

```
Implement automated resource lifecycle management.

LIFECYCLE POLICIES:

Dev resources:
- Maximum lifetime: 7 days
- Warning at: 5 days
- Auto-terminate at: 7 days
- Tag required: "Expiry" with date

Staging resources:
- Maximum lifetime: 30 days
- Warning at: 25 days
- Auto-terminate at: 30 days
- Exception: resources tagged "PermanentStaging=true"

Temporary/experiment resources:
- Maximum lifetime: 3 days
- Warning at: 2 days
- Auto-terminate at: 3 days
- No exceptions

Production resources:
- Permanent (no auto-termination)
- Must have "Owner" and "CostCenter" tags
- Orphan detection: alert if owner leaves organization

Provide:
1. Lambda function for lifecycle enforcement
2. EventBridge schedules for daily checks
3. SNS notifications before termination
4. Tag-based exception handling
5. Audit log of all terminated resources
6. Dashboard showing resource age distribution
```

**Chains with:** Pattern 25 (Auto-Shutdown) → Pattern 42 (Budget Enforcement) → Pattern 27 (Storage Lifecycle)

---

## Pattern 44: Template Library Structure

**Use case:** Building organizational infrastructure templates.

**Template:**

```
Create an infrastructure template library for my organization.

TEMPLATE CATEGORIES:

1. Web Applications:
   - Static site (S3 + CloudFront)
   - Single-page app with API
   - Full-stack web application

2. Data Processing:
   - Batch processing pipeline
   - Stream processing (Kinesis/SQS)
   - ETL workflow (Step Functions + Glue)

3. Machine Learning:
   - Training environment (SageMaker)
   - Inference endpoint
   - Data labeling pipeline

4. Storage & Database:
   - Relational database (RDS)
   - NoSQL database (DynamoDB)
   - Data lake (S3 + Athena + Glue)

EACH TEMPLATE INCLUDES:
- Terraform module code
- Security controls (pre-hardened)
- Cost estimate at 3 scales
- Monitoring and alerting
- Documentation and runbooks
- Compliance notes (which standards it meets)
- Deployment pipeline (CI/CD config)

Provide:
1. Directory structure for the template library
2. Template for templates (meta-template)
3. Contribution guidelines
4. Versioning strategy
5. Discovery mechanism (how teams find templates)
```

**Chains with:** Pattern 13 (Module Creation) → Pattern 36 (Compliance) → Pattern 41 (Governance)

---

## Pattern 45: Autonomous Agent — Self-Healing Infrastructure

**Use case:** Building agents that detect and fix common issues automatically.

**Template:**

```
Build an autonomous infrastructure agent for [USE CASE].

CAPABILITIES:
- Monitor: [What metrics/events to watch]
- Detect: [What conditions indicate a problem]
- Diagnose: [How to determine root cause]
- Remediate: [What actions to take automatically]
- Escalate: [When to involve humans]

AUTONOMOUS AUTHORITY:
- CAN do without approval: [List safe automatic actions]
  Example: Restart service, scale up temporarily, clear cache
- MUST get approval for: [List actions requiring human review]
  Example: Database changes, security policy changes, costs > $X
- NEVER do: [Forbidden actions]
  Example: Delete data, modify production IAM, disable monitoring

SAFETY CONSTRAINTS:
- Cooldown: [N] minutes between remediation attempts
- Max retries: [N] before escalating
- Blast radius limit: Only affect [scope] at a time
- Audit trail: Log every action with reasoning

Provide:
1. Python agent class with monitoring loop
2. Remediation functions for each scenario
3. Escalation integration (Slack/PagerDuty)
4. Audit logging for all actions
5. Kill switch mechanism
6. Testing framework for agent behavior
```

**Chains with:** Pattern 5 (Monitoring) → Pattern 16 (Incident Response) → Pattern 46 (Multi-Agent)

---

## Pattern 46: Multi-Agent Collaboration

**Use case:** Coordinating multiple AI agents for complex tasks.

**Template:**

```
Design a multi-agent system for [COMPLEX TASK].

AGENTS:

ArchitectAgent:
- Analyzes system boundaries and dependencies
- Proposes architecture changes
- Evaluates trade-offs

SecurityAgent:
- Reviews all changes for security implications
- Enforces compliance policies
- Recommends hardening measures

CostAgent:
- Estimates cost impact of changes
- Identifies optimization opportunities
- Enforces budget constraints

TestingAgent:
- Generates test plans
- Validates changes don't break functionality
- Runs integration tests

COORDINATION:
- Agents work in parallel where possible
- SecurityAgent has veto power on deployments
- CostAgent must approve changes exceeding $[THRESHOLD]
- All agents must agree before production deployment

Provide:
1. Agent class definitions with interfaces
2. Coordination protocol (how agents communicate)
3. Conflict resolution logic
4. Audit trail for multi-agent decisions
5. Human override mechanism
```

**Chains with:** Pattern 45 (Self-Healing) → Pattern 22 (Migration Planning) → Pattern 8 (Deployment Workflow)

---

## Pattern 47: Contextual Memory

**Use case:** Building AI interactions that remember organizational context.

**Template:**

```
Help me build an organizational context document for AI-assisted infrastructure.

This document should capture:

1. Architecture Decisions:
   - Why we chose [service] over alternatives
   - Standard patterns for [common use cases]
   - Approved technology stack

2. Team Preferences:
   - Naming conventions: [patterns]
   - Tagging standards: [required tags]
   - Module structure preferences
   - Code style guidelines

3. Organizational Policies:
   - Budget approval thresholds
   - Security requirements by data classification
   - Compliance requirements by service type
   - Change management procedures

4. Historical Context:
   - Past incidents and lessons learned
   - Failed approaches to avoid
   - Successful patterns to replicate

Format this as a structured document I can include in AI prompts
to get organization-aware responses from day one.
```

**Chains with:** Pattern 41 (Governance) → Pattern 44 (Template Library) → Pattern 36 (Compliance)

---

## Pattern 48: Iterative Refinement

**Use case:** Systematically improving AI output through multiple rounds.

**Template:**

```
[ROUND 1 - INITIAL GENERATION]
Generate [INFRASTRUCTURE] with these requirements: [REQUIREMENTS]

[ROUND 2 - SECURITY REVIEW]
Review the generated code for security issues. Fix anything you find.
Check specifically for: [SECURITY CHECKLIST]

[ROUND 3 - COST OPTIMIZATION]
Now optimize the secured version for cost.
Target: $[AMOUNT]/month without reducing security posture.

[ROUND 4 - TESTING]
Generate test cases that verify:
- All functionality works as specified
- Security controls are effective
- Performance meets requirements

[ROUND 5 - EDGE CASES]
What edge cases might I be missing?
Consider: high traffic, failure scenarios, malicious input,
data corruption, network partitions, clock skew.

[ROUND 6 - DOCUMENTATION]
Document the final version with architecture diagrams,
deployment instructions, and operational runbooks.
```

**Chains with:** Every pattern benefits from iterative refinement.

---

## Pattern 49: Cloud Provider Variants

**Use case:** Adapting patterns for different cloud providers.

**Template:**

```
I have this infrastructure pattern working on [SOURCE CLOUD]:

[PASTE TERRAFORM/CODE]

Create equivalent infrastructure for [TARGET CLOUD].

MAPPING REQUIREMENTS:
- Maintain same functionality and security posture
- Use idiomatic [TARGET CLOUD] services (not just VM equivalents)
- Match or improve cost profile
- Maintain same monitoring and alerting capabilities

Provide:
1. Service mapping table (source → target)
2. Terraform code for [TARGET CLOUD]
3. Key differences and gotchas
4. Cost comparison
5. Feature gaps (what's different or missing)
6. Migration path if moving from [SOURCE] to [TARGET]

COMMON MAPPINGS TO VERIFY:
AWS → Azure: Lambda→Functions, RDS→Azure SQL, S3→Blob Storage
AWS → GCP: Lambda→Cloud Functions, RDS→Cloud SQL, S3→Cloud Storage
Azure → AWS: Functions→Lambda, Azure SQL→RDS, Blob→S3
```

**Chains with:** Pattern 1 (Architecture Design) → Pattern 22 (Migration Planning)

---

## Pattern 50: Compliance Overlays

**Use case:** Adding regulatory requirements to any infrastructure pattern.

**Template:**

```
Apply [COMPLIANCE FRAMEWORK] requirements to this infrastructure:

[PASTE TERRAFORM CODE]

FRAMEWORK: [GDPR / HIPAA / SOC2 / PCI-DSS]

For [FRAMEWORK], ensure:

GDPR:
- Data residency (EU-only regions)
- Right to erasure (deletion procedures)
- Data processing records
- Breach notification procedures
- Privacy impact assessment

HIPAA:
- PHI encryption at rest and in transit
- Access audit logging
- BAA-eligible services only
- Minimum necessary access
- Backup and disaster recovery

SOC2:
- Access controls and authentication
- Change management procedures
- Monitoring and alerting
- Incident response procedures
- Vendor management

PCI-DSS:
- Network segmentation
- Encryption of cardholder data
- Access control and authentication
- Regular security testing
- Log monitoring and retention

Provide:
1. Gap analysis (what's missing for compliance)
2. Remediation code for each gap
3. Compliance evidence documentation
4. Audit preparation checklist
5. Ongoing compliance monitoring
```

**Chains with:** Pattern 36 (Compliance Automation) → Pattern 31 (Security Checklist) → Pattern 40 (Audit Logging)

---

# Common Pattern Chains

## New Project Kickoff
Pattern 1 (Architecture) → Pattern 2 (Code Generation) → Pattern 3 (Security Review) → Pattern 5 (Monitoring) → Pattern 6 (Documentation)

## Security Audit
Pattern 31 (Security Checklist) → Pattern 32 (IAM Hardening) → Pattern 34 (Secrets Management) → Pattern 38 (Vulnerability Scanning) → Pattern 40 (Audit Logging)

## Cost Optimization Sprint
Pattern 23 (Monthly Cost Review) → Pattern 12 (Cost Optimization) → Pattern 28 (Right-Sizing) → Pattern 24 (Reserved Instances) → Pattern 25 (Auto-Shutdown)

## Migration
Pattern 22 (Migration Planning) → Pattern 1 (Architecture) → Pattern 30 (Benchmarking) → Pattern 8 (Deployment) → Pattern 5 (Monitoring)

## Incident Response
Pattern 16 (Incident Response) → Pattern 17/18/19 (Specific Investigation) → Pattern 20 (Log Analysis) → Pattern 5 (Monitoring Improvement)

## Compliance Preparation
Pattern 50 (Compliance Overlay) → Pattern 36 (Compliance Automation) → Pattern 40 (Audit Logging) → Pattern 31 (Security Checklist) → Pattern 41 (Governance)

---

# Common Anti-Patterns to Avoid

❌ **Too vague:** "Build me an API"
✅ **Specific:** "Build an API that handles 1000 req/sec with sub-200ms latency, stores data in PostgreSQL, costs under $500/month"

❌ **Missing context:** "Why is this slow?"
✅ **Complete:** "API latency increased from 180ms to 340ms over 48 hours. No code changes. Database query logs show full table scans on the orders table."

❌ **Trusting without reviewing:** Deploying AI output directly
✅ **Review always:** Check for wildcard IAM, public resources, hardcoded secrets, missing encryption

❌ **One giant prompt:** Asking for everything at once
✅ **Iterate:** Architecture first, then code, then security review, then optimization

❌ **No cost validation:** Building without budget awareness
✅ **Always estimate:** Include budget constraints and validate cost estimates before deploying

❌ **Skipping security:** "I'll add security later"
✅ **Security first:** Use the Security Overlay on every prompt from day one

---

# Red Flags Cheat Sheet

**Always check AI-generated infrastructure for these issues:**

| Category | Red Flag | Fix |
|----------|----------|-----|
| **IAM** | `Resource: "*"` | Scope to specific ARNs |
| **IAM** | `Action: "s3:*"` | List specific actions needed |
| **Network** | `0.0.0.0/0` on non-HTTP ports | Restrict to known IP ranges |
| **Database** | `publicly_accessible = true` | Set to `false`, use private subnets |
| **Secrets** | Hardcoded passwords/keys | Use Secrets Manager/SSM |
| **Encryption** | Missing `encrypted = true` | Add encryption to all storage |
| **Backup** | No backup configuration | Add automated backups |
| **Monitoring** | No alarms configured | Add error rate and latency alarms |
| **Cost** | No budget alerts | Add AWS Budget notifications |
| **Tags** | Missing Environment/Owner tags | Add standard tags to all resources |

---

*The VibeOps Prompt Playbook — By Bola Ogunlana*
*Companion to "Vibe Coding: Build Cloud Infrastructure at the Speed of Thought"*

*© 2025 Bola Ogunlana. All rights reserved.*
