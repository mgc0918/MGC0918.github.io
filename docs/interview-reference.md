# Automated Analytics Portfolio — Technical Interview Reference

## 1. Project Overview

Project: Automated Analytics Portfolio Management System

Objective: Establish a centralized, automated and maintainable
professional analytics portfolio.

Guiding Principle:

Build once. Document once. Maintain centrally.

## 2. Project Summary — STAR Method

### Situation

Professional portfolio information was duplicated across
a GitHub profile and an interactive analytics website.

This created inconsistent information and repetitive
maintenance requirements.

### Task

Establish a centralized information management system
that reduces duplication while preserving independent
website content.

### Action

- Established a Single Source of Truth.
- Standardized project titles and descriptions.
- Configured GitHub Actions.
- Implemented marker-based Python synchronization.
- Configured automated website deployment.
- Applied restricted security permissions.
- Conducted incremental testing.
- Inspected workflow execution logs.
- Documented architecture and maintenance procedures.

### Result

Established a functioning automated portfolio
publishing system with centralized information
management and reduced manual maintenance.

The implementation was completed through AI-assisted
development, guided configuration and practical testing.

## 3. Technical Terminology

| Term | Definition | Application in This Project |
| :--- | :--- | :--- |
| SSOT | Single Source of Truth | Main profile README |
| Repository | Storage location for version-controlled files | Profile, website and analytics projects |
| Git | Distributed version control system | Tracks file changes |
| GitHub | Platform for hosting Git repositories | Portfolio infrastructure |
| Commit | Recorded snapshot of changes | Documents portfolio updates |
| Branch | Independent line of development | Master branch |
| Markdown | Lightweight document formatting language | README and documentation |
| YAML | Human-readable configuration format | Workflow configuration |
| Python | General-purpose programming language | Content synchronization |
| Workflow | Automated process containing jobs and steps | Sync Portfolio |
| Trigger | Event that initiates a workflow | Manual, scheduled or push |
| Runner | Environment that executes workflow instructions | Ubuntu runner |
| Job | Group of workflow steps | Sync and deploy |
| Artifact | Packaged output from a workflow | Generated website |
| Jekyll | Static website generator | Converts Markdown into website pages |
| Deployment | Publishing an application or website | GitHub Pages |
| CI/CD | Continuous integration and delivery or deployment | Automated build and publishing |
| Least Privilege | Grant only necessary permissions | Restricted workflow access |
| HTTPS | Encrypted web communication | Secure website access |
| Cron | Schedule expression | Daily synchronization |
| Data Lineage | Information origin and movement | Main README to live website |
| Data Governance | Management and control of information | Centralized content ownership |
| Data Consistency | Agreement between information sources | Matching portfolio content |
| Idempotency | Repeated execution produces the same intended state | Repeated content synchronization |

## 4. Interview Questions and Answers

### Q1. What business problem were you solving?

Duplicate portfolio information required repetitive
manual updates and created opportunities for
inconsistent information.

The objective was to centralize information and
automate its distribution.

### Q2. What is a Single Source of Truth?

A Single Source of Truth is a designated authoritative
source for specific information.

The main profile README is the authoritative source
for shared professional portfolio information.

### Q3. Why did you use two repositories?

The repositories have different responsibilities.

The main profile manages shared professional information.

The website repository manages interactive analytics
content, automation and website deployment.

This provides separation of responsibilities.

### Q4. How does the synchronization work?

GitHub Actions retrieves the main profile README.

A Python script identifies three sections using
predefined HTML comment markers:

- INTRO
- PROJECTS
- CONTACT

The script replaces corresponding sections in the
temporary website README while preserving independent
website content.

### Q5. Why did you use Python?

Python provides straightforward file handling,
text processing and validation capabilities.

It allows selective content synchronization without
overwriting the entire website README.

### Q6. What is YAML?

YAML is a human-readable configuration format.

In this project, YAML defines workflow triggers,
permissions, jobs, execution steps and deployment.

### Q7. What is GitHub Actions?

GitHub Actions is an automation platform integrated
with GitHub repositories.

It executes predefined workflows in response to
configured events.

### Q8. How is the website deployed?

The workflow synchronizes the content and uses Jekyll
to generate the static website.

The generated website is packaged as an artifact
and published through GitHub Pages.

### Q9. What security controls did you implement?

The workflow uses restricted permissions:

- Repository contents: read
- Pages deployment: write
- Identity token: write

No personal access token is required.

HTTPS is enabled for the website.

The design follows the principle of least privilege.

