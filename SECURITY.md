<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0969da,100:8250df&height=200&section=header&text=Security%20Policy&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=FanCode%20Live%20Events%20Feed&descSize=18&descAlignY=58" alt="Security Policy" width="100%">

![Supported](https://img.shields.io/badge/SUPPORTED-MAIN%20BRANCH-2ea44f?style=for-the-badge&logo=github&logoColor=white)
![Reporting](https://img.shields.io/badge/REPORTING-PRIVATE-0969da?style=for-the-badge&logo=github&logoColor=white)
![Acknowledge](https://img.shields.io/badge/ACKNOWLEDGE-7%20DAYS-8250df?style=for-the-badge)
![Assess](https://img.shields.io/badge/ASSESS-30%20DAYS-bf8700?style=for-the-badge)

[**Report a vulnerability**](https://github.com/hemanthexe/fancode/security/advisories/new)
&nbsp;|&nbsp; [**Scope**](#scope) &nbsp;|&nbsp; [**Process**](#how-a-report-is-handled)
&nbsp;|&nbsp; [**Protections**](#repository-protections)

</div>

---

## Overview

<table>
  <tr>
    <td align="center" width="25%"><b>Content</b><br><code>fancode.json</code><br><code>fancode.m3u</code></td>
    <td align="center" width="25%"><b>Refresh</b><br>Automated<br>every 10 minutes</td>
    <td align="center" width="25%"><b>Supported</b><br><code>main</code><br>latest only</td>
    <td align="center" width="25%"><b>Data held</b><br>No personal data<br>No credentials</td>
  </tr>
</table>

## Reporting a vulnerability

> [!IMPORTANT]
> Report privately. Public issues, pull requests and discussions are disabled.

Use **Security tab, then Report a vulnerability**, or the link above.

<details>
<summary><b>What a complete report includes</b></summary>

- Description and affected component
- Steps to reproduce
- Expected impact
- Supporting evidence (logs, screenshots)

</details>

## How a report is handled

```mermaid
flowchart LR
    A([Private report]) --> B[Acknowledged<br/>within 7 days]
    B --> C[Initial assessment<br/>within 30 days]
    C --> D{Valid?}
    D -- Yes --> E[Fix and verify]
    D -- No --> F[Reporter informed]
    E --> G[Coordinated disclosure]
    G --> H([Credit on request])
```

> [!NOTE]
> Targets, not guarantees. Resolution depends on severity and complexity.

## Scope

| In scope | Out of scope |
| --- | --- |
| Secrets or tokens in the repository or history | Feed content (reflects FanCode) |
| Unauthorised changes to published files | Third-party platforms |
| Access-control or configuration weaknesses | Social engineering, physical attacks, DoS testing |
| | Unproven scanner output |

## Responsible disclosure

Please allow reasonable time for investigation and a fix before disclosing
publicly. We will agree a timeline with you in good faith.

## Safe harbour

Good-faith research that follows this policy is welcome. We will not pursue
action against researchers who avoid privacy violations, data destruction and
disruption, report through the channel above, and do not go beyond what is
needed to demonstrate the issue.

## Repository protections

| Control | Status |
| --- | --- |
| Write access limited to owner and one automated publisher | ![In place](https://img.shields.io/badge/-IN%20PLACE-2ea44f?style=flat-square) |
| Force-push and deletion of `main` blocked | ![In place](https://img.shields.io/badge/-IN%20PLACE-2ea44f?style=flat-square) |
| Tag creation and modification blocked | ![In place](https://img.shields.io/badge/-IN%20PLACE-2ea44f?style=flat-square) |
| Issues, PRs, discussions, wikis, projects, Actions disabled | ![In place](https://img.shields.io/badge/-IN%20PLACE-2ea44f?style=flat-square) |
| Private vulnerability reporting enabled | ![In place](https://img.shields.io/badge/-IN%20PLACE-2ea44f?style=flat-square) |

## Credit, updates and contact

Reporters are credited on request. Fixes are published to `main`. Private
reporting is the only channel; there is no bug bounty and no PGP key. For
urgent matters, submit a private report and mark the title urgent.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8250df,50:0969da,100:0d1117&height=100&section=footer" alt="" width="100%">
