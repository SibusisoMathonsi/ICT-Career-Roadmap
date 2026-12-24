# ICT Career Roadmap & Practical Portfolio

> **A hands-on development handbook for building job-ready skills in IT Support, Systems Administration, Networking, Cybersecurity, IT Automation and C#/.NET Software Development.**

This repository is the master plan for a practical ICT portfolio. It is designed to be followed project by project. Each project should produce working technical evidence—not just notes or copied tutorials—that can be demonstrated to recruiters and discussed in interviews.

**Primary career direction:** IT Support / Service Desk / Desktop Support / Junior Systems & Network Support  
**Supporting capabilities:** Cybersecurity fundamentals, scripting and automation, application support, C#/.NET development  
**Approach:** Learn → Plan → Build → Test → Troubleshoot → Document → Publish

---

## Table of contents

- [1. Career objective](#1-career-objective)
- [2. How to use this roadmap](#2-how-to-use-this-roadmap)
- [3. Skills map](#3-skills-map)
- [4. Project portfolio](#4-project-portfolio)
  - [Project 1 — Windows Server and Active Directory Lab](#project-1--windows-server-and-active-directory-administration-lab)
  - [Project 2 — IT Service Desk and Asset Management System](#project-2--it-service-desk-and-asset-management-system)
  - [Project 3 — Network Troubleshooting and Monitoring Toolkit](#project-3--network-troubleshooting-and-monitoring-toolkit)
  - [Project 4 — Windows IT Support Automation Toolkit](#project-4--windows-it-support-automation-toolkit)
  - [Project 5 — Cybersecurity and Defensive Assessment Lab](#project-5--cybersecurity-and-defensive-assessment-lab)
  - [Project 6 — Banking Management REST API](#project-6--banking-management-rest-api)
- [5. Suggested development sequence](#5-suggested-development-sequence)
- [6. Definition of done](#6-definition-of-done-portfolio-quality-standard)
- [7. GitHub standards](#7-github-standards)
- [8. Interview preparation](#8-interview-preparation)
- [9. Progress tracker](#9-progress-tracker)
- [10. Learning and reference resources](#10-learning-and-reference-resources)
- [11. Ground rules](#11-ground-rules)

---

## 1. Career objective

Build credible practical evidence for entry-level roles such as:

- IT Support Technician
- Service Desk Analyst
- Desktop Support Technician
- IT Graduate / ICT Intern
- Junior Systems Administrator
- Junior Network Support Technician
- Application Support Analyst
- Junior C#/.NET Developer

The portfolio should demonstrate that I can:

1. Diagnose and resolve common workstation, user-account, application and connectivity problems.
2. Explain core networking concepts and use diagnostic tools methodically.
3. Perform foundational Windows administration tasks in a safe lab.
4. Automate repetitive support tasks using PowerShell and Python.
5. Apply security fundamentals and document risks and remediation.
6. Design, build, test and document a maintainable software application.
7. Communicate technical work clearly to technical and non-technical people.

This is a learning and evidence plan. A topic is not a professional competency merely because it appears in this README. Only claim skills that have been practised and can be demonstrated.

## 2. How to use this roadmap

### The project workflow

Follow this cycle for every project:

1. **Understand:** Learn the concepts and vocabulary needed for the project.
2. **Specify:** Write the problem statement, requirements, scope and acceptance criteria.
3. **Design:** Draw the architecture, workflow, network or database design before implementation.
4. **Build:** Implement one small milestone at a time.
5. **Test:** Test normal behaviour, invalid input, failure cases and recovery.
6. **Troubleshoot:** Record problems encountered, evidence collected, root cause and resolution.
7. **Document:** Add diagrams, screenshots, commands, setup steps and lessons learned.
8. **Publish:** Push meaningful commits and make the repository understandable to someone who has never seen it.

### Keep a project log

For every work session, record:

- Date and milestone.
- What I intended to do.
- What I completed.
- Commands, tools or technologies used.
- Errors encountered and how I investigated them.
- What I learned.
- Next action.

Do not copy commands blindly. Understand what a command changes, what output to expect and how to undo or recover from a mistake.

### Recommended weekly routine

A useful 10-hour week could look like this:

| Activity | Time |
|---|---:|
| Study concepts and official documentation | 2 hours |
| Hands-on implementation | 5 hours |
| Testing and troubleshooting | 1 hour |
| Documentation and screenshots | 1 hour |
| Review and Git commits | 1 hour |

Adjust the hours to your actual availability. Consistency and finished evidence matter more than speed.

---

## 3. Skills map

| Area | Skills to practise | Evidence to publish |
|---|---|---|
| IT support | Troubleshooting, ticket handling, Windows, hardware and software basics | Incident reports, support procedures, ticket system |
| Windows administration | Users, groups, permissions, services, policies, logs | Lab guide, screenshots, PowerShell scripts |
| Networking | IPv4, subnetting, DNS, DHCP, routing basics, TCP/UDP, Wi-Fi | Network diagrams, diagnostic reports, monitoring tool |
| Cybersecurity | Least privilege, patching, firewall basics, secure configuration, risk assessment | Defensive assessment reports and remediation |
| Automation | PowerShell, Python, error handling, logging, scheduled tasks | Reusable scripts and sample output |
| Software development | C#, OOP, ASP.NET Core, REST, SQL, testing, Git | Working application, API docs, tests and diagrams |
| Professional practice | Documentation, communication, prioritisation, version control | READMEs, change logs, issue records and project notes |

### Foundational topics to review

- Computer components, peripherals, storage and common hardware faults.
- Windows installation, updates, drivers, Device Manager and Event Viewer.
- Filesystems, local accounts, permissions and services.
- IPv4 addressing, subnet masks, default gateways and DNS.
- DHCP leases, name resolution and basic routing.
- Command-line use in Command Prompt and PowerShell.
- Basic SQL, relational database concepts and application architecture.
- Authentication, authorisation, least privilege and secure handling of credentials.

---

# 4. Project portfolio

## Project 1 — Windows Server and Active Directory Administration Lab

**Priority:** 1 — start here  
**Career relevance:** IT Support, Service Desk, Desktop Support, Junior Systems Administration  
**Technologies:** Windows Server, Windows client OS, Active Directory Domain Services, DNS, DHCP, Group Policy, PowerShell, VirtualBox or another suitable hypervisor.

### Business scenario

A small organisation has employees who need centrally managed accounts, computers, shared folders and access permissions. Build a safe virtual lab that simulates how an IT administrator would manage this environment.

### Learning objectives

- Understand the difference between a workgroup and a domain.
- Explain what a domain controller does.
- Create and manage users, groups and organisational units.
- Understand how DNS supports domain services.
- Understand DHCP scopes and client addressing.
- Apply basic Group Policy settings.
- Configure shared folders and NTFS permissions.
- Investigate common domain and login problems.
- Use PowerShell for basic administration.

### Proposed lab architecture

Start small. A single server VM and one client VM are sufficient for the first milestones. Add a second client only when the machine can run the lab reliably.

```text
             Virtual Lab Network
                     |
          +----------+----------+
          |                     |
   +-------------+       +-------------+
   | Windows     |       | Windows     |
   | Server      |       | Client      |
   |             |       |             |
   | AD DS       |       | Domain      |
   | DNS         |       | joined      |
   | DHCP*       |       | workstation |
   | File share  |       |             |
   +-------------+       +-------------+

   *Configure DHCP only when the lab network
    and addressing plan are understood.
```

Use an isolated virtual network for practice. Do not accidentally expose experimental DHCP services to a real home, school or workplace network.

### Implementation milestones

**Milestone 1 — Prepare the lab**
- [ ] Check hardware capacity and available disk space.
- [ ] Install and configure a hypervisor.
- [ ] Create an isolated virtual network.
- [ ] Create a Windows Server VM.
- [ ] Record VM specifications and network settings.
- [ ] Take a clean snapshot before major configuration.

**Milestone 2 — Configure the server**
- [ ] Set a meaningful computer name.
- [ ] Configure a planned static IP address for the server.
- [ ] Install Active Directory Domain Services.
- [ ] Promote the server to a domain controller.
- [ ] Create a lab domain using a reserved internal naming convention.
- [ ] Verify that the server can resolve the domain through DNS.

**Milestone 3 — Manage identities**
- [ ] Create organisational units for departments.
- [ ] Create sample users with fictional identities.
- [ ] Create security groups.
- [ ] Add users to appropriate groups.
- [ ] Practise disabling, enabling and resetting accounts.
- [ ] Document the difference between users, groups and organisational units.

**Milestone 4 — Join and manage a client**
- [ ] Configure the client to use the lab DNS server.
- [ ] Join the client to the domain.
- [ ] Sign in using a domain test account.
- [ ] Verify the computer and user in Active Directory.
- [ ] Document what happens when DNS is configured incorrectly.

**Milestone 5 — Policies, shares and permissions**
- [ ] Create and link a basic Group Policy Object.
- [ ] Apply a simple policy to a test organisational unit.
- [ ] Create a shared folder.
- [ ] Configure share and NTFS permissions deliberately.
- [ ] Test access using different fictional users.
- [ ] Explain the principle of least privilege.

**Milestone 6 — Operations and troubleshooting**
- [ ] Inspect relevant Windows event logs.
- [ ] Check domain connectivity and name resolution.
- [ ] Investigate a failed login scenario.
- [ ] Investigate a client that cannot locate the domain.
- [ ] Investigate a user who cannot access a share.
- [ ] Write an incident report for each scenario.

### Practical troubleshooting scenarios

| Incident | Investigation evidence | Expected learning |
|---|---|---|
| User cannot sign in | Error message, account status, event logs | Account and authentication troubleshooting |
| Client cannot join domain | IP settings, DNS settings, connectivity | Domain discovery and DNS |
| Shared folder access denied | Group membership and permissions | Access control |
| Policy does not apply | GPO link, scope, client policy results | Group Policy processing |
| Client has incorrect IP settings | IP configuration and DHCP lease | Addressing and DHCP |

### Useful commands to practise

```powershell
# Display detailed network configuration
ipconfig /all

# Test connectivity to the lab server
ping <SERVER-IP>

# Test DNS name resolution
nslookup <YOUR-LAB-DOMAIN>

# Display domain and logon information
whoami /all

# Display applied Group Policy information
gpresult /r

# Display running services
Get-Service

# Display local computer information
Get-ComputerInfo
```

Replace placeholders with your own lab values. Some commands require elevated permissions.

### Completion deliverables

- Lab architecture diagram.
- Addressing plan and VM configuration table.
- Step-by-step installation and configuration guide.
- Screenshots showing AD users, groups, DNS, policies and client domain membership.
- At least five troubleshooting reports.
- A PowerShell folder containing scripts you wrote and tested.
- A final reflection explaining what failed, how you diagnosed it and what you would improve.

**Done when:** Another learner can follow your guide to reproduce the lab, and you can explain the purpose of each major configuration.

---

## Project 2 — IT Service Desk and Asset Management System

**Priority:** 2  
**Career relevance:** IT Support, Service Desk, Application Support, Junior .NET Development  
**Technologies:** C#, ASP.NET Core Web API, Entity Framework Core, SQL Server, HTML, CSS, JavaScript, Git.

### Business scenario

A company receives support requests through calls and emails. Requests are lost, technicians cannot see ownership clearly, and managers cannot track resolution progress. Build a central system to record incidents and manage company IT assets.

### Core user roles

- **Employee:** Creates and views their own tickets.
- **Technician:** Views assigned tickets, updates status and records troubleshooting.
- **IT Manager:** Assigns tickets, manages assets and views operational summaries.
- **Administrator:** Manages users, roles and system configuration.

### Functional requirements

**Ticket management**
- [ ] Create a ticket with a subject, description and category.
- [ ] Set priority: Low, Medium, High or Critical.
- [ ] Track status: Open, Assigned, In Progress, Waiting, Resolved or Closed.
- [ ] Assign a ticket to a technician.
- [ ] Record troubleshooting notes and resolution details.
- [ ] Record created, updated and resolved dates.
- [ ] Maintain a history of ticket status changes.

**Asset management**
- [ ] Register an asset with asset tag, type, manufacturer and model.
- [ ] Record serial number and purchase or warranty details where appropriate.
- [ ] Assign an asset to an employee or department.
- [ ] Track asset status: In Stock, Assigned, Under Repair or Retired.
- [ ] Search and filter assets.

**User and access management**
- [ ] Authenticate users.
- [ ] Apply role-based authorisation.
- [ ] Prevent employees from accessing other employees' private tickets.
- [ ] Validate all input on the server.
- [ ] Store passwords using a recognised password-hashing implementation; never store plain-text passwords.

**Dashboard**
- [ ] Display open, assigned and resolved ticket counts.
- [ ] Show tickets by priority and status.
- [ ] Show overdue tickets using a clearly documented rule.
- [ ] Allow filtering by date, category and technician.

### Suggested data model

```text
User
 ├── UserId
 ├── FullName
 ├── Email
 └── Role

Ticket
 ├── TicketId
 ├── Title
 ├── Description
 ├── Priority
 ├── Status
 ├── CreatedByUserId
 └── AssignedToUserId

TicketComment
 ├── CommentId
 ├── TicketId
 ├── UserId
 ├── Comment
 └── CreatedAt

Asset
 ├── AssetId
 ├── AssetTag
 ├── AssetType
 ├── SerialNumber
 ├── Status
 └── AssignedToUserId

TicketHistory
 ├── HistoryId
 ├── TicketId
 ├── ChangedByUserId
 ├── OldStatus
 ├── NewStatus
 └── ChangedAt
```

Treat this as a starting design. Refine relationships, constraints and indexes as you implement the database.

### Implementation phases

1. **Requirements and design:** Use cases, role permissions, ER diagram and API route plan.
2. **Database:** Create entities, relationships, migrations and sample seed data.
3. **Backend:** Implement ticket and asset operations with validation.
4. **Authentication:** Add login and role-based access control.
5. **Frontend:** Build responsive screens for employees, technicians and managers.
6. **Testing:** Test permissions, invalid inputs, status transitions and data integrity.
7. **Documentation:** Add screenshots, API examples, setup instructions and a demo workflow.

### Example API routes

| Method | Route | Purpose |
|---|---|---|
| POST | /api/tickets | Create a ticket |
| GET | /api/tickets | List tickets permitted to the user |
| GET | /api/tickets/{id} | View a ticket |
| PATCH | /api/tickets/{id}/status | Update ticket status |
| POST | /api/tickets/{id}/comments | Add a work note |
| GET | /api/assets | List assets |
| POST | /api/assets | Register an asset |
| PATCH | /api/assets/{id}/assign | Assign an asset |

### Testing requirements

- Employee cannot view another employee's restricted ticket.
- Technician cannot access administrator-only functions.
- Required fields cannot be empty.
- Invalid status changes are rejected.
- Ticket history is recorded when a status changes.
- Asset tags are unique.
- API errors return appropriate HTTP status codes.
- Database operations handle failures safely.

**Stretch goals:** Email notifications, file attachments with safe validation, SLA rules, exportable reports and audit logging.

**Done when:** A user can create a ticket, a technician can resolve it, the history is preserved, and access restrictions are verified by automated tests.

---

## Project 3 — Network Troubleshooting and Monitoring Toolkit

**Priority:** 3  
**Career relevance:** Desktop Support, Network Support, IT Operations  
**Technologies:** Python, PowerShell, TCP/IP, Windows networking, optional SQLite.

### Business scenario

A support technician needs a repeatable way to check whether devices and common network services are reachable. Build a small diagnostic toolkit that runs checks, records results and produces readable reports.

### Features

- [ ] Check whether a host responds to a ping test.
- [ ] Resolve a hostname using DNS.
- [ ] Check TCP connectivity to a specified host and port.
- [ ] Record response time where the underlying test supports it.
- [ ] Display local IP configuration.
- [ ] Record timestamped results.
- [ ] Save results to CSV or SQLite.
- [ ] Generate a human-readable diagnostic report.
- [ ] Handle unreachable hosts, invalid input and timeouts gracefully.

### Suggested menu

```text
NETWORK DIAGNOSTICS TOOL
========================
1. Check host connectivity
2. Resolve DNS name
3. Test TCP port
4. Show local IP configuration
5. Run full diagnostic
6. View previous results
7. Exit
```

### Build phases

1. Write a command-line version that accepts one hostname or IP.
2. Add input validation and clear error messages.
3. Add DNS lookup and TCP port testing.
4. Add timestamps and structured result records.
5. Save results to CSV or SQLite.
6. Add a summary report.
7. Write unit tests for parsing, validation and result formatting.

### Example report

```text
NETWORK DIAGNOSTIC REPORT
Generated: <timestamp>
Target: <host>

Ping test:       PASS / FAIL
DNS lookup:      PASS / FAIL
TCP port test:   PASS / FAIL
Elapsed time:    <duration>

Notes:
<observations and recommended next checks>
```

Do not label a host as completely healthy just because ping succeeds. ICMP may be blocked, and a successful ping does not prove that an application or service is working.

### Completion deliverables

- Source code and requirements file.
- Sample report generated from your own tests.
- Test cases for valid and invalid targets.
- Screenshots or terminal recordings.
- Explanation of ICMP, DNS and TCP port checks.
- Troubleshooting notes describing what each result does and does not prove.

**Stretch goals:** A small local dashboard, scheduled checks, alert thresholds and historical availability summaries.

---

## Project 4 — Windows IT Support Automation Toolkit

**Priority:** 4  
**Career relevance:** IT Support, Desktop Support, Systems Operations  
**Technologies:** PowerShell, Python, Windows Task Scheduler, CSV or JSON.

### Business scenario

Technicians repeatedly perform basic checks on Windows workstations. Create a collection of safe, reusable scripts that gather information and produce consistent reports.

### Script catalogue

| Script | Requirement |
|---|---|
| Get-SystemInventory.ps1 | Collect OS, hostname, manufacturer and memory information |
| Get-DiskHealth.ps1 | Report disk capacity and free space |
| Get-ServiceStatus.ps1 | Check selected Windows services |
| Get-NetworkSummary.ps1 | Collect IP, gateway and DNS information |
| Get-LocalUsers.ps1 | List local accounts without exposing sensitive data |
| Test-Connectivity.ps1 | Test configured hosts and ports |
| New-SupportReport.ps1 | Combine selected checks into a report |

### Engineering requirements

- [ ] Use descriptive names and comments.
- [ ] Validate parameters.
- [ ] Handle missing permissions and unavailable resources.
- [ ] Use structured output such as CSV or JSON.
- [ ] Include timestamps in reports.
- [ ] Provide a help section and usage examples.
- [ ] Avoid destructive actions by default.
- [ ] Log errors without writing passwords, tokens or other secrets.
- [ ] Test scripts in a disposable VM before using them elsewhere.

### Example usage

```powershell
# Example: inspect disk capacity
Get-Volume |
    Select-Object DriveLetter, FileSystemLabel, Size, SizeRemaining

# Example: inspect selected services
Get-Service -Name "Spooler","wuauserv" |
    Select-Object Name, Status, StartType

# Example: inspect network configuration
Get-NetIPConfiguration
```

### Completion deliverables

- A separate script for each task.
- A README for each script or a central script catalogue.
- Example output files using non-sensitive test data.
- Error-handling demonstrations.
- A short guide explaining how to run scripts safely.
- A test matrix showing operating conditions and expected results.

**Stretch goals:** Add a menu-driven launcher, scheduled reporting and a simple configuration file.

---

## Project 5 — Cybersecurity and Defensive Assessment Lab

**Priority:** 5  
**Career relevance:** IT Support, Security Operations foundations, Junior Cybersecurity  
**Technologies:** Windows, Kali Linux or another security-focused VM, Wireshark, Nmap, OWASP Juice Shop, system security tools.

### Safety boundary

Perform all testing only on systems you own or have explicit permission to assess. Keep intentionally vulnerable applications inside an isolated lab. Do not scan public IP addresses, employer networks or other people's devices without written authorisation.

### Business scenario

A small organisation wants a basic review of workstation configuration and a deliberately vulnerable training application. Your task is to identify weaknesses, explain the impact and recommend practical remediation.

### Learning objectives

- Understand confidentiality, integrity and availability.
- Explain authentication versus authorisation.
- Apply least privilege.
- Understand patching, host firewalls and secure configuration.
- Read basic network traffic in Wireshark.
- Identify exposed services in an authorised lab.
- Write clear findings with evidence and remediation steps.
- Understand the difference between a vulnerability, threat, likelihood and impact.

### Lab activities

**Activity 1 — Secure a Windows workstation**
- [ ] Review local users and group membership.
- [ ] Review firewall status and rules.
- [ ] Check update status.
- [ ] Review startup applications and services.
- [ ] Review account lockout and password policy settings.
- [ ] Document unnecessary privileges and recommend changes.

**Activity 2 — Inspect lab network traffic**
- [ ] Capture traffic generated by your own lab.
- [ ] Identify DNS queries and responses.
- [ ] Identify TCP connection setup.
- [ ] Compare expected and unexpected traffic.
- [ ] Explain what packet captures can reveal and what they cannot.

**Activity 3 — Assess a deliberately vulnerable training application**
- [ ] Deploy OWASP Juice Shop in an isolated environment.
- [ ] Read the application's training guidance.
- [ ] Complete beginner-level exercises within the lab.
- [ ] Record the issue, impact and safe remediation.
- [ ] Retest after applying or simulating the recommended fix.

### Finding template

```text
Finding ID:
Title:
Affected lab system:
Description:
Evidence:
Potential impact:
Severity and rationale:
Recommended remediation:
Retest result:
Date:
```

### Completion deliverables

- Lab diagram and isolation explanation.
- Workstation security checklist.
- Sanitised Wireshark screenshots.
- At least three documented training findings.
- Remediation recommendations.
- Retest evidence.
- A reflection on ethical boundaries and authorisation.

**Done when:** You can explain each finding in plain language, demonstrate it safely in the lab and show how the recommended mitigation changes the result.

---

## Project 6 — Banking Management REST API

**Priority:** 6  
**Career relevance:** Junior C#/.NET Developer, Backend Developer, Application Support  
**Technologies:** C#, ASP.NET Core Web API, Entity Framework Core, SQL Server, Swagger/OpenAPI, xUnit.

### Business scenario

Build a learning application that exposes banking-style operations through a REST API. Use fictional customers and synthetic data only. This is not a real banking or payment system.

### Functional requirements

- [ ] Register and retrieve fictional customers.
- [ ] Create accounts for customers.
- [ ] View account details and balances.
- [ ] Deposit funds.
- [ ] Withdraw funds subject to business rules.
- [ ] Transfer funds between accounts.
- [ ] Retrieve transaction history.
- [ ] Validate requests and return useful errors.
- [ ] Authenticate users and authorise protected operations.
- [ ] Record an audit trail for important operations.

### Suggested architecture

```text
API / Controllers
       |
Application Services
       |
Domain / Business Rules
       |
Data Access Layer
       |
Entity Framework Core
       |
SQL Server
```

Keep controllers thin. Put business rules in application or domain services rather than scattering them throughout endpoints.

### Important business rules

- Amounts must be greater than zero.
- An account cannot withdraw more than its available balance.
- A transfer must debit one account and credit the other as one atomic database operation.
- A failed transfer must not leave only one side applied.
- Accounts must be valid and permitted for the authenticated user.
- Monetary values must use an appropriate decimal type, not floating-point types.
- Transactions must be recorded consistently.

### Implementation phases

1. Define entities and business rules.
2. Design the database and relationships.
3. Implement account and customer endpoints.
4. Implement deposit and withdrawal services.
5. Implement atomic transfers using database transactions.
6. Add authentication and authorisation.
7. Add validation and consistent error responses.
8. Write unit and integration tests.
9. Document endpoints using Swagger/OpenAPI.

### Completion deliverables

- Architecture diagram.
- Database ER diagram.
- Source code with meaningful project structure.
- Swagger documentation and example requests.
- Unit and integration test results.
- Setup instructions and sample configuration.
- Screenshots of successful and rejected operations.
- Explanation of how transaction consistency is maintained.

**Stretch goals:** Refresh tokens, structured logging, Docker-based local development, CI workflow and API rate limiting.

---

# 5. Suggested development sequence

The sequence below builds foundations before introducing more complex work.

| Stage | Focus | Target outcome |
|---|---|---|
| 1 | Windows Server Lab | Understand domain-based administration |
| 2 | Service Desk System | Build a practical support workflow application |
| 3 | Network Toolkit | Automate repeatable diagnostics |
| 4 | Windows Automation | Reduce repetitive support tasks |
| 5 | Defensive Security Lab | Assess and document security configuration |
| 6 | Banking REST API | Demonstrate backend engineering |

### Suggested 16-week plan

This is a planning estimate, not a deadline. Extend a stage when the acceptance criteria are not met.

| Weeks | Work |
|---|---|
| 1–3 | Windows Server lab foundations and troubleshooting |
| 4–7 | Service Desk requirements, database, API and core UI |
| 8–9 | Network troubleshooting toolkit |
| 10–11 | Windows automation scripts |
| 12–13 | Defensive security lab and reports |
| 14–16 | Banking REST API foundations, operations and tests |

If you have fewer hours available, spread the plan over more weeks. Do not sacrifice testing or documentation to finish faster.

---

# 6. Definition of done: portfolio quality standard

A project is not complete just because it runs once on your machine.

Use this checklist before calling any project portfolio-ready:

### Functionality
- [ ] The main user or technical problem is clearly stated.
- [ ] The core features work.
- [ ] Normal and failure scenarios have been tested.
- [ ] Known limitations are documented.
- [ ] No real credentials, personal information or secrets are committed.

### Engineering quality
- [ ] Folder structure is understandable.
- [ ] Names are consistent and meaningful.
- [ ] Errors are handled intentionally.
- [ ] Configuration is not hard-coded when it should be external.
- [ ] Dependencies and prerequisites are listed.
- [ ] Tests cover important behaviour.
- [ ] Code and scripts have been reviewed for unsafe behaviour.

### Documentation
- [ ] README explains the problem and solution.
- [ ] Technologies and prerequisites are listed.
- [ ] Architecture or network diagram is included.
- [ ] Installation and run instructions work from a clean setup.
- [ ] Screenshots show the actual project.
- [ ] Sample output is included where useful.
- [ ] Troubleshooting and limitations are explained.
- [ ] Individual contributions are stated honestly.

### Recruiter demonstration
- [ ] I can demonstrate the project in five minutes.
- [ ] I can explain why I chose the technologies.
- [ ] I can explain one difficult problem I solved.
- [ ] I can explain what I would improve next.
- [ ] I can answer questions without relying on the README.

---

# 7. GitHub standards

## Recommended repository structure

Use a dedicated repository for each completed flagship project. This roadmap repository should remain the central index and learning tracker.

Example structure for the Windows Server lab:

```text
windows-server-active-directory-lab/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── addressing-plan.md
│   ├── installation-guide.md
│   └── troubleshooting/
├── diagrams/
│   └── lab-topology.png
├── powershell/
├── screenshots/
├── reports/
│   └── incident-template.md
└── .gitignore
```

Example structure for a .NET application:

```text
it-service-desk/
├── README.md
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   └── database-design.md
├── src/
│   ├── Api/
│   ├── Application/
│   ├── Domain/
│   └── Infrastructure/
├── tests/
│   ├── UnitTests/
│   └── IntegrationTests/
├── screenshots/
└── .gitignore
```

Adapt the structure to the actual project. Do not create empty folders merely to make a repository look sophisticated.

## Commit message examples

Use small commits that describe a real change:

```text
docs: add Windows lab architecture
feat: create domain user management service
fix: validate ticket status transitions
test: cover account transfer failure
chore: add local development configuration
```

Avoid vague messages such as `update`, `changes` or `final version`.

## README template for each project

Every flagship repository should answer these questions:

1. What problem does this project solve?
2. Who would use it?
3. What does it do?
4. Which technologies does it use?
5. How is it structured?
6. How do I install and run it?
7. How can I reproduce the demonstration?
8. What tests have been performed?
9. What problems did I encounter and solve?
10. What are the current limitations and next improvements?

---

# 8. Interview preparation

For each project, prepare a short explanation using this structure:

**Problem:** What was the real-world problem or scenario?

**Approach:** How did I investigate and plan the solution?

**Implementation:** What tools, commands, code or configuration did I use?

**Challenge:** What went wrong or required deeper investigation?

**Resolution:** How did I identify the cause and fix it?

**Result:** What can I demonstrate now?

### Example questions to practise

**Windows / IT Support**
- What happens when a Windows client joins a domain?
- Why must a domain client use the correct DNS server?
- How would you investigate a user who cannot access a shared folder?
- What is the difference between authentication and authorisation?
- How would you investigate a workstation with no network connectivity?

**Networking**
- Explain the roles of an IP address, subnet mask and default gateway.
- What is the difference between DNS and DHCP?
- What does a successful ping prove—and what does it not prove?
- How would you troubleshoot a hostname that does not resolve?

**Cybersecurity**
- What does least privilege mean?
- Why should unused services be disabled?
- What is the difference between a vulnerability and a threat?
- How do you ensure a security test is authorised?

**Software development**
- Why use dependency injection?
- What belongs in a controller versus a service?
- How do you validate input?
- Why should a money transfer use an atomic transaction?
- How do you test business rules?

---

# 9. Progress tracker

Update this section as work is completed. Do not tick an item until you have evidence in the relevant project repository.

## Project 1 — Windows Server Lab
- [ ] Prerequisites studied
- [ ] Virtual lab created
- [ ] Server configured
- [ ] Active Directory installed
- [ ] Users, groups and OUs created
- [ ] Client joined to domain
- [ ] DNS and DHCP exercises completed
- [ ] Group Policy tested
- [ ] Shared folders and permissions tested
- [ ] Five incident reports documented
- [ ] README, diagrams and screenshots published

## Project 2 — IT Service Desk
- [ ] Requirements written
- [ ] Use cases and role permissions designed
- [ ] ER diagram created
- [ ] Database implemented
- [ ] Ticket workflow implemented
- [ ] Asset management implemented
- [ ] Authentication and authorisation implemented
- [ ] Frontend completed
- [ ] Automated tests written
- [ ] Screenshots and API documentation published

## Project 3 — Network Toolkit
- [ ] Requirements written
- [ ] Ping test implemented
- [ ] DNS lookup implemented
- [ ] TCP port test implemented
- [ ] Input validation and timeouts handled
- [ ] Results saved
- [ ] Reports generated
- [ ] Tests and documentation published

## Project 4 — Automation Toolkit
- [ ] Script catalogue planned
- [ ] System inventory script completed
- [ ] Disk report script completed
- [ ] Service status script completed
- [ ] Network summary script completed
- [ ] Error handling implemented
- [ ] Sample outputs and usage guides published

## Project 5 — Defensive Security Lab
- [ ] Isolated lab prepared
- [ ] Workstation security review completed
- [ ] Network traffic inspection completed
- [ ] Training application deployed safely
- [ ] Findings documented
- [ ] Remediation and retesting documented
- [ ] Final report published

## Project 6 — Banking REST API
- [ ] Requirements and business rules written
- [ ] Architecture and ER diagram created
- [ ] Customer and account operations implemented
- [ ] Deposit and withdrawal implemented
- [ ] Atomic transfer implemented
- [ ] Authentication and authorisation implemented
- [ ] Unit and integration tests written
- [ ] Swagger documentation published
- [ ] Setup guide and demonstration published

---

# 10. Learning and reference resources

Use official documentation as the primary reference. Tutorials can help explain concepts, but verify commands and configuration against current documentation.

### Windows and systems administration
- [Microsoft Learn](https://learn.microsoft.com/)
- [Windows Server documentation](https://learn.microsoft.com/windows-server/)
- [PowerShell documentation](https://learn.microsoft.com/powershell/)

### Networking
- [Cisco Networking Academy](https://www.netacad.com/)
- [Microsoft networking documentation](https://learn.microsoft.com/windows-server/networking/)
- [Wireshark documentation](https://www.wireshark.org/docs/)

### Cybersecurity
- [OWASP](https://owasp.org/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

### C# and .NET
- [C# documentation](https://learn.microsoft.com/dotnet/csharp/)
- [ASP.NET Core documentation](https://learn.microsoft.com/aspnet/core/)
- [Entity Framework Core](https://learn.microsoft.com/ef/core/)
- [xUnit documentation](https://xunit.net/)

### Development workflow
- [Git documentation](https://git-scm.com/doc)
- [GitHub Skills](https://skills.github.com/)

---

# 11. Ground rules

1. **Build, don't just watch.** Every study session should lead to a practical result.
2. **Understand before copying.** Be able to explain every command and important code section.
3. **Use fictional data.** Never publish employer, customer, student or other people's private information.
4. **Protect secrets.** Never commit passwords, API keys, access tokens, private certificates or sensitive configuration.
5. **Stay authorised.** Security testing and network scanning must remain inside systems you own or are explicitly permitted to test.
6. **Document failures.** Troubleshooting is valuable evidence of practical ability.
7. **Be honest.** Clearly distinguish completed work, work in progress and planned features.
8. **Finish before expanding.** A small, tested and documented project is better than a large unfinished one.
9. **Show your own contribution.** For collaborative or forked work, state exactly what you designed, implemented, tested or documented.
10. **Keep improving.** Revisit older projects when you learn better practices.

---

## First milestone: Start the Windows Server Lab

Do not start all six projects at once. Begin with Project 1.

Your first task is to produce a one-page lab plan containing:

- The hypervisor you will use.
- The Windows Server and client versions you intend to use.
- Available RAM and disk space.
- The number of virtual machines.
- The isolated virtual network design.
- The purpose of the lab domain.
- A list of the first three things you want to learn.

Once that plan is ready, work through Project 1 milestone by milestone. Keep this repository as your roadmap and publish the actual implementation in a separate project repository.

**The goal is not to make GitHub look busy. The goal is to make your practical ability visible, testable and credible.**
