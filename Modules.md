# Complete SSDLC & DevSecOps Interview Syllabus

**Engineer III / Senior Engineer preparation**

- **Target interview:** January 2027
- **Target role:** DevSecOps / Security Engineering
- **Preparation level:** Intermediate to Advanced
- **Coverage:** Technical + Architecture + Enterprise Governance + Leadership

---

I've structured this as a comprehensive syllabus with 15 modules, broken down into individual topics and subtopics.

Use this as your master curriculum. We will study each module and topic systematically.

---

## Module 1 – SDLC, SSDLC & DevSecOps Fundamentals

> **Objective:** Understand software development methodologies and how security integrates into them.

### 1.1 Software Development Lifecycle (SDLC)

- Definition of SDLC
- Objectives of SDLC
- Traditional SDLC models
- Waterfall Model
- Agile Model
- Scrum Framework
- DevOps Lifecycle
- CI/CD Lifecycle
- Software Development Phases

### 1.2 Secure Software Development Lifecycle (SSDLC)

- Definition of SSDLC
- Objectives of SSDLC
- Why SSDLC is required
- SSDLC vs SDLC
- SSDLC vs DevSecOps
- Security throughout the development lifecycle
- Security by Design
- Security by Default
- Shift Left Security
- Shift Right Security
- Security Gates
- Continuous Security

### 1.3 DevSecOps Fundamentals

- Definition of DevSecOps
- DevSecOps principles
- DevOps vs DevSecOps
- DevSecOps culture
- Shared security responsibility
- Developer security ownership
- Security automation
- Continuous Security Integration
- Security as Code
- Policy as Code
- Infrastructure as Code

### 1.4 SSDLC Implementation Models

- Microsoft Security Development Lifecycle
- NIST Secure Software Development Framework
- OWASP Software Assurance Maturity Model
- BSIMM overview
- Secure development practices
- SSDLC maturity assessment

---

## Module 2 – Security Governance, Risk & Compliance

> **Objective:** Understand how organizations establish and manage security standards.

### 2.1 Security Governance

- Security policies
- Security standards
- Security procedures
- Security guidelines
- Security baselines
- Security control ownership
- Security responsibilities
- Security governance frameworks

### 2.2 Risk Management

- Risk identification
- Risk assessment
- Risk analysis
- Risk prioritization
- Risk mitigation
- Risk acceptance
- Risk transfer
- Risk avoidance
- Qualitative risk assessment
- Quantitative risk assessment
- Residual risk
- Inherent risk
- Risk register

### 2.3 Security Compliance

- Regulatory compliance
- Internal security standards
- Security audits
- Audit evidence
- Control validation
- Compliance reporting
- Security exceptions
- Policy enforcement

### 2.4 Security Frameworks and Standards

- NIST Cybersecurity Framework
- NIST SP 800-53
- NIST SP 800-218 (SSDF)
- ISO 27001
- ISO 27002
- SOC 2
- PCI DSS
- CIS Benchmarks
- OWASP SAMM
- BSIMM

---

## Module 3 – Security Requirements Engineering

> **Objective:** Learn how to define security requirements before software development begins.

### 3.1 Requirements Engineering

- Functional requirements
- Non-functional requirements
- Security requirements
- Business requirements
- Technical requirements
- Security acceptance criteria

### 3.2 Security Requirements

- Authentication requirements
- Authorization requirements
- Access control requirements
- Data protection requirements
- Encryption requirements
- Logging and monitoring requirements
- Availability requirements
- Session management requirements
- Password policies
- Secure communication requirements

### 3.3 Data Security

- Data classification
- Data sensitivity
- Data confidentiality
- Data integrity
- Data availability
- Data at rest
- Data in transit
- Data in use
- Data retention
- Data disposal
- Data masking
- Data anonymization
- Data loss prevention

### 3.4 Identity and Access Requirements

- Identity lifecycle
- Authentication
- Authorization
- MFA
- SSO
- RBAC
- ABAC
- Least privilege
- Privileged access management
- Service accounts
- Machine identities

---

## Module 4 – Threat Modeling & Secure Architecture

> **Objective:** Identify security threats during application design and architecture.

### 4.1 Threat Modeling Fundamentals

- Definition of threat modeling
- Threat modeling objectives
- Threat identification
- Attack surface analysis
- Threat agents
- Attack vectors
- Attack scenarios
- Security assumptions
- Trust boundaries

### 4.2 Threat Modeling Methodologies

