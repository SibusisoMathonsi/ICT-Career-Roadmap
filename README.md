# ICT Career Roadmap & Practical Portfolio

> **A hands-on development handbook for building job-ready skills in IT Support, Systems Administration, Networking, Cybersecurity, IT Automation, Cloud Administration and IT Operations.**

This repository is the master plan for a practical ICT portfolio. It is designed to be followed project by project. Each project should produce working technical evidence—not just notes or copied tutorials—that can be demonstrated to recruiters and discussed in interviews.

**Primary career direction:** IT Support / Service Desk / Desktop Support / Junior Systems & Network Support  
**Supporting capabilities:** Cybersecurity fundamentals, scripting and automation, application support, cloud services and IT operations  
**Approach:** Learn → Plan → Build → Test → Troubleshoot → Document → Publish

---

## Table of contents

- [1. Career objective](#1-career-objective)
- [2. How to use this roadmap](#2-how-to-use-this-roadmap)
- [3. Skills map](#3-skills-map)
- [4. Project portfolio](#4-project-portfolio)
  - [Project 1 — Windows Server and Active Directory Lab](#project-1--windows-server-and-active-directory-administration-lab)
  - [Project 2 — IT Service Management and Asset Lifecycle Lab](#project-2--it-service-management-and-asset-lifecycle-lab)
  - [Project 3 — Network Troubleshooting and Monitoring Toolkit](#project-3--network-troubleshooting-and-monitoring-toolkit)
  - [Project 4 — Windows IT Support Automation Toolkit](#project-4--windows-it-support-automation-toolkit)
  - [Project 5 — Cybersecurity and Defensive Assessment Lab](#project-5--cybersecurity-and-defensive-assessment-lab)
  - [Project 6 — Backup, Recovery and Disaster Recovery Lab](#project-6--backup-recovery-and-disaster-recovery-lab)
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

The portfolio should demonstrate that I can:

1. Diagnose and resolve common workstation, user-account, application and connectivity problems.
2. Explain core networking concepts and use diagnostic tools methodically.
3. Perform foundational Windows administration tasks in a safe lab.
4. Automate repetitive support tasks using PowerShell and Python.
5. Apply security fundamentals and document risks and remediation.
6. Manage IT assets, service requests, changes and operational documentation using established IT service practices.
7. Plan and test backup, recovery and disaster recovery procedures.
8. Communicate technical work clearly to technical and non-technical people.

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
| IT service management | Incident, request, problem, change and asset management; prioritisation; SLAs | Service workflows, ticket records, asset register and knowledge articles |
| Cloud and endpoint administration | Microsoft 365 concepts, identity, device management, access policies and endpoint security | Configuration notes, access reviews and endpoint administration evidence |
| Backup and continuity | Backup types, retention, restore testing, recovery objectives and documentation | Backup plan, restore evidence and disaster recovery runbook |
| Professional practice | Documentation, communication, prioritisation, version control | READMEs, change logs, issue records and project notes |

### Foundational topics to review

- Computer components, peripherals, storage and common hardware faults.
- Windows installation, updates, drivers, Device Manager and Event Viewer.
- Filesystems, local accounts, permissions and services.
- IPv4 addressing, subnet masks, default gateways and DNS.
- DHCP leases, name resolution and basic routing.
- Command-line use in Command Prompt and PowerShell.
- IT service management concepts: incident, service request, problem, change, asset and configuration management.
- Backup concepts: full, incremental and differential backups; retention; recovery point and recovery time objectives.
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

## Project 2 — IT Service Management and Asset Lifecycle Lab

**Priority:** 2  
**Career relevance:** IT Support, Service Desk, Desktop Support, IT Operations  
**Technologies:** GLPI or another established service desk platform, a spreadsheet or CSV asset register, ITIL 4 concepts, Windows administration, documentation.

### Business scenario

A growing organisation receives incidents and service requests through calls, email and walk-ins. Technicians have no consistent way to prioritise work, track ownership, manage IT equipment or record resolutions. Configure and operate a service management environment using an established platform rather than building a ticketing application.

### Learning objectives

- Distinguish incidents, service requests, problems and changes.
- Record, categorise, prioritise and assign tickets.
- Understand impact, urgency and priority.
- Track response and resolution targets.
- Maintain an accurate hardware and software asset register.
- Document troubleshooting and resolutions in a knowledge base.
- Escalate incidents and communicate progress professionally.
- Review ticket trends and identify recurring problems.

### Suggested service workflow

```text
User reports an issue
        |
Log and categorise ticket
        |
Assess impact and urgency
        |
Set priority and assign owner
        |
Investigate and communicate
        |
Resolve and verify with user
        |
Document solution and close
```

### Implementation milestones

**Milestone 1 — Choose and prepare the platform**
- [ ] Review GLPI and select a suitable version or hosted evaluation environment.
- [ ] Read the platform's installation and security documentation.
- [ ] Deploy it locally or in a safe test environment.
- [ ] Configure fictional departments, locations and technician accounts.
- [ ] Take a backup or snapshot before major changes.

**Milestone 2 — Design the service desk**
- [ ] Define ticket categories such as hardware, software, access, email and connectivity.
- [ ] Define priority rules using impact and urgency.
- [ ] Define ticket statuses and escalation rules.
- [ ] Create sample users and technician roles.
- [ ] Configure notifications where supported.

**Milestone 3 — Practise incident management**
- [ ] Log at least 15 fictional incidents.
- [ ] Categorise and prioritise each incident consistently.
- [ ] Assign incidents to the appropriate support queue or technician.
- [ ] Add investigation notes and user communications.
- [ ] Resolve and close tickets only after recording the outcome.
- [ ] Escalate a selection of incidents and explain why.

**Milestone 4 — Practise service requests and knowledge management**
- [ ] Create request workflows for account access, software installation and equipment requests.
- [ ] Write at least five knowledge-base articles.
- [ ] Include symptoms, diagnostic steps, resolution and escalation conditions.
- [ ] Link relevant articles to example tickets.

**Milestone 5 — Asset lifecycle management**
- [ ] Create an asset register for fictional laptops, desktops, monitors and peripherals.
- [ ] Record asset tag, serial number, model, assigned user, location and status.
- [ ] Track procurement, assignment, repair, return and retirement.
- [ ] Record warranty and support dates where relevant.
- [ ] Document how assets are securely wiped or disposed of at end of life.

**Milestone 6 — Service review**
- [ ] Review open, overdue and resolved tickets.
- [ ] Calculate a simple first-response and resolution-time summary from the service desk platform.
- [ ] Identify recurring incidents that may indicate an underlying problem.
- [ ] Recommend at least three service improvements.
- [ ] Prepare a short monthly service review.

### Example incident scenarios

| Scenario | What to record | Skills demonstrated |
|---|---|---|
| Employee cannot connect to Wi-Fi | Device, location, error, checks and resolution | Structured troubleshooting |
| User is locked out | Identity verification process, account status and action | Account support and procedure |
| Printer is unavailable | Queue, connectivity, service and test page results | Desktop support |
| Laptop is running slowly | Symptoms, resource checks and findings | Workstation diagnostics |
| New employee needs access | Approval, access required and completion | Service request fulfilment |

### Priority example

Use a documented matrix rather than assigning priority based on who complains loudest.

| Impact / Urgency | Low urgency | Medium urgency | High urgency |
|---|---|---|---|
| Low impact | Low | Low | Medium |
| Medium impact | Low | Medium | High |
| High impact | Medium | High | Critical |

Adapt the matrix to the fictional organisation and explain your choices.

### Completion deliverables

- Service desk platform setup guide and screenshots.
- Ticket categorisation and priority matrix.
- At least 15 completed fictional incident records.
- Five knowledge-base articles.
- Asset register with at least 20 fictional assets.
- Incident escalation examples.
- Monthly service review with improvement recommendations.
- Reflection on how consistent ticket handling improves support quality.

**Done when:** You can demonstrate the lifecycle of an incident from logging to closure, explain your prioritisation, locate an asset's history and show how a knowledge article supports resolution.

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

## Project 6 — Backup, Recovery and Disaster Recovery Lab

**Priority:** 6  
**Career relevance:** IT Support, Systems Administration, IT Operations, Business Continuity  
**Technologies:** Windows Backup or another reputable backup utility, Windows client/server VMs, external or virtual storage, PowerShell, documentation.

### Business scenario

A small organisation must protect business files and restore service after accidental deletion, device failure or a major outage. Design and test a small backup and recovery plan in a lab using fictional data.

### Learning objectives

- Explain the difference between backup, synchronisation, replication and archiving.
- Compare full, incremental and differential backups.
- Define a retention policy.
- Understand Recovery Point Objective (RPO) and Recovery Time Objective (RTO).
- Apply the 3-2-1 backup principle.
- Restore individual files and a complete test workload.
- Verify backup integrity and document recovery results.
- Create a practical disaster recovery runbook.

### Lab design

```text
       Test workstation / server
                 |
          Protected data
                 |
          Backup process
                 |
       +---------+----------+
       |                    |
  Backup location A    Backup location B
  (separate disk)      (separate location
                        or offline copy)

       Restore into an isolated test location
                 |
          Verify recovered files
```

Use only synthetic files and test systems. A second virtual disk can be used for initial practice, but it is not a substitute for an independently stored backup in a real environment.

### Implementation milestones

**Milestone 1 — Define the recovery requirements**
- [ ] Create a fictional organisation and identify its critical data.
- [ ] Classify data by importance.
- [ ] Define an RPO and RTO for each data category.
- [ ] Choose backup frequency and retention periods.
- [ ] Document the risks and assumptions.

**Milestone 2 — Prepare the backup environment**
- [ ] Create a test workstation or server VM.
- [ ] Generate sample documents and folders.
- [ ] Prepare a separate backup destination.
- [ ] Configure access permissions for backup storage.
- [ ] Record the initial state and take a VM snapshot.

**Milestone 3 — Configure backups**
- [ ] Perform an initial full backup.
- [ ] Configure a recurring backup schedule.
- [ ] Apply a retention policy.
- [ ] Keep a second copy in a separate location or offline medium where possible.
- [ ] Record job status, timestamps and failures.

**Milestone 4 — Test restoration**
- [ ] Delete a sample file and restore it.
- [ ] Restore a folder to an alternate location.
- [ ] Simulate a damaged or unavailable source VM.
- [ ] Recover the test workload using your documented process.
- [ ] Verify file contents and permissions.
- [ ] Record actual recovery time and compare it with the target RTO.

**Milestone 5 — Disaster recovery exercise**
- [ ] Write a step-by-step recovery runbook.
- [ ] Define roles and communication responsibilities.
- [ ] Document recovery order for critical services.
- [ ] Perform a tabletop exercise for a server outage.
- [ ] Record gaps, lessons and corrective actions.
- [ ] Update the plan after testing.

### Test scenarios

| Scenario | Expected evidence |
|---|---|
| User deletes an important file | File restored and verified |
| Backup job fails | Failure detected, logged and investigated |
| Backup destination unavailable | Alert or documented detection and recovery action |
| Server VM is unavailable | Recovery steps and measured restoration time |
| Restored file is incomplete or corrupt | Integrity check identifies the problem |

### Completion deliverables

- Backup policy and data classification.
- RPO/RTO table with reasons.
- Backup architecture diagram.
- Screenshots or logs of successful and failed backup jobs.
- File and folder restore evidence.
- Disaster recovery runbook.
- Recovery test report including actual recovery times.
- Lessons learned and proposed improvements.

**Done when:** You can explain what is protected, how often it is protected, how long backups are retained, and demonstrate a successful restore—not merely show that a backup job completed.

---

# 5. Suggested development sequence

The sequence below builds foundations before introducing more complex work.

| Stage | Focus | Target outcome |
|---|---|---|
| 1 | Windows Server Lab | Understand domain-based administration |
| 2 | IT Service Management Lab | Operate incident, request and asset-management workflows |
| 3 | Network Toolkit | Automate repeatable diagnostics |
| 4 | Windows Automation | Reduce repetitive support tasks |
| 5 | Defensive Security Lab | Assess and document security configuration |
| 6 | Backup and Recovery Lab | Demonstrate backup planning and tested recovery |

### Suggested 16-week plan

This is a planning estimate, not a deadline. Extend a stage when the acceptance criteria are not met.

| Weeks | Work |
|---|---|
| 1–3 | Windows Server lab foundations and troubleshooting |
| 4–7 | Service desk platform, incident workflows and asset register |
| 8–9 | Network troubleshooting toolkit |
| 10–11 | Windows automation scripts |
| 12–13 | Defensive security lab and reports |
| 14–16 | Backup strategy, restore testing and disaster recovery exercise |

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

Example structure for an IT service management portfolio:

```text
it-service-management-lab/
├── README.md
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   └── database-design.md
├── service-workflows/
├── asset-register/
├── knowledge-base/
├── incident-reports/
├── screenshots/
└── .gitignore
```

Adapt the structure to the actual project. Do not create empty folders merely to make a repository look sophisticated.

## Commit message examples

Use small commits that describe a real change:

```text
docs: add Windows lab architecture
docs: document incident priority matrix
ops: add asset lifecycle procedure
fix: clarify DNS troubleshooting steps
test: verify file restoration procedure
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

**IT service management**
- What is the difference between an incident and a service request?
- How do impact and urgency determine priority?
- What information belongs in a useful incident record?
- When should an incident be escalated?
- Why is an accurate asset register important?

**Backup and recovery**
- What is the difference between a full and incremental backup?
- What do RPO and RTO mean?
- Why should a restore be tested regularly?
- What does the 3-2-1 backup principle recommend?
- What should a disaster recovery runbook contain?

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

## Project 2 — IT Service Management Lab
- [ ] Service desk platform selected and configured
- [ ] Ticket categories and priority matrix documented
- [ ] Fifteen fictional incidents recorded and resolved
- [ ] Service request workflows practised
- [ ] Five knowledge-base articles written
- [ ] Twenty fictional assets registered
- [ ] Escalation examples documented
- [ ] Monthly service review completed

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

## Project 6 — Backup and Recovery Lab
- [ ] Data classification and recovery requirements written
- [ ] RPO and RTO targets defined
- [ ] Backup environment prepared
- [ ] Full and recurring backups configured
- [ ] Retention policy documented
- [ ] File and folder restores tested
- [ ] Recovery time measured
- [ ] Disaster recovery runbook written
- [ ] Recovery exercise and final report published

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

### IT service management
- [ITIL](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1)
- [GLPI documentation](https://glpi-user-documentation.readthedocs.io/)

### Backup and recovery
- [Microsoft Windows Server backup documentation](https://learn.microsoft.com/windows-server/administration/windows-commands/windows-server-backup)
- [Microsoft Learn](https://learn.microsoft.com/)

### Technical workflow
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
