# Technology Portfolio

AI-assisted learning projects in defensive security, software engineering, machine learning, and cloud security. The source repositories are private. This page summarizes what each lab demonstrates.

## Aegis360

A local dashboard that brings together six defensive security modules. FastAPI serves the results from bundled examples, and SQLite stores investigation records. In the authentication demo, repeated failures followed by a successful sign-in produce two alerts. Each alert links to the events that triggered it. The dashboard and API have been checked in Docker on localhost.

## CyberWatch-SOC

A local detection engineering lab that replays saved Windows and Linux authentication logs. It builds a UTC timeline, reports duplicate and malformed records, and links suspicious login activity to the events behind each alert. The local app tracks incident status in SQLite and supports CSV exports.

## Supporting labs

| Lab | What it demonstrates |
|---|---|
| SentinelAI | Evaluating an authentication-risk classifier with scikit-learn and synthetic data |
| NetGuard-IDS | Reviewing saved network-flow examples in C++ |
| VulnScope | Ranking supplied vulnerability advisories by severity in Java |
| ZeroTrust-Auth | Testing deny-by-default access rules with sample identity and device attributes |
| CloudGuard | Reviewing S3 public access block settings in a saved Terraform plan |

These labs use synthetic or offline examples. Independent validation of the standalone supporting labs is pending.