- STRIDE
- DREAD
- PASTA
- OCTAVE
- Attack Trees
- MITRE ATT&CK overview
- Threat prioritization

### 4.3 Data Flow Diagrams (DFD)

- DFD fundamentals
- External entities
- Processes
- Data stores
- Data flows
- Trust boundaries
- Security zones
- DFD-based threat identification

### 4.4 Secure Architecture Principles

- Defense in Depth
- Zero Trust Architecture
- Least Privilege
- Fail Secure
- Secure by Default
- Separation of Duties
- Network Segmentation
- Microsegmentation
- Secure API Architecture
- Secure Database Architecture
- Secure Authentication Architecture

### 4.5 Architecture Security Reviews

- Architecture risk assessment
- Design review
- Security architecture review
- Attack surface review
- Security control mapping
- Security design documentation

---

## Module 5 – Application Security & Secure Coding

> **Objective:** Understand application-level vulnerabilities and secure development practices.

### 5.1 Secure Coding Fundamentals

- Secure coding principles
- Input validation
- Output encoding
- Error handling
- Exception handling
- Secure session management
- Secure authentication
- Secure authorization
- Secure file handling
- Secure logging
- Memory safety
- Race conditions

### 5.2 OWASP Top 10

- Broken Access Control
- Cryptographic Failures
- Injection
- Insecure Design
- Security Misconfiguration
- Vulnerable and Outdated Components
- Identification and Authentication Failures
- Software and Data Integrity Failures
- Security Logging and Monitoring Failures
- Mishandling of Exceptional Conditions

### 5.3 Common Application Vulnerabilities

- SQL Injection
- NoSQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Server-Side Request Forgery (SSRF)
- Remote Code Execution (RCE)
- Local File Inclusion (LFI)
- Remote File Inclusion (RFI)
- Path Traversal
- XML External Entity (XXE)
- Insecure Deserialization
- Broken Object Level Authorization (BOLA)
- IDOR
- Command Injection
- Clickjacking
- Open Redirect
- HTTP Request Smuggling

### 5.4 Authentication & Authorization Security

- Password security
- Password hashing
- Salt and pepper
- JWT
- OAuth 2.0
- OpenID Connect
- SAML
- Session-based authentication
- Token-based authentication
- API authentication
- MFA
- RBAC
- ABAC
- Privilege escalation

### 5.5 Application Security Testing

- Secure code reviews
- Manual code reviews
- Automated code reviews
- Static analysis
- Application security testing
- Vulnerability verification
- Secure coding standards

---

## Module 6 – Cryptography & Secrets Management

> **Objective:** Understand how sensitive information and cryptographic assets are protected.

### 6.1 Cryptography Fundamentals

- Symmetric encryption
- Asymmetric encryption
- Hashing
- Digital signatures
- Digital certificates
- Public Key Infrastructure (PKI)
- Key exchange
- Key management
- Cryptographic algorithms
- Encryption vs hashing
- Encryption vs encoding

### 6.2 Encryption Standards

- AES
- RSA
- ECC
- SHA-256
- SHA-512
- HMAC
- TLS
- SSL
- TLS handshake
- Certificate validation
- Certificate lifecycle

### 6.3 Secrets Management

- Hardcoded secrets
- API keys
- Password management
- SSH keys
- Database credentials
- Application secrets
- Environment variables
- Secret rotation
- Secret expiration
- Secret leakage detection
- Centralized secrets management

### 6.4 Enterprise Secrets Management Tools

- HashiCorp Vault
- CyberArk
- AWS Secrets Manager
- Azure Key Vault
- Kubernetes Secrets
- External Secrets Operator
- Dynamic secrets
- Secret injection
- Credential rotation
- Privileged Access Management (PAM)

---

## Module 7 – DevSecOps CI/CD Pipeline Security

> **Critical priority**  
> **Objective:** Integrate automated security controls into software delivery pipelines.

### 7.1 CI/CD Fundamentals

- Continuous Integration
- Continuous Delivery
- Continuous Deployment
- CI/CD architecture
- Pipeline stages
- Build automation
- Artifact management
- Pipeline orchestration
- Pipeline security

### 7.2 Source Code Security

- Git security
- Branch protection
- Pull request security
- Code review policies
- Commit signing
- Repository permissions
- Secret scanning
- Repository security

### 7.3 Static Application Security Testing (SAST)

