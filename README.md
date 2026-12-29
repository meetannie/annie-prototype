# Annie UI Prototype (v6.3)

Static hosting for the Annie v6.3 interactive design prototype.

- **Clean design reference (use in Linear issues and engineering/design docs):**
  https://meetannie.github.io/annie-prototype/#overview
- **Annotated edition (includes v6.3 change pins, fix-list drawer, and proposal markers):**
  https://meetannie.github.io/annie-prototype/annotated/#overview
- **Fix list (referenced by the annotated edition):**
  https://meetannie.github.io/annie-prototype/annotated/annie-v6.3-fix-list.html

## CSV and LinkedIn imports

The approved [Import data](https://meetannie.github.io/annie-prototype/#import) workflow lives in the workspace’s main panel. Open **Setup → Import data** in Consultant view or use **Import data** in [Contacts](https://meetannie.github.io/annie-prototype/#contacts). The sidebar and top bar stay in place through preparation, review and confirmation. Small screens use the workspace’s mobile navigation. Compare the [dark appearance](https://meetannie.github.io/annie-prototype/?theme=dark#import) as well as the default appearance.

Use the rendered workspace in [index.html](index.html) for layout, styling, behavior and responsive states. It supersedes the detached import page, onboarding import screens and annotated CSV wizard. Earlier links to `annie-imports.html` redirect into this workflow.

[Download the workspace HTML](https://github.com/meetannie/annie-prototype/raw/refs/heads/main/index.html) to review imports offline. Open the file in a browser and choose **Setup → Import data**. The example uses synthetic rows and simulated balances. The picker reads only a file’s name and size. It sends no contents and consumes no real credits. Reload to start a fresh simulation.

| Screen | Review link |
| --- | --- |
| Import data | [Agency allowances](https://meetannie.github.io/annie-prototype/#import) · [How credits work](https://meetannie.github.io/annie-prototype/#import/credits) |
| Before preparation | [Sample with estimate and toggle](https://meetannie.github.io/annie-prototype/#import/sample) · [Low credits](https://meetannie.github.io/annie-prototype/#import/limited) |
| During preparation | [Progress](https://meetannie.github.io/annie-prototype/#import/preparation) · [Paused with original details available](https://meetannie.github.io/annie-prototype/#import/paused) |
| Review | [People and selection](https://meetannie.github.io/annie-prototype/#import/review) · [My market](https://meetannie.github.io/annie-prototype/#import/market) |
| Confirm | [Choose a destination](https://meetannie.github.io/annie-prototype/#import/confirm) · [Candidates](https://meetannie.github.io/annie-prototype/#import/candidates) · [Mixed selection](https://meetannie.github.io/annie-prototype/#import/mixed) |

### Setup and how to test

Select **Try sample file**, check the estimate, then select **Prepare import**. Review people while enrichment continues or use **Finish later** and reopen the file. The sample spends 113 credits on 132 lookups. Clear **50 on this page** to leave 1,142 people selected on other pages. Choose **Continue**, select Contacts or Candidates and confirm once. The record allowance changes on confirmation. Use **Example data → Try low credits** on desktop or open the [low balance example](https://meetannie.github.io/annie-prototype/#import/limited). The preview controls, simplified market filters and synthetic data are for design review only.

## Onboarding, saved results and Feed

Use [agency signup](https://meetannie.github.io/annie-prototype/onboarding/?view=owner) or [invited recruiter](https://meetannie.github.io/annie-prototype/onboarding/?view=invite) to start from the simulated email code. These examples retain the onboarding, results and opportunity journeys. The annotated edition remains the historical v6.3 baseline.

| Screen | Review link |
| --- | --- |
| Workspace entry | [Owner](https://meetannie.github.io/annie-prototype/onboarding/?view=team) · [Recruiter](https://meetannie.github.io/annie-prototype/onboarding/?view=recruiter) · [Your first day](https://meetannie.github.io/annie-prototype/onboarding/?view=first-day) |
| Results | [Candidates only](https://meetannie.github.io/annie-prototype/onboarding/?view=results) · [Contacts](https://meetannie.github.io/annie-prototype/onboarding/?view=contacts) |
| From this import | [Feed](https://meetannie.github.io/annie-prototype/onboarding/?view=feed) · [Opportunity](https://meetannie.github.io/annie-prototype/onboarding/?view=lead) · [No signals](https://meetannie.github.io/annie-prototype/onboarding/?view=no-signals) |

## Settings

Open Settings from the workspace or use an explicit role link below. The clean prototype opens the same self-contained HTML file as the standalone preview. Use **Back to workspace** in the Settings menu to return. On smaller screens open the menu at the top left. All changes are simulated in memory and reset on reload.

[Download the HTML](https://github.com/meetannie/annie-prototype/raw/refs/heads/main/annie-settings.html) for offline review. The preview switch and reset button are for design review only. The [import filter](https://meetannie.github.io/annie-prototype/#import/market) belongs to the current file. Recruiting desk preferences stay in Settings.

| Screen | Official prototype | Standalone HTML |
| --- | --- | --- |
| My profile and appearance | [Consultant](https://meetannie.github.io/annie-prototype/#settings/consultant/profile) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#consultant/profile) |
| My recruiting desk | [Consultant](https://meetannie.github.io/annie-prototype/#settings/consultant/market) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#consultant/market) |
| Feed preferences | [Consultant](https://meetannie.github.io/annie-prototype/#settings/consultant/feed) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#consultant/feed) |
| Connections | [Consultant](https://meetannie.github.io/annie-prototype/#settings/consultant/connections) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#consultant/connections) |
| My fee target | [Consultant](https://meetannie.github.io/annie-prototype/#settings/consultant/target) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#consultant/target) |
| Agency details | [Consultant](https://meetannie.github.io/annie-prototype/#settings/consultant/agency) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#consultant/agency) |
| Manager profile and personal settings | [Manager](https://meetannie.github.io/annie-prototype/#settings/manager/profile) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#manager/profile) |
| Members and invites | [Manager](https://meetannie.github.io/annie-prototype/#settings/manager/members) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#manager/members) |
| Team fee targets | [Manager](https://meetannie.github.io/annie-prototype/#settings/manager/targets) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#manager/targets) |
| Reminder rules | [Manager](https://meetannie.github.io/annie-prototype/#settings/manager/reminders) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#manager/reminders) |
| Profile credits | [Manager](https://meetannie.github.io/annie-prototype/#settings/manager/credits) | [Open HTML](https://meetannie.github.io/annie-prototype/annie-settings.html#manager/credits) |
