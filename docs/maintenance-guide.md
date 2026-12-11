# Automated Analytics Portfolio — Maintenance Guide

## 1. Maintenance Philosophy

Build once. Document once. Maintain centrally.

The objective is to maintain a reliable portfolio system
with minimal duplication, administrative effort,
and unnecessary technical complexity.

## 2. Single Source of Truth

The main profile repository is the authoritative source
for shared professional information.

| Information to Update | Repository | File |
| :--- | :--- | :--- |
| Professional introduction | MGC0918 | README.md |
| Education | MGC0918 | README.md |
| Technical skills | MGC0918 | README.md |
| Project titles | MGC0918 | README.md |
| Project descriptions | MGC0918 | README.md |
| Contact information | MGC0918 | README.md |
| Interactive gallery | MGC0918.github.io | README.md |
| Website branding | MGC0918.github.io | _config.yml |
| Automation configuration | MGC0918.github.io | .github/workflows/sync-portfolio.yml |
| Technical documentation | MGC0918.github.io | docs/ |

Do not manually maintain duplicate versions of
centrally governed information.

## 3. Important Locations

- [Main GitHub Profile](https://github.com/MGC0918)
- [Main Profile README](https://github.com/MGC0918/MGC0918/blob/master/README.md)
- [Live Portfolio Website](https://mgc0918.github.io/)
- [Website Repository](https://github.com/MGC0918/MGC0918.github.io)
- [Synchronization Workflow](https://github.com/MGC0918/MGC0918.github.io/actions/workflows/sync-portfolio.yml)
- [GitHub Pages Settings](https://github.com/MGC0918/MGC0918.github.io/settings/pages)

## 4. Standard Operating Procedure — Update Portfolio

### SOP 01: Update Shared Professional Information

1. Open the main profile README.
2. Edit the relevant information.
3. Preserve the synchronization markers.
4. Preview the Markdown.
5. Enter a descriptive commit message.
6. Commit the changes.
7. Wait for scheduled synchronization or run it manually.
8. Verify the live website.

### SOP 02: Update the Interactive Analytics Gallery

1. Open the website repository.
2. Edit the website README.
3. Locate the Interactive Analytics Gallery section.
4. Add or update the relevant visualization link.
5. Commit the changes.
6. Allow the automatic workflow to complete.
7. Verify the published visualization.

Do not edit synchronized sections in the website README.
Those sections are replaced during the website build.

### SOP 03: Manually Synchronize the Website

1. Open the website repository.
2. Select Actions.
3. Select Sync Portfolio.
4. Select Run workflow.
5. Confirm the master branch.
6. Run the workflow.
7. Wait for both sync and deploy jobs to succeed.
8. Refresh the live website.

## 5. Workflow Triggers

| Trigger | When It Runs |
| :--- | :--- |
| Manual | When Run workflow is selected |
| Scheduled | Daily at 12:30 UTC |
| Push | After changes to the website master branch |

Changes to the main profile do not directly trigger
the website workflow.

Scheduled execution or manual execution is required
to retrieve those changes.

## 6. Protected Synchronization Markers

The following markers must remain intact
in both README files:

    <!-- SYNC:INTRO:START -->
    <!-- SYNC:INTRO:END -->

    <!-- SYNC:PROJECTS:START -->
    <!-- SYNC:PROJECTS:END -->

    <!-- SYNC:CONTACT:START -->
    <!-- SYNC:CONTACT:END -->

Each marker must appear exactly once.

START markers must appear before their corresponding
END markers.

Website-specific content must remain outside
the synchronized sections.

## 7. Workflow Status Reference

| Status | Meaning | Action |
| :--- | :--- | :--- |
| Green checkmark | Successful execution | Verify website |
| Yellow circle | Queued or running | Wait |
| Red cross | Failed execution | Inspect logs |
| Warning | Potential maintenance issue | Review details |
| Skipped | Step or job did not execute | Check dependencies |

## 8. Troubleshooting Guide

| Problem | Possible Cause | Recommended Action |
| :--- | :--- | :--- |
| Website shows outdated information | Synchronization has not run | Run workflow manually |
| Website does not refresh | Browser cache | Press Ctrl + F5 |
| Invalid markers error | Missing or duplicated markers | Inspect both README files |
| Incorrect marker order | START and END markers misplaced | Correct marker placement |
| Retrieval failure | Source file unavailable | Verify repository and file location |
| Build failure | Website configuration issue | Inspect Jekyll build logs |
| Deployment failure | Permissions or Pages configuration | Inspect deploy logs and settings |
| Node.js warning | Aging workflow dependency | Review supported action versions |
| Scheduled workflow stops | Inactivity or disabled workflow | Inspect Actions settings |

## 9. How to Inspect Workflow Logs

1. Open the Actions tab.
2. Select the relevant workflow run.
3. Select the sync or deploy job.
4. Expand the relevant execution step.
5. Read the error or warning message.
6. Identify the affected component.
7. Make the smallest necessary correction.
8. Test again.

Expected synchronization messages:

    Successfully synchronized: INTRO
    Successfully synchronized: PROJECTS
    Successfully synchronized: CONTACT

Expected deployment result:

    sync: Success
    deploy: Success

## 10. Preventive Maintenance Schedule

| Frequency | Maintenance Activity |
| :--- | :--- |
| After portfolio updates | Verify synchronization and website |
| Monthly | Review workflow execution history |
| Monthly | Check portfolio links |
| Quarterly | Review workflow dependencies |
| Quarterly | Review project descriptions and progress |
| Quarterly | Review security permissions |
| Quarterly | Verify local repository backups |
| Annually | Review overall portfolio architecture |

Maintenance should be performed when necessary.
Avoid modifying working infrastructure without
a clear reason.

## 11. Security Maintenance

- Maintain the principle of least privilege.
- Avoid unnecessary repository write permissions.
- Do not publish passwords, API keys or access tokens.
- Do not publish confidential or identifiable patient data.
- Review dataset licenses before publication.
- Review academic materials before public release.
- Maintain HTTPS protection.
- Review workflow dependencies periodically.

## 12. Recovery Procedure

If an update introduces an error:

1. Identify the affected repository.
2. Review recent commit history.
3. Identify the last known working version.
4. Inspect the differences between versions.
5. Revert or correct the problematic change.
6. Run the synchronization workflow.
7. Verify the restored website.

Avoid deleting repositories or rewriting Git history
as an initial troubleshooting measure.

## 13. Known Maintenance Items

| Item | Status |
| :--- | :--- |
| Node.js dependency warnings | Pending review |
| First scheduled daily execution | Awaiting verification |
| Local repository backup verification | Pending |
| Project completion claims | Pending review |
| Dataset publication permissions | Review before publishing |

## 14. Maintenance Rules

- Maintain shared information in one authoritative location.
- Preserve synchronization markers.
- Use the existing deployment workflow.
- Document significant technical changes.
- Test changes before considering them complete.
- Keep project-specific information in its own repository.
- Avoid unnecessary infrastructure duplication.

## 15. Related Documentation

- [System Architecture](architecture.md)
- [Implementation Log](implementation-log.md)

## 16. Guiding Principle

Build once. Document once. Maintain centrally.