- SAST fundamentals
- How SAST works
- Static code analysis
- Rule-based analysis
- Data flow analysis
- Taint analysis
- False positives
- False negatives
- SAST integration into CI/CD
- SAST reporting
- SAST security gates

### 7.4 Software Composition Analysis (SCA)

- SCA fundamentals
- Dependency analysis
- Direct dependencies
- Transitive dependencies
- Open-source vulnerabilities
- Dependency confusion
- Dependency pinning
- Package integrity
- License compliance
- Vulnerable dependency remediation

### 7.5 Secret Scanning

- Secret detection
- Credential leakage
- Git history scanning
- Pre-commit scanning
- Repository scanning
- Automated secret revocation
- Secret remediation

### 7.6 CI/CD Security Tools

- Jenkins security
- GitLab CI security
- GitHub Actions security
- Azure DevOps security
- SonarQube
- Checkmarx
- Semgrep
- Snyk
- OWASP Dependency-Check
- Gitleaks
- TruffleHog

### 7.7 Security Gates

- Security gate fundamentals
- Severity-based gates
- Risk-based gates
- Quality gates
- Build blocking
- Deployment blocking
- Vulnerability thresholds
- Exception handling
- False-positive management
- Security approval workflows

---

## Module 8 – Dynamic Application Security Testing & Security Validation

> **Objective:** Understand how to test applications while they are running.

### 8.1 Security Testing Methodologies

- Static testing
- Dynamic testing
- Interactive testing
- Runtime testing
- Manual security testing
- Automated security testing
- Penetration testing
- Vulnerability assessment
- Fuzz testing

### 8.2 Dynamic Application Security Testing (DAST)

- DAST fundamentals
- How DAST works
- Crawling and spidering
- Active scanning
- Passive scanning
- Authenticated scanning
- Unauthenticated scanning
- DAST limitations
- DAST integration into CI/CD

### 8.3 Interactive Application Security Testing (IAST)

- IAST fundamentals
- Runtime instrumentation
- Vulnerability detection
- SAST vs DAST vs IAST
- IAST use cases
- IAST limitations

### 8.4 API Security Testing

- REST API security
- GraphQL security
- API authentication
- API authorization
- Rate limiting
- Input validation
- BOLA testing
- API fuzzing
- API penetration testing

### 8.5 Security Testing Tools

- OWASP ZAP
- Burp Suite
- Postman
- Nuclei
- Nikto
- Metasploit fundamentals
- Fuzzing tools

---

## Module 9 – Vulnerability Management & Risk Prioritization

> **Objective:** Understand how enterprises manage vulnerabilities throughout their lifecycle.

### 9.1 Vulnerability Fundamentals

- Vulnerability
- Threat
- Risk
- Exploit
- Exposure
- Zero-day vulnerability
- Known exploited vulnerability
- Security misconfiguration

### 9.2 Vulnerability Identification

- Vulnerability scanning
- Application scanning
- Infrastructure scanning
- Container scanning
- Dependency scanning
- Cloud vulnerability scanning
- Vulnerability discovery
- Vulnerability validation

### 9.3 Vulnerability Scoring

- CVE
- CVSS
- CVSS Base Score
- CVSS Temporal Score
- CVSS Environmental Score
- CWE
- CPE
- EPSS
- CISA Known Exploited Vulnerabilities (KEV)

### 9.4 Vulnerability Lifecycle

- Discovery
- Identification
- Validation
- Classification
- Prioritization
- Assignment
- Remediation
- Retesting
- Closure
- Continuous monitoring

### 9.5 Vulnerability Management Operations

- Remediation SLAs
- Vulnerability backlog
- Risk acceptance
- Security exceptions
- Compensating controls
- Vulnerability reporting
- Root cause analysis
- Vulnerability deduplication
- Mean Time to Remediate (MTTR)

---

## Module 10 – Container, Kubernetes & Infrastructure Security

> **Objective:** Secure infrastructure and workloads used by modern applications.

### 10.1 Docker Security

- Docker architecture
- Container isolation
- Container vulnerabilities
- Docker image hardening
- Minimal base images
- Non-root containers
- Dockerfile security
- Image scanning
- Image signing
- Runtime security
- Docker daemon security
- Container privileges

### 10.2 Kubernetes Security

- Kubernetes architecture
- Kubernetes control plane security
- RBAC
- Service accounts
- Pod Security Standards
- Network Policies
- Secrets management
- Admission controllers
- Security contexts
- Namespace isolation
- Image security
- Runtime security
- Kubernetes audit logging

