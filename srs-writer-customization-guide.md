# SRS Writer Mode Customization Guide

This guide explains how to customize the SRS Writer mode for specific project needs, industry requirements, and organizational standards. Whether you're adapting it for a fintech startup, healthcare enterprise, or any other domain, this guide provides practical instructions and examples.

## Table of Contents

1. [Mode Configuration Customization](#mode-configuration-customization)
2. [Workflow Customization](#workflow-customization)
3. [Question Templates Customization](#question-templates-customization)
4. [Template Structure Customization](#template-structure-customization)
5. [Examples and Patterns Customization](#examples-and-patterns-customization)
6. [Diagram Templates Customization](#diagram-templates-customization)
7. [Practical Customization Examples](#practical-customization-examples)
8. [Best Practices](#best-practices)

## Mode Configuration Customization

The `.roomodes` file controls the fundamental behavior and permissions of the SRS Writer mode.

### Basic Configuration Structure

```yaml
modes:
  - slug: srs-writer
    name: 📋 SRS Writer
    roleDefinition: >-
      [Mode description and capabilities]
    whenToUse: >-
      [Usage scenarios]
    groups:
      - read
      - - edit
        - fileRegex: \.(md|mdx|txt|yaml|yml)$
          description: SRS documents, markdown files, and configuration files
      - command
      - mcp
```

### Customization Options

#### 1. Modifying the Mode Name and Description

**For Industry-Specific Focus:**

```yaml
# Fintech-specific customization
modes:
  - slug: fintech-srs-writer
    name: 💰 Fintech SRS Writer
    roleDefinition: >-
      You are a Financial Services SRS specialist focusing on payment systems,
      compliance requirements (PCI DSS, SOC 2), and financial regulations.
      You understand banking APIs, transaction processing, and security standards
      specific to financial microservices.
```

**For Healthcare Projects:**

```yaml
# Healthcare-specific customization
modes:
  - slug: healthcare-srs-writer
    name: 🏥 Healthcare SRS Writer
    roleDefinition: >-
      You are a Healthcare SRS specialist with expertise in HIPAA compliance,
      HL7/FHIR standards, and medical device integration. You understand
      patient data privacy, clinical workflows, and healthcare interoperability
      requirements.
```

#### 2. Adjusting File Access Permissions

**For Projects Using Different File Types:**

```yaml
# Adding support for JSON schemas and OpenAPI specs
groups:
  - read
  - - edit
    - fileRegex: \.(md|mdx|txt|yaml|yml|json|openapi)$
      description: SRS documents, API specifications, and schemas
```

**For Restricted Documentation Access:**

```yaml
# Only allow editing in specific directories
groups:
  - read
  - - edit
    - fileRegex: ^docs/srs/.*\.(md|mdx)$
      description: Only SRS documents in the docs/srs directory
```

#### 3. Customizing Tool Availability

**For Enhanced Capabilities:**

```yaml
# Adding diagram generation tools
groups:
  - read
  - edit
  - command
  - mcp
  - browser  # For previewing generated diagrams
```

**For Restricted Environments:**

```yaml
# Remove command execution for security
groups:
  - read
  - edit
  # command removed for security compliance
  - mcp
```

## Workflow Customization

The workflow file (`1_srs_workflow.xml`) defines the phases and process flow.

### Adding Industry-Specific Phases

**For Fintech Projects - Adding Compliance Phase:**

```xml
<phase_summary>
  <!-- Standard phases 1-5 -->
  <phase number="6" name="Compliance & Security Review">
    Ensure PCI DSS compliance, review security controls, validate regulatory requirements
  </phase>
</phase_summary>

<phase_6_compliance>
  <description>
    Review all requirements against financial regulations and security standards.
  </description>
  <steps>
    <step number="1">
      <action>PCI DSS Compliance Check</action>
      <details>
        Verify card data handling, encryption requirements, and access controls.
      </details>
    </step>
    <step number="2">
      <action>Regulatory Mapping</action>
      <details>
        Map requirements to specific regulations (GDPR, PSD2, etc.).
      </details>
    </step>
  </steps>
</phase_6_compliance>
```

### Simplifying for MVP Projects

**Condensed 3-Phase Workflow:**

```xml
<phase_summary>
  <phase number="1" name="Quick Start">
    Gather basic information and define scope
  </phase>
  <phase number="2" name="Core Requirements">
    Define essential functionality and interfaces
  </phase>
  <phase number="3" name="Validation">
    Quick review and generate documentation
  </phase>
</phase_summary>

<workflow_execution>
  <principle>Rapid Documentation - Focus on essentials</principle>
  <principle>Skip detailed use cases for MVP</principle>
  <principle>Emphasize API contracts over implementation details</principle>
</workflow_execution>
```

### Creating Custom Phase Sequences

**For Microservices Migration Projects:**

```xml
<phase_1_migration_analysis>
  <description>
    Analyze existing monolithic functionality before defining microservice requirements.
  </description>
  <steps>
    <step number="1">
      <action>Current State Analysis</action>
      <questions>
        <question>What monolithic functions are being extracted?</question>
        <question>What are the current pain points?</question>
        <question>What data needs to be migrated?</question>
      </questions>
    </step>
  </steps>
</phase_1_migration_analysis>
```

## Question Templates Customization

The questioning guide (`3_questioning_guide.xml`) can be tailored for specific domains.

### Domain-Specific Questions

**For E-commerce Microservices:**

```xml
<phase_1_questions>
  <ecommerce_specific>
    <ask_followup_question>
      <question>What e-commerce functionality will this microservice handle?</question>
      <follow_up>
        <suggest>Product catalog management</suggest>
        <suggest>Shopping cart and checkout</suggest>
        <suggest>Order fulfillment and shipping</suggest>
        <suggest>Inventory tracking and updates</suggest>
      </follow_up>
    </ask_followup_question>
    
    <ask_followup_question>
      <question>What payment gateways need integration?</question>
      <follow_up>
        <suggest>Stripe for credit cards</suggest>
        <suggest>PayPal for digital wallet</suggest>
        <suggest>Klarna for buy-now-pay-later</suggest>
        <suggest>Multiple regional processors</suggest>
      </follow_up>
    </ask_followup_question>
  </ecommerce_specific>
</phase_1_questions>
```

**For IoT Microservices:**

```xml
<phase_2_questions>
  <iot_constraints>
    <ask_followup_question>
      <question>What IoT protocols will this service support?</question>
      <follow_up>
        <suggest>MQTT for lightweight messaging</suggest>
        <suggest>CoAP for constrained devices</suggest>
        <suggest>HTTP/WebSocket for web integration</suggest>
        <suggest>Custom binary protocol</suggest>
      </follow_up>
    </ask_followup_question>
    
    <ask_followup_question>
      <question>How will the service handle device connectivity issues?</question>
      <follow_up>
        <suggest>Store-and-forward for offline devices</suggest>
        <suggest>Automatic reconnection with backoff</suggest>
        <suggest>Device heartbeat monitoring</suggest>
        <suggest>Edge computing fallback</suggest>
      </follow_up>
    </ask_followup_question>
  </iot_constraints>
</phase_2_questions>
```

### Adjusting Question Depth

**For Detailed Enterprise Projects:**

```xml
<detailed_requirements>
  <ask_followup_question>
    <question>What are the specific data retention requirements?</question>
    <follow_up>
      <suggest>7 years for financial records (regulatory)</suggest>
      <suggest>90 days for operational logs</suggest>
      <suggest>Indefinite for audit trails</suggest>
      <suggest>Custom retention per data type</suggest>
    </follow_up>
  </ask_followup_question>
  
  <ask_followup_question>
    <question>What disaster recovery objectives do you have?</question>
    <follow_up>
      <suggest>RTO: 4 hours, RPO: 1 hour</suggest>
      <suggest>RTO: 15 minutes, RPO: 5 minutes</suggest>
      <suggest>RTO: 24 hours, RPO: 4 hours</suggest>
      <suggest>Zero data loss (synchronous replication)</suggest>
    </follow_up>
  </ask_followup_question>
</detailed_requirements>
```

**For Quick MVP Documentation:**

```xml
<mvp_questions>
  <ask_followup_question>
    <question>What's the ONE core function this service must provide?</question>
    <follow_up>
      <suggest>Process user registrations</suggest>
      <suggest>Handle payment transactions</suggest>
      <suggest>Send notifications</suggest>
      <suggest>Store and retrieve data</suggest>
    </follow_up>
  </ask_followup_question>
</mvp_questions>
```

## Template Structure Customization

The template usage guide (`4_template_usage.xml`) defines the SRS document structure.

### Adding Company-Specific Sections

**For Organizations with Security Requirements:**

```xml
<section number="6" name="Security Requirements">
  <subsection number="6.1" name="Authentication and Authorization">
    <template_content><![CDATA[
### 6.1 Authentication and Authorization

**Authentication Method:** <OAuth2.0 | mTLS | API Keys>
**Authorization Model:** <RBAC | ABAC | Custom>

**Roles and Permissions:**
| Role   | Permissions   | Description   |
| ------ | ------------- | ------------- |
| <role> | <permissions> | <description> |
    ]]></template_content>
  </subsection>
  
  <subsection number="6.2" name="Data Protection">
    <template_content><![CDATA[
### 6.2 Data Protection

**Encryption Requirements:**
- At Rest: <AES-256 | Customer-managed keys>
- In Transit: <TLS 1.3 minimum>
- Key Management: <HSM | KMS service>

**Data Classification:**
- PII Fields: <list fields>
- Sensitive Business Data: <list data types>
    ]]></template_content>
  </subsection>
</section>
```

### Creating Lightweight Templates for Startups

**Simplified SRS Template:**

```xml
<lightweight_template>
  <section name="Quick Overview">
    <content><![CDATA[
# <Service Name> - Quick SRS

## What It Does
<2-3 sentences describing the service>

## Key APIs
| Endpoint | Purpose        | Method         |
| -------- | -------------- | -------------- |
| <path>   | <what it does> | <GET/POST/etc> |

## Main Requirements
- The service SHALL <requirement 1>
- The service SHALL <requirement 2>
- The service SHALL <requirement 3>

## Dependencies
- <Service/API 1>: <why needed>
- <Service/API 2>: <why needed>
    ]]></content>
  </section>
</lightweight_template>
```

### Industry-Specific Template Sections

**For Healthcare Microservices:**

```xml
<section number="7" name="HIPAA Compliance">
  <template_content><![CDATA[
### 7. HIPAA Compliance

**PHI Handling:**
- Minimum Necessary Standard: <how implemented>
- Access Controls: <technical controls>
- Audit Logging: <what is logged>

**Technical Safeguards:**
- Encryption: <standards used>
- Integrity Controls: <mechanisms>
- Transmission Security: <protocols>
  ]]></template_content>
</section>
```

## Examples and Patterns Customization

The examples file (`5_examples.xml`) provides interaction patterns.

### Adding Industry-Specific Examples

**Fintech Payment Processing Example:**

```xml
<fintech_example>
  <title>PCI DSS Compliant Payment Service</title>
  <interaction>
    <ai_message><![CDATA[
For your payment processing microservice, I need to ensure PCI DSS compliance. 
Let me ask about card data handling:

1. Will this service store card numbers?
   - No storage (tokenization only)
   - Encrypted storage for recurring payments
   - Temporary storage for processing

2. What PCI DSS scope reduction methods will you use?
   - Network segmentation
   - Tokenization at edge
   - P2PE (Point-to-Point Encryption)
    ]]></ai_message>
  </interaction>
</fintech_example>
```

### Custom Requirement Patterns

**For Real-Time Systems:**

```xml
<realtime_pattern>
  <requirement_template><![CDATA[
**RT-<X.Y>: <Real-Time Requirement>**
- The service SHALL process events within <X> milliseconds (99th percentile)
- The service SHALL maintain <Y> events/second throughput under peak load
- The service SHALL provide backpressure when overwhelmed
  ]]></requirement_template>
</realtime_pattern>
```

## Diagram Templates Customization

The diagram generation guide (`6_diagram_generation.xml`) can be extended with domain patterns.

### Industry-Specific Sequence Patterns

**For Financial Services - Transaction Flow:**

```xml
<pattern name="Financial_Transaction_Pattern">
  <template><![CDATA[
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant AS as Auth Service
    participant PS as Payment Service
    participant RM as Risk Management
    participant LP as Ledger Processor
    participant CB as Core Banking
    
    C->>GW: POST /transfer
    GW->>AS: Validate Token + 2FA
    AS-->>GW: Authorized
    
    GW->>PS: Process Transfer
    activate PS
    PS->>RM: Risk Assessment
    activate RM
    RM->>RM: Check Fraud Rules
    RM->>RM: AML Screening
    RM-->>PS: Risk Score: Low
    deactivate RM
    
    PS->>CB: Debit Source Account
    activate CB
    CB-->>PS: Debited
    deactivate CB
    
    PS->>CB: Credit Target Account
    activate CB
    CB-->>PS: Credited
    deactivate CB
    
    PS->>LP: Record Transaction
    PS-->>GW: 200 OK {transactionId}
    deactivate PS
  ]]></template>
</pattern>
```

**For IoT Device Management:**

```xml
<pattern name="IoT_Device_Provisioning">
  <template><![CDATA[
sequenceDiagram
    participant D as IoT Device
    participant EG as Edge Gateway
    participant DM as Device Manager
    participant CA as Certificate Authority
    participant TS as Time Series DB
    
    D->>EG: Initial Connection (unsecured)
    EG->>DM: New Device {deviceId, type}
    
    DM->>CA: Request Device Certificate
    CA-->>DM: Certificate + Keys
    
    DM-->>EG: Provisioning Data
    EG-->>D: Certificate + Config
    
    D->>D: Install Certificate
    D->>EG: Secure Connection (mTLS)
    
    EG->>DM: Device Online
    DM->>TS: Start Metrics Collection
    
    loop Every 30 seconds
        D->>EG: Telemetry Data
        EG->>TS: Store Metrics
    end
  ]]></template>
</pattern>
```

### Custom Diagram Types

**State Machine Diagrams for Workflow Services:**

```xml
<custom_diagram_type name="state_machine">
  <template><![CDATA[
stateDiagram-v2
    [*] --> Pending: Order Placed
    Pending --> Processing: Payment Authorized
    Pending --> Cancelled: Payment Failed
    
    Processing --> Shipped: Items Packed
    Processing --> BackOrdered: Inventory Shortage
    
    Shipped --> Delivered: Carrier Confirmed
    Shipped --> Lost: Delivery Failed
    
    BackOrdered --> Processing: Stock Replenished
    BackOrdered --> Cancelled: Timeout
    
    Delivered --> [*]: Order Complete
    Cancelled --> [*]: Order Cancelled
    Lost --> Processing: Reshipment Approved
  ]]></template>
</custom_diagram_type>
```

## Practical Customization Examples

### Example 1: Fintech Microservice with Compliance

**Scenario:** A payment processing microservice for a fintech startup that needs PCI DSS compliance and real-time fraud detection.

**Customizations Applied:**

1. **Mode Configuration (.roomodes):**
```yaml
modes:
  - slug: fintech-payment-srs
    name: 💳 Fintech Payment SRS Writer
    roleDefinition: >-
      You are a Fintech SRS specialist with expertise in payment processing,
      PCI DSS compliance, real-time fraud detection, and financial regulations.
      You understand card networks, banking APIs, and financial security standards.
    groups:
      - read
      - - edit
        - fileRegex: \.(md|mdx|yaml|json)$
          description: SRS docs and API schemas
```

2. **Workflow Customization:**
```xml
<!-- Add compliance phase after requirements -->
<phase number="4" name="Security & Compliance Requirements">
  Detailed PCI DSS mapping, fraud rules, and regulatory compliance
</phase>
```

3. **Question Templates:**
```xml
<ask_followup_question>
  <question>What fraud detection rules should be implemented?</question>
  <follow_up>
    <suggest>Velocity checks (frequency limits)</suggest>
    <suggest>Geographic anomaly detection</suggest>
    <suggest>Amount threshold monitoring</suggest>
    <suggest>ML-based behavioral analysis</suggest>
  </follow_up>
</ask_followup_question>
```

### Example 2: Healthcare MVP with HIPAA

**Scenario:** A startup building a patient appointment scheduling microservice with minimal but compliant documentation.

**Customizations Applied:**

1. **Simplified Workflow (3 phases):**
```xml
<phase_summary>
  <phase number="1" name="Core Functionality">
    Define appointment scheduling basics
  </phase>
  <phase number="2" name="HIPAA Requirements">
    Ensure PHI protection and compliance
  </phase>
  <phase number="3" name="Quick Validation">
    Review and generate lean documentation
  </phase>
</phase_summary>
```

2. **Lightweight Template:**
```xml
<mvp_template>
  <section name="Service Overview">
    <content><![CDATA[
## Appointment Scheduling Service - MVP

### Core Function
Schedule, modify, and cancel patient appointments while maintaining HIPAA compliance.

### Protected Health Information (PHI)
- Patient Name (encrypted)
- Date of Birth (encrypted)
- Appointment Details (encrypted)

### Key APIs
| Endpoint                  | Purpose            | PHI Exposed     |
| ------------------------- | ------------------ | --------------- |
| POST /appointments        | Create appointment | Yes (encrypted) |
| GET /appointments/{id}    | Get appointment    | Yes (with auth) |
| DELETE /appointments/{id} | Cancel appointment | No              |
    ]]></content>
  </section>
</mvp_template>
```

### Example 3: Enterprise Migration Project

**Scenario:** Large enterprise extracting order processing from a monolith into microservices.

**Customizations Applied:**

1. **Extended Workflow with Migration Analysis:**
```xml
<phase number="0" name="Legacy System Analysis">
  Document current monolithic implementation before extraction
</phase>

<phase_0_legacy_analysis>
  <steps>
    <step number="1">
      <action>Map Current Dependencies</action>
      <questions>
        <question>Which database tables are accessed?</question>
        <question>What shared libraries are used?</question>
        <question>Which other modules call this code?</question>
      </questions>
    </step>
    <step number="2">
      <action>Identify Extraction Boundaries</action>
      <details>
        Define what stays in monolith vs. what moves to microservice
      </details>
    </step>
  </steps>
</phase_0_legacy_analysis>
```

2. **Migration-Specific Patterns:**
```xml
<pattern name="Strangler_Fig_Pattern">
  <description>
    Gradually replace monolith functionality with microservice calls
  </description>
  <diagram><![CDATA[
sequenceDiagram
    participant C as Client
    participant M as Monolith
    participant P as Proxy/Router
    participant MS as New Microservice
    
    Note over P: Phase 1: Shadow Mode
    C->>M: Legacy Request
    M->>P: Forward Copy
    P->>MS: Shadow Request
    MS-->>P: (Response Logged)
    M-->>C: Legacy Response
    
    Note over P: Phase 2: Partial Migration
    C->>P: Request
    alt New Functionality
        P->>MS: Route to Microservice
        MS-->>P: Response
    else Legacy Functionality
        P->>M: Route to Monolith
        M-->>P: Response
    end
    P-->>C: Response
    
    Note over P: Phase 3: Full Migration
    C->>P: Request
    P->>MS: All Requests
    MS-->>P: Response
    P-->>C: Response
  ]]></diagram>
</pattern>
```

## Best Practices

### 1. Start with Minimal Changes
- Begin by customizing only what's necessary for your specific domain
- Test the mode with small changes before major overhauls
- Keep the core workflow structure unless fundamentally different needs exist

### 2. Maintain Consistency
- Use consistent terminology throughout all customized files
- Ensure question templates align with your template structure
- Keep examples relevant to your customizations

### 3. Version Control Your Customizations
```bash
# Create a custom mode directory
mkdir .roo/custom-srs-modes/fintech
cp -r .roo/rules-srs-writer/* .roo/custom-srs-modes/fintech/

# Track changes
git add .roo/custom-srs-modes/
git commit -m "Add fintech-specific SRS customizations"
```

### 4. Document Your Customizations
Create a `CUSTOMIZATION_LOG.md` file:

```markdown
# SRS Writer Customizations

## Version 1.0 - Fintech Focus
- Added PCI DSS compliance phase
- Included fraud detection questions
- Added payment-specific diagram patterns

## Changes Made:
1. `.roomodes`: Updated role definition for financial expertise
2. `1_srs_workflow.xml`: Added Phase 6 for compliance
3. `3_questioning_guide.xml`: Added payment-specific questions
...
```

### 5. Test with Real Projects
- Run through a complete SRS creation with your customizations
- Gather feedback from team members
- Iterate based on actual usage

### 6. Share and Collaborate
- Export your customizations for team use
- Create templates for common scenarios
- Build a library of industry-specific patterns

## Conclusion

The SRS Writer mode is highly customizable to meet specific industry needs, compliance requirements, and organizational standards. By following this guide, you can create tailored versions that maintain the mode's systematic approach while addressing your unique requirements.

Remember: The goal is to make the SRS creation process more efficient and relevant to your specific context, not to complicate it. Start simple, test thoroughly, and iterate based on real-world usage.