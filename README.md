# Technology Portfolio

AI-assisted learning projects in defensive security, software engineering, machine learning, and cloud security. The source repositories are private. This page summarizes what each lab demonstrates.

## Aegis360

A local dashboard that brings together six defensive security modules. FastAPI serves the results from bundled examples, and SQLite stores investigation records. In the authentication demo, repeated failures followed by a successful sign-in produce two alerts. Each alert links to the events that triggered it. The dashboard and API have been checked in Docker on localhost.

**[▶ Watch the Aegis360 video demo (53 seconds)](demos/Aegis360-video-demo.mp4)**

### Aegis360 demo · Investigate a suspicious sign-in

This walkthrough uses Aegis360’s built-in synthetic login scenario. All seven events below come from the same sample account (`lab-user`) and source (`192.0.2.10`).

| UTC time | Sign-in activity | Aegis360 result |
|---|---|---|
| 00:00:00–00:01:00 | Four failed attempts | No alert yet |
| 00:01:20 | Fifth failed attempt | **Medium** · Repeated failures |
| 00:01:40 | Sixth failed attempt | The failure is added to the window |
| 00:02:00 | Successful sign-in | **High** · Success after failures |

<details>
<summary><strong>Open evidence · Medium alert at 00:01:20 UTC</strong></summary>

The fifth failure reaches the threshold of five failed attempts for the same account and source within five minutes. The alert references event IDs `0` through `4`, covering the five failures from 00:00:00 to 00:01:20 UTC.

</details>

<details>
<summary><strong>Open evidence · High alert at 00:02:00 UTC</strong></summary>

The sign-in succeeds while six failures for the same account and source are still within the five-minute window. The alert references the six failures (event IDs `0` through `5`) and the successful sign-in (event ID `6`). The pattern warrants investigation. The login records alone don’t establish who signed in.

</details>

**Routine comparison.** The bundled retry scenario has one failed attempt followed 20 seconds later by a successful sign-in. It produces **zero alerts** because the failure count stays below five.

## CyberWatch-SOC

A local detection engineering lab that replays saved Windows and Linux authentication logs. It builds a UTC timeline, reports duplicate and malformed records, and links suspicious login activity to the events behind each alert. The local app tracks incident status in SQLite and supports CSV exports.

**[▶ Watch the CyberWatch-SOC video demo (53 seconds)](demos/CyberWatch-SOC-video-demo.mp4)**

## Supporting labs

| Lab | What it demonstrates |
|---|---|
| SentinelAI | Evaluating an authentication-risk classifier with scikit-learn and synthetic data |
| NetGuard-IDS | Reviewing saved network-flow examples in C++ |
| VulnScope | Ranking supplied vulnerability advisories by severity in Java |
| ZeroTrust-Auth | Testing deny-by-default access rules with sample identity and device attributes |
| CloudGuard | Reviewing S3 public access block settings in a saved Terraform plan |

These labs use synthetic or offline examples. Independent validation of the standalone supporting labs is pending.