### 10.3 Infrastructure as Code (IaC) Security

- IaC fundamentals
- Terraform security
- CloudFormation security
- Infrastructure misconfigurations
- Secure infrastructure templates
- IaC scanning
- Policy as Code
- Drift detection
- Infrastructure compliance

### 10.4 IaC Security Tools

- Checkov
- tfsec
- Trivy
- Terrascan
- Open Policy Agent (OPA)
- Conftest

### 10.5 Cloud Security

- Cloud shared responsibility model
- AWS IAM
- Azure IAM
- Cloud network security
- Security groups
- Cloud storage security
- Encryption
- Cloud logging
- Cloud monitoring
- Cloud security posture management
- Cloud misconfiguration detection

---

## Module 11 – Software Supply Chain Security

> **Objective:** Protect software from compromised dependencies, build processes and artifacts.

### 11.1 Software Supply Chain Fundamentals

- Software supply chain
- Supply chain attacks
- Third-party dependencies
- Open-source security
- Dependency integrity
- Build integrity
- Artifact integrity
- Repository security

### 11.2 Software Bill of Materials (SBOM)

- SBOM fundamentals
- SBOM generation
- SBOM consumption
- Dependency inventory
- SPDX
- CycloneDX
- SBOM vulnerability analysis
- SBOM lifecycle management

### 11.3 Software Artifact Security

- Artifact signing
- Image signing
- Digital signatures
- Artifact verification
- Build provenance
- Build attestation
- Trusted build systems
- Artifact repositories

### 11.4 Supply Chain Security Frameworks

- SLSA
- Sigstore
- in-toto
- NIST SSDF
- Secure build environments
- Dependency verification
- Reproducible builds

---

## Module 12 – Production Security, Monitoring & Incident Response

> **Objective:** Understand how security is maintained after software reaches production.

### 12.1 Security Monitoring

- Security event monitoring
- Application logging
- Infrastructure logging
- Audit logging
- Centralized logging
- SIEM
- SOC operations
- Security alerts
- Anomaly detection

### 12.2 Security Monitoring Tools

- Splunk
- Grafana
- Prometheus
- ELK Stack
- OpenSearch
- Cloud-native monitoring tools

### 12.3 Incident Response

- Incident identification
- Incident classification
- Incident containment
- Incident eradication
- Incident recovery
- Post-incident analysis
- Root cause analysis
- Lessons learned
- Incident documentation

### 12.4 Continuous Security

- Continuous vulnerability scanning
- Continuous compliance
- Runtime protection
- Patch management
- Configuration management
- Security posture monitoring
- Security drift detection
- Continuous improvement

---

## Module 13 – Enterprise SSDLC Architecture & Security Engineering

> **Senior Engineer priority**  
> **Objective:** Learn to design and operate security engineering solutions at enterprise scale.

### 13.1 Enterprise SSDLC Architecture

- Centralized SSDLC architecture
- Decentralized SSDLC architecture
- Hybrid SSDLC architecture
- Shared security platforms
- Security platform engineering
- Multi-team integration
- Reusable security pipelines
- Standardized security controls

### 13.2 Security Automation Architecture

- Security orchestration
- Automated vulnerability ingestion
- Security finding aggregation
- Vulnerability deduplication
- Automated ticket creation
- Security workflow automation
- Security policy enforcement
- Automated remediation
- Security exception automation

### 13.3 Enterprise Security Governance

- Security ownership models
- Security champions
- Developer enablement
- Central security teams
- Security approval workflows
- Risk acceptance workflows
- Audit evidence management
- Security control standardization

### 13.4 Enterprise Scalability

- Multi-team CI/CD integration
- Centralized scanner management
- Distributed scanning architecture
- High availability
- Fault tolerance
- Performance optimization
- Scanner resource management
- Pipeline scalability
- Security platform observability

### 13.5 Security Metrics and KPIs

- MTTR
- Vulnerability density
- Vulnerability backlog
- Security gate failure rate
- Critical vulnerability exposure
- Pipeline security coverage
- Application security coverage
- Exception aging
- Remediation SLA compliance
- Security maturity score

### 13.6 Enterprise Architecture Decisions

- Centralized vs decentralized scanning
- Blocking vs non-blocking scans
- Synchronous vs asynchronous scanning
- Build-time vs runtime controls
- Risk-based enforcement
- Security automation trade-offs
- Developer productivity vs security
- Cost vs security effectiveness

