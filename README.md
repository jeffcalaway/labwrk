<p align="center"><img src="images/labwrk-banner.png" width="100%" alt="Labwrk: GitLab pipeline monitoring for macOS. The pipeline panel lists passed, running, and failed pipelines with their stages."></p>

<br>

# Labwrk

A native macOS menu bar app for monitoring GitLab CI/CD pipelines. See where each running pipeline is, how long it has left, and why a build failed. Rerun, start, or cancel work, and get notified when pipelines start or finish.

The name combines GitLab with the idea of laboratory work: a small instrument for observing your pipeline activity.

**[Download Labwrk](https://github.com/jeffcalaway/labwrk/releases/latest/download/Labwrk.dmg)** · **[Release notes](https://github.com/jeffcalaway/labwrk/releases/latest)** · **[Report an issue](https://github.com/jeffcalaway/labwrk/issues)**

Current release: **[Labwrk 1.3.2](https://github.com/jeffcalaway/labwrk/releases/tag/v1.3.2)**, for Apple silicon and macOS 14 or later.

> [!IMPORTANT]
> **First launch on macOS:** Labwrk is signed with its own certificate but has not been Apple-notarized. If macOS displays **“Labwrk Not Opened”**, follow [the first-launch steps](#first-launch-labwrk-not-opened).

## Contents

- [Install](#install)
- [Set up Labwrk](#set-up-labwrk)
- [Use the pipeline panel](#use-the-pipeline-panel)
- [Add the Pipelines widget](#add-the-pipelines-widget)
- [Keep Labwrk updated](#keep-labwrk-updated)
- [Features](#features)
- [How progress works](#how-progress-works)
- [How time left works](#how-time-left-works)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Support and license](#support-and-license)

## Install

1. Download **[Labwrk.dmg](https://github.com/jeffcalaway/labwrk/releases/latest/download/Labwrk.dmg)** from the latest release.
2. Open it. In the window that appears, drag **Labwrk** onto **Applications**.
3. Eject the **Labwrk** disk image in Finder's sidebar, then open **Labwrk** from Applications.

![The Labwrk installer window: drag the Labwrk icon onto the Applications folder](images/installer.png)

Labwrk lives in the **menu bar**, and you can [add a dock icon](#3-set-timing-notifications-and-startup) too. Already using Labwrk? Choose **Check for Updates…** instead; you don't need the installer. A ZIP of each release is also attached to [the Releases page](https://github.com/jeffcalaway/labwrk/releases/latest).

### First launch: “Labwrk Not Opened”

Only continue if you downloaded Labwrk directly from this repository and trust the release.

1. In the warning dialog, select **Done**.
2. Open **System Settings → Privacy & Security** and scroll to the **Security** section.
3. Find the message about Labwrk being blocked and select **Open Anyway**.
4. Authenticate if requested, then confirm **Open** when macOS asks again.

**Open Anyway** only appears after macOS has blocked the app once. If it’s missing, open Labwrk from Applications again, then return to Privacy & Security. See [Apple’s instructions for opening an unnotarized app](https://support.apple.com/en-us/102445).

This creates an exception for Labwrk only; you don’t need to disable macOS security protections. Future Apple-notarized releases will say so in their release notes.

## Set up Labwrk

### 1. Connect your GitLab account

Click the menu bar indicator and open **Settings → Account**, or right-click the indicator and choose **Settings…**.

1. For GitLab.com, select **Sign in with GitLab**.
2. Finish authorization in your default browser, then return to Labwrk.
3. Confirm your account appears in the Account tab.

Labwrk supports one account at a time. Use **Disconnect** before switching accounts.

![Account settings before connecting: Sign in with GitLab, self-managed server, and token options](images/setup-account.png)

**Self-managed GitLab:** select **Use a self-managed GitLab server** and enter its HTTPS address. If Labwrk asks you to enable browser sign-in, register an application on that server with these values:

| Setting | Value |
| --- | --- |
| Name | **Labwrk** |
| Redirect URI | `com.labwrk.mac://oauth/callback` |
| Confidential | **Unchecked** |
| Scopes | **api** |

Paste the **Application ID** into Labwrk. Labwrk doesn’t use the client secret.

**Personal access token:** expand **Advanced: connect with a personal access token**, create a token with **api** scope (or **read_api** for monitoring only), paste it into Labwrk, and choose **Connect with token**.

Credentials are stored in macOS Keychain. Never include a token in a screenshot or support request.

### 2. Choose which projects to monitor

Open **Settings → Projects**. Your scope applies to **the pipeline panel, menu bar indicator, running count, widget, and notifications**. “All projects” means projects you belong to on the connected server, not every public project on it.

| What you want | Choose this mode | What to check |
| --- | --- | --- |
| Follow all your member projects | **All projects** | Nothing; new member projects are included automatically. |
| Focus on a few repositories | **Selected projects only** | Each project you want to monitor. |
| Follow an entire team or department | **Selected project groups only** | The groups to monitor, including their nested subgroups. |
| Follow almost everything, except noisy repositories | **All projects except selected projects** | The projects to exclude. |
| Ignore a sandbox or another team’s groups | **All projects except selected groups** | The groups to exclude, including their nested subgroups. |

**To save a scope:**

1. Choose a mode.
2. Search for and check the relevant projects or groups.
3. Review the **projects in scope** count.
4. Click **Apply**. Changes aren’t saved until you apply them.

**Revert** restores the saved selection. **Select All** checks every item matching the current search, so clear the search first to select everything. **Clear** removes all checks, and **Refresh** reloads the available projects and groups.

![Projects settings with Selected project groups only, studio checked, and 3 projects in scope](images/projects-include-groups.png)

Expand an example below to see each mode. They use fictional demo projects and show saved configurations, so Apply is disabled.

<details>
<summary><strong>Monitor everything</strong></summary>

<br>

Choose **All projects**, then **Apply**. Useful when you want all your work represented without maintaining a selection.

![Projects settings with All projects selected](images/projects-all.png)

</details>

<details>
<summary><strong>Focus on specific repositories</strong></summary>

<br>

Choose **Selected projects only** and check, for example, `studio/labwrk`. Only checked projects are monitored. An empty selection in this mode deliberately monitors nothing.

![Selected projects only, with one repository checked](images/projects-include-projects.png)

</details>

<details>
<summary><strong>Follow a whole group, including subgroups</strong></summary>

<br>

Choose **Selected project groups only** and check `studio`. This includes `studio/labwrk`, `studio/web`, and `studio/platform/api`; you don’t need to check `studio/platform` separately. To monitor only the subgroup, check `studio/platform` instead of its parent.

Newly discovered member projects under a selected group are included automatically. Group choices follow the owning namespace: a project shared into a group from elsewhere keeps its original group for scope matching.

</details>

<details>
<summary><strong>Exclude individual projects</strong></summary>

<br>

Choose **All projects except selected projects** and check the repositories to leave out. In this mode, checked means **excluded**. Unchecked and newly discovered member projects stay in scope.

![All projects except selected projects, showing the Exclude checked items label](images/projects-exclude-projects.png)

</details>

<details>
<summary><strong>Exclude entire groups</strong></summary>

<br>

Choose **All projects except selected groups** and check a group you don’t want to follow. Here, excluding `studio` also excludes `studio/platform`, leaving `sandbox/experiments` in scope. To ignore the sandbox instead, check `sandbox` and uncheck `studio`.

![All projects except selected groups, with studio excluded and one project remaining in scope](images/projects-exclude-groups.png)

</details>

**Good to know:**

- Empty include selections monitor nothing; empty exclude selections monitor all member projects.
- Your scope persists between launches, and earlier saved selections are preserved on upgrade. Disconnecting or connecting another account resets it.
- An item you can no longer access appears as **Unavailable selection** so you can remove it.
- The project inventory refreshes about every five minutes. Use **Refresh** to see newly created projects sooner.

### 3. Set timing, notifications, and startup

In **Settings → Preferences**, choose your refresh interval, indicator and widget time windows, whether to open at login, and whether to show a dock icon. In **Settings → Notifications**, choose which notifications to receive, and allow them when macOS asks. If they’re blocked, use **Open Notification Settings…** when it appears.

- **Refresh interval:** 30 seconds by default.
- **Indicator window:** the menu bar dots show the **three newest pipelines created within this window** (one hour by default).
- **Widget window:** the Pipelines widget shows pipelines that **ran within this window** (one hour by default), plus any still running.
- **Running count:** covers all running top-level pipelines in your scope, even outside the indicator window. An empty dot doesn’t necessarily mean nothing is running.

- **Dock icon:** off by default. Turn it on to see Labwrk in the dock while it runs, where you can right-click it to quit. If you keep Labwrk in the dock, its icon stays there without the running dot when this is off.

![Preferences showing startup, dock icon, refresh interval, indicator and widget windows, and updates](images/preferences.png)

![Notifications settings with a switch for each kind of pipeline event](images/notifications.png)

## Use the pipeline panel

Click the menu bar indicator to open the pipeline panel. **Running** pipelines come first, then **Recent** ones. Each row shows a pipeline’s status, duration, commit, branch, who started it, and its stages. The pipeline number, project, commit title, branch, and commit SHA all open in GitLab when clicked. Hover over a stage, icon, avatar, or commit for details.

Running rows also name the **current stage and job**, such as “test · stage 2 of 3”, and show the **time left** when earlier runs of the same jobs give a good idea of it. See [how time left works](#how-time-left-works).

Switch between **All** and **Mine** at the top. **Mine** shows only the pipelines you started, and also applies to the running count, menu bar indicator, widget, and notifications.

Hover over the menu bar indicator for a summary of running pipelines and the pipelines its dots represent.

![Labwrk pipeline panel with two running pipelines, their current stage and time left, above recent ones](images/pipeline-panel.png)

### See a stage’s jobs

Click any stage circle to list the jobs in that stage. Click a job to open it in GitLab, or use **Open pipeline in GitLab** at the bottom to view the whole pipeline.

### See why a job failed

Click a failed stage. The first failed job opens with GitLab’s reason and the last 40 lines it printed, with likely errors in red. Click another failed job to see its log instead.

- **Retry…**, then **Retry now**, restarts just that job.
- **Open full log in GitLab** shows everything, for when the cause is further up.

![The failed test stage clicked, showing the failed job, the end of its log, and a Retry button](images/panel-stage-jobs.png)

### Start a manual job

Stages with a manual job waiting show a cog. Click the stage, then **Run…** and **Run now**.

### Inspect downstream pipelines

Downstream (child or multi-project) pipelines appear after an arrow. Click one to see its jobs, then click a job to open it in GitLab.

![A downstream pipeline clicked, showing its package and publish jobs](images/panel-downstream-jobs.png)

### Rerun or cancel a pipeline

Right-click a pipeline row:

- **Rerun Pipeline** retries the pipeline’s failed or canceled jobs.
- **Rerun Last Job** retries the most recently started job, even if it succeeded.
- **Cancel Pipeline…** stops a running pipeline after you confirm.

Unavailable actions are disabled. The panel refreshes after each one.

![Right-clicking a failed pipeline row shows Rerun Pipeline, Rerun Last Job, and Cancel Pipeline](images/panel-rerun-menu.png)

> [!NOTE]
> Reruns, retries, manual jobs, and cancelling need **api** scope and permission to run jobs in that project. If you connected with `read_api`, enable `api` scope for your GitLab OAuth application and reconnect, or connect with an `api` personal access token. Monitoring keeps working with `read_api`.

If a scope looks empty, check the connected account and your mode in **Settings → Projects**, then click **Apply**.

## Add the Pipelines widget

The **Pipelines** widget shows your latest pipelines on the desktop or in Notification Center. Running pipelines come first, with their current stage and time left. The medium size lists up to three and the large size up to seven.

1. Open Labwrk once so macOS finds the widget.
2. Right-click the desktop and choose **Edit Widgets…**.
3. Search for **Labwrk**, then drag the size you want into place.

Click a pipeline to open it in GitLab, or use the button in the corner to fetch the latest. Labwrk needs to be running for the widget to update. To change how far back it looks, use **Settings → Preferences → Widget time window**.

## Keep Labwrk updated

Choose **Check for Updates…** from the indicator’s right-click menu or **Settings → About**. To update automatically, enable **Automatically update** in Preferences.

Versions without a built-in updater need one manual installation of a newer version.

## Features

- **Menu bar indicator:** three compact status dots for the newest pipelines in a configurable window, plus a running-pipeline count. Running pipelines use blue outlines, unused slots are empty outlines, and the count hides when nothing is running.
- **Pipeline panel:** GitLab-style rows with status, links, stages, individual jobs, and downstream pipelines, grouped into Running and Recent.
- **Current step and time left:** the stage and job each running pipeline is on, and when it’s likely to finish.
- **Failure details:** the reason and the end of the log for a failed job, with a Retry button.
- **All or Mine:** everyone’s pipelines, or only the ones you started.
- **Pipelines widget:** recent pipelines and their stages on the desktop or in Notification Center, with a refresh button.
- **Actions:** rerun or cancel a pipeline, retry a failed job, and start manual jobs.
- **Sign-in options:** GitLab.com browser sign-in, self-managed GitLab, and personal access tokens.
- **Project scope:** five persistent modes with searchable project/group selection, nested groups, and include or exclude rules.
- **Notifications:** separate controls for started, passed, warning, failed, canceled, and skipped pipelines. Failures name the job, and **View log** opens the panel at it.
- **Settings:** Preferences, Notifications, Account, Projects, and About tabs.
- **Startup and updates:** open at login, manual update checks, and optional automatic updates with signed update verification.

## How progress works

- Until a running pipeline’s first job finishes, its Status badge shows a blue clock. After that, it shows a progress wedge.
- Progress measures **finished jobs**, not elapsed time. GitLab doesn’t report a percentage within a job, so running jobs and stages show a clock and elapsed time when available.
- Downstream jobs count toward progress, but the parent’s status is always the status GitLab reports. If downstream details are unavailable, progress is marked unavailable.
- The running count covers top-level pipelines in your scope. Status changes are found by polling, every 30 seconds by default.

## How time left works

Labwrk compares a running pipeline with up to 10 of the project’s recent successful runs that had mostly the same jobs. When those took about the same time, it shows a countdown, such as “about 4 min left”. When they varied, it shows a range, such as “usually 5–13 min”. It shows nothing when there are too few similar runs, a job has failed, or the pipeline is waiting for someone. These are estimates; GitLab doesn’t provide one.

## Privacy

- GitLab credentials are stored in macOS Keychain.
- Labwrk reads project and pipeline data, and changes something in GitLab only when you choose to rerun, retry, run, or cancel something.
- A failed job’s log loads only when you open that job. It stays in memory, is never saved to your Mac, and never appears in notifications or the widget.
- To estimate time left, Labwrk keeps the job names and run times of recent pipelines in a cache file on your Mac. Disconnecting deletes it.
- Profile pictures load from the address GitLab gives for them, which is often `gravatar.com`. Those requests never include your GitLab credentials.
- The widget reads a file Labwrk keeps on your Mac with the pipelines it shows. It has no access to your credentials or the network.
- Update checks contact the public update feed and GitHub release downloads. They never send GitLab credentials.

## Troubleshooting

### Keychain asks for your password

The first time Labwrk 1.1.16 or later opens, macOS asks once for your login password so Labwrk can move your GitLab sign-in into a Keychain entry it owns. Choose **Allow** or **Always Allow**. After that, Labwrk reads your sign-in without asking, including after updates. If you choose **Deny**, sign in again from **Settings → Account**.

### “Your GitLab authorization has expired or was revoked”

GitLab replaces your sign-in each time Labwrk renews it. Labwrk 1.1.17 and later pick up a renewal made by another copy of Labwrk and retry temporary network errors, so this message should only appear when GitLab has actually ended the authorization, for example after you revoke Labwrk in GitLab. Sign in again from **Settings → Account**. Renewal failures are recorded in the [diagnostic logs](#diagnostic-logs).

### Diagnostic logs

Open **Settings → Preferences → Diagnostics → Show Logs in Finder**, or select **View Log** in a panel warning, to inspect automatically recorded API failures. Logs identify the endpoint, HTTP status, and project name/ID when available. Tokens, headers, and response bodies are excluded.

Two rotating log files are kept in `~/Library/Logs/Labwrk`. Review project names and server hostnames before sharing them.

### “Stages unavailable” or “The request timed out”

GitLab.com occasionally leaves a single request unanswered. Labwrk 1.1.18 and later repeat it once right away, so these warnings should be rare and clear on the next refresh. Select **Refresh** in the warning to try again now, or **View Log** to see which requests timed out.

### Projects returning HTTP 403

If a project returns HTTP 403 while pipelines are listed, Labwrk skips it for that refresh and names it in a panel warning. Other projects keep refreshing. The running count is marked partial and excludes skipped projects. Labwrk retries on the next refresh, and denied requests remain in the diagnostic logs.

## Support and license

Use [GitHub Issues](https://github.com/jeffcalaway/labwrk/issues) for bug reports and feature requests. Include your app and macOS versions and steps to reproduce. Don’t share access tokens, passwords, OAuth codes, or confidential project information.

Labwrk is **proprietary freeware**, free for personal and professional use. It isn’t open source. Redistribution, resale, rebranding, or derivative applications require separate authorization. See [LICENSE.md](LICENSE.md) and [third-party notices](THIRD_PARTY_NOTICES.txt).

This public repository contains documentation, branding, user support resources, and update information. The proprietary implementation is maintained separately.

Copyright © 2026 Jeff Calaway. All rights reserved. Labwrk is not affiliated with or endorsed by GitLab.