### Q10. How did you test the implementation?

Testing was performed incrementally:

1. Source file retrieval.
2. Synchronization marker validation.
3. Content synchronization.
4. Automatic workflow triggering.
5. Website building.
6. Artifact generation.
7. Website deployment.
8. Visual verification.

Execution logs were inspected to confirm successful
processing.

### Q11. How would you troubleshoot a failed workflow?

Identify the failed workflow run.

Determine whether the failure occurred during
retrieval, synchronization, building or deployment.

Inspect the relevant execution logs.

Correct the smallest affected component and test again.

### Q12. Why is synchronization not instantaneous?

The main profile and website are separate repositories.

The website retrieves shared information during
scheduled or manually triggered workflow execution.

The daily schedule balances maintenance requirements
with implementation simplicity.

### Q13. What are the limitations of your system?

- Synchronization is not instantaneous.
- Scheduled execution may be delayed or disabled.
- Workflow dependencies require maintenance.
- Synchronization markers must remain valid.
- Public hosting requires careful information review.
- Website README content in the repository is not
  permanently rewritten by the workflow.

### Q14. What would you improve in the future?

- Automated failure notifications.
- Dependency maintenance.
- Additional content validation.
- Improved monitoring.
- Standardized project publication procedures.
- Automated testing of portfolio links.

### Q15. Did you develop the system independently?

The implementation was AI-assisted.

I participated in defining the requirements,
configuring repositories, implementing the workflow,
reviewing permissions, executing tests, inspecting
results and documenting the system.

I am continuing to develop my independent
understanding of the underlying technologies.

## 5. Understanding the Workflow

| Component | Question It Answers |
| :--- | :--- |
| on | When should the workflow run? |
| permissions | What is the workflow allowed to do? |
| concurrency | How are overlapping runs controlled? |
| jobs | What groups of work must be completed? |
| runs-on | Where will the job execute? |
| steps | What instructions must be executed? |
| uses | Which reusable action should be called? |
| run | Which commands should be executed? |
| with | What inputs does an action require? |
| needs | Which job must finish first? |
| environment | Where will the application be deployed? |

## 6. Understanding the Python Script

| Code | Purpose |
| :--- | :--- |
| from pathlib import Path | Import file-handling functionality |
| Path() | Identify a file location |
| read_text() | Read file contents |
| sections = [...] | Define synchronized sections |
| for | Repeat instructions |
| f-string | Insert variable values into text |
| count() | Count marker occurrences |
| index() | Locate marker positions |
| if | Evaluate a condition |
| raise ValueError | Stop execution when validation fails |
| split() | Separate text into sections |
| write_text() | Write updated content |
| print() | Display execution messages |

## 7. Professional Competency Mapping

| Discipline | Applied Competency |
| :--- | :--- |
| Business Analytics | Operational problem identification |
| Data Governance | Centralized information management |
| Cybersecurity | Least privilege and controlled access |
| Project Management | Incremental implementation and testing |
| Information Systems | System architecture |
| Software Development | Version control and scripting |
| DevOps | Automated build and deployment |
| Quality Assurance | Validation and troubleshooting |
| Technical Communication | System documentation |

## 8. Thirty-Second Interview Explanation

I identified a maintenance problem involving duplicated
information across my GitHub profile and analytics website.

Using AI-assisted development, I implemented a centralized
portfolio management system with GitHub Actions and Python.

The system synchronizes selected content, preserves
website-specific analytics information and automatically
builds and deploys the website.

I configured restricted permissions, performed incremental
testing and documented the architecture and maintenance
procedures.

## 9. Learning and Development Checklist

- [ ] Explain Git versus GitHub independently.
- [ ] Explain repositories, branches and commits.
- [ ] Explain the Single Source of Truth concept.
- [ ] Explain each workflow trigger.
- [ ] Read and interpret the YAML workflow.
- [ ] Explain the Python synchronization script.
- [ ] Explain workflow permissions.
- [ ] Interpret execution logs independently.
- [ ] Explain website artifacts and deployment.
- [ ] Troubleshoot a simple workflow failure.
- [ ] Explain the complete architecture without notes.

These items represent continued learning objectives,
not claims of independent technical mastery.

## 10. Related Documentation

- [System Architecture](architecture.md)
- [Implementation Log](implementation-log.md)
- [Maintenance Guide](maintenance-guide.md)

## 11. Essential Concepts to Remember

Centralize
Automate
Secure
Test
Deploy
Maintain

Build once. Document once. Maintain centrally.