---

## Module 14 – Advanced Security Concepts

> **Objective:** Develop additional technical depth expected of a senior security engineer.

### 14.1 Zero Trust Security

- Zero Trust principles
- Identity-centric security
- Continuous authentication
- Device trust
- Microsegmentation
- Least privilege
- Zero Trust architecture

### 14.2 Identity Security

- Identity governance
- Privileged access management
- Service identity
- Workload identity
- Machine-to-machine authentication
- Identity federation
- Just-in-Time access
- Just-Enough Administration

### 14.3 Advanced Application Security

- Memory corruption
- Buffer overflow
- Race conditions
- Deserialization attacks
- Prototype pollution
- Supply chain injection
- Server-side template injection
- Advanced API vulnerabilities

### 14.4 Security Engineering Concepts

- Chaos engineering and security
- Security testing automation
- Adversarial testing
- Attack simulation
- Security control validation
- Detection engineering
- MITRE ATT&CK mapping
- Purple teaming fundamentals

### 14.5 Emerging Security Areas

- AI application security
- LLM security
- Prompt injection
- RAG security
- Model supply chain security
- AI data leakage
- AI governance
- Secure MCP integrations

---

## Module 15 – Senior Engineer Interview & Leadership Preparation

> **Objective:** Demonstrate ownership, architectural decision-making and leadership.

### 15.1 Technical Interview Preparation

- SSDLC architecture explanation
- CI/CD security architecture
- SAST/SCA/DAST comparisons
- Vulnerability management scenarios
- Secure coding scenarios
- Container security scenarios
- Cloud security scenarios
- API security scenarios
- Troubleshooting security pipelines
- Security automation design

### 15.2 System Design & Architecture

- Design an enterprise SSDLC platform
- Design a centralized vulnerability management system
- Design a security scanning platform
- Design a secrets management architecture
- Design a secure software supply chain
- Design a security dashboard
- Design a multi-team security automation framework
- Design scalable security gates

### 15.3 Scenario-Based Interview Questions

- Critical vulnerability discovered before production.
- Development team bypasses security controls.
- Security scanning delays deployment.
- False positives increase significantly.
- Thousands of vulnerabilities across multiple applications.
- Compromised third-party dependency.
- Exposed production credentials.
- Security pipeline outage.
- Failed compliance audit.
- Production security incident.

### 15.4 Leadership & Ownership

- Technical ownership
- Cross-team collaboration
- Stakeholder management
- Technical decision-making
- Conflict resolution
- Mentoring engineers
- Security awareness
- Prioritization
- Risk communication
- Continuous improvement

### 15.5 Project & Experience Presentation

- Explain your Verizon security projects.
- Explain your architecture decisions.
- Explain automation challenges.
- Explain measurable business impact.
- Explain production incidents.
- Explain lessons learned.
- Explain technical trade-offs.
- Demonstrate end-to-end ownership.

---

## 16. Recommended syllabus priority

Not every module needs equal depth. This is how I would prioritize your preparation.

| Module | Priority |
| :--- | :--- |
| 1. SSDLC Fundamentals | Critical |
| 2. Governance & Risk | High |
| 3. Security Requirements | High |
| 4. Threat Modeling | Critical |
| 5. Application Security | Critical |
| 6. Cryptography & Secrets | High |
| 7. CI/CD Security | Critical |
| 8. Security Testing | Critical |
| 9. Vulnerability Management | Critical |
| 10. Infrastructure Security | High |
| 11. Supply Chain Security | High |
| 12. Production Security | High |
| 13. Enterprise Architecture | Critical |
| 14. Advanced Security | Medium |
| 15. Senior Interview Preparation | Critical |

---

## 17. How we will use this syllabus

I suggest maintaining the following structure for every module:

- **Conceptual learning:** Definitions, principles and fundamentals.
- **Technical deep dive:** How the technology works internally.
- **Tools:** Practical tools and configurations.
- **Architecture:** Enterprise implementation and design.
- **Hands-on lab:** Build or configure something.
- **Interview preparation:** Technical and scenario-based questions.
- **Assessment:** Test your understanding before moving forward.

> **One important rule:** We will not skip a topic just because you have used a related tool at work. For senior-level interviews, you need to understand the underlying principles, implementation, limitations and trade-offs.

This is your master SSDLC syllabus. We can now take it module by module, topic by topic, without jumping around.
