# Automated Analytics Portfolio — System Architecture

## 1. Overview

The Automated Analytics Portfolio is a centralized system
designed to showcase data analytics, data science, business
intelligence, and cybersecurity projects while reducing
duplicate information and manual maintenance.

### Guiding Principle

Build once. Document once. Maintain centrally.

## 2. Business Problem

Maintaining professional information across multiple platforms
creates several challenges:

- Duplicate information
- Inconsistent project descriptions
- Repetitive manual updates
- Increased maintenance requirements
- Potential version inconsistencies
- Unnecessary administrative workload

## 3. Project Objectives

- Establish a Single Source of Truth (SSOT).
- Automate synchronization of shared portfolio information.
- Preserve website-specific analytics visualizations.
- Minimize ongoing administrative work.
- Apply appropriate security permissions.
- Maintain a sustainable portfolio infrastructure.
- Support future analytics projects and professional development.

## 4. System Components

| Component | Technology | Responsibility |
| :--- | :--- | :--- |
| Master Portfolio | GitHub README | Authoritative source of shared information |
| Portfolio Website | GitHub Pages | Public-facing analytics gallery |
| Automation Engine | GitHub Actions | Workflow execution |
| Configuration | YAML | Workflow instructions and triggers |
| Synchronization | Python | Content extraction and replacement |
| Website Generator | Jekyll | Markdown-to-website conversion |
| Version Control | Git | Change tracking and history |
| Security | GitHub Permissions | Controlled repository and deployment access |

## 5. Repository Architecture

### Main Profile Repository

Repository: MGC0918/MGC0918

Responsibilities:

- Professional introduction
- Education and credentials
- Technical skills
- Flagship project descriptions
- Project repository links
- Professional contact information

This repository serves as the Single Source of Truth
for synchronized portfolio content.

### Website Repository

Repository: MGC0918/MGC0918.github.io

Responsibilities:

- Public portfolio website
- Interactive analytics gallery
- Website-specific content
- Synchronization workflow
- Website deployment
- Technical documentation

### Analytics Project Repositories

Individual repositories contain project-specific source code,
datasets where permitted, analytical methodology,
visualizations, and documentation.

Current flagship project repositories:

- healthcare-operations-readmission-risk-engine
- customer-segmentation-analytics
- security-anomaly-analytics

The analytics-project-template repository supports
standardized project organization.

## 6. System Architecture Diagram

    MAIN PROFILE REPOSITORY
    Single Source of Truth
              |
              v
    Retrieve Master README
              |
              v
    Python Synchronization
              |
              v
    Website README Template
    + Independent Gallery Content
              |
              v
    Jekyll Website Build
              |
              v
    Deployment Artifact
              |
              v
    GitHub Pages Deployment
              |
              v
    LIVE PORTFOLIO WEBSITE

## 7. Content Governance

| Information | Authoritative Source |
| :--- | :--- |
| Introduction | Main profile README |
| Education | Main profile README |
| Technical skills | Main profile README |
| Project titles | Main profile README |
| Project descriptions | Main profile README |
| Contact information | Main profile README |
| Interactive analytics gallery | Website repository |
| Technical documentation | Website repository |
| Project source code | Individual project repositories |

Shared information is maintained centrally.
Website-specific information remains independently managed.

## 8. Synchronization Mechanism

The Python synchronization script identifies content
using predefined HTML comment markers.

The three synchronized sections are:

- INTRO
- PROJECTS
- CONTACT

Each section contains a START and END marker.

The workflow validates that each required marker exists
exactly once and appears in the correct order.

Content between the markers is retrieved from the
master README and inserted into the temporary website
README during workflow execution.

Content outside these markers is preserved.

## 9. Workflow Triggers

| Trigger | Purpose |
| :--- | :--- |
| Manual | Publish an update when required |
| Scheduled | Synchronize daily at 12:30 UTC |
| Push | Build and deploy after website repository changes |

The daily schedule reduces the need for manual maintenance.

Changes to the main profile repository are not propagated
instantaneously. They require a scheduled or manual
synchronization run.

## 10. Security Architecture

The workflow applies restricted permissions:

| Permission | Access | Purpose |
| :--- | :--- | :--- |
| contents | read | Retrieve repository content |
| pages | write | Publish the website |
| id-token | write | Authenticate deployment |

Security considerations:

- Principle of least privilege
- No personal access token required
- No unnecessary repository write permissions
- HTTPS-enabled website
- Public repositories must not contain confidential data
- Controlled deployment through GitHub Actions

## 11. Testing and Validation

Implementation was tested incrementally.

| Test | Result |
| :--- | :--- |
| Master README retrieval | Passed |
| Synchronization marker validation | Passed |
| Introduction synchronization | Passed |
| Project synchronization | Passed |
| Contact synchronization | Passed |
| Automatic push trigger | Passed |
| Website build | Passed |
| Deployment artifact generation | Passed |
| GitHub Pages deployment | Passed |
| Live website visual verification | Passed |

## 12. Known Limitations

- Scheduled synchronization is not instantaneous.
- Scheduled execution may be delayed.
- GitHub may disable scheduled workflows after prolonged
  repository inactivity.
- Workflow dependencies require periodic maintenance.
- Node.js deprecation warnings require future review.
- The repository's stored website README is not permanently
  rewritten by the synchronization workflow.
- Public hosting requires careful review of published data.
- Daily scheduled execution has not yet been independently
  verified.

## 13. Future Enhancements

- Interactive Excel dashboards
- Tableau visualizations
- Power BI reports
- Python visualizations
- Streamlit applications
- Automated failure notifications
- Improved dependency maintenance
- Standardized analytics project documentation

## 14. Applied Professional Competencies

- Systems architecture
- Data governance
- Information management
- Process automation
- Configuration management
- Version control
- Security permissions
- CI/CD fundamentals
- Quality assurance
- Technical troubleshooting
- Technical documentation
- Continuous improvement

## 15. Implementation Approach

The system was implemented through AI-assisted development,
guided configuration, incremental testing, execution log
inspection, and visual validation.

The architecture prioritizes simplicity, maintainability,
centralized information management, and minimal duplication.

## 16. Architecture Summary

Centralize → Automate → Secure → Test → Deploy → Maintain

Build once. Document once. Maintain centrally.
