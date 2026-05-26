# Splunk Security Labs

Hands-on Splunk labs built for cloud security engineers. Covers log ingestion from AWS, Azure, and GCP, SPL query writing, security dashboard builds, and CSPM alert workflows — progressing from beginner to intermediate across each module.

Built as a personal learning and demonstration repo. Each lab is self-contained with setup steps, sample data, and expected outputs.

---

## Who This Is For

Security engineers working in multi-cloud environments who want practical Splunk skills. The labs are weighted toward cloud-native log sources — CloudTrail, Azure Activity Logs, GCP Audit Logs — and security use cases like misconfiguration detection, privilege escalation hunting, and CSPM alert correlation.

---

## Lab Index

| Lab | Title | Level | Focus |
|-----|-------|-------|-------|
| [01](./labs/lab-01-getting-started/) | Getting Started with Splunk Free | Beginner | Install, index, first search |
| [02](./labs/lab-02-buttercup-enterprise/) | Buttercup Enterprise — Web Log Analysis | Beginner | App creation, lookups, iplocation, dashboard build |
| [03](./labs/lab-03-spl-fundamentals/) | SPL Fundamentals for Security | Beginner–Mid | Search, filter, stats, timechart, rex, spath |
| [04](./labs/lab-04-security-dashboards/) | Cloud Security Dashboard | Intermediate | CloudTrail, Azure Activity, Dashboard Studio |
| [05](./labs/lab-05-cspm-alerts/) | CSPM Alert Correlation | Intermediate | Wiz/Prisma alert ingestion, correlation searches |

---

## Quick Start

1. Download [Splunk Free](https://www.splunk.com/en_us/download/splunk-enterprise.html) (500MB/day ingest, no licence needed)
2. Start with [Lab 01](./labs/lab-01-getting-started/) — covers install and first index
3. Each lab folder has its own `README.md`, sample data under `/sample-data/`, and any relevant SPL or config files

No paid Splunk licence is required to complete Labs 01–04. Lab 05 uses synthetic alert data so no live Wiz or Prisma Cloud instance is needed.

---

## Repo Structure

```
splunk-security-labs/
├── labs/
│   ├── lab-01-getting-started/
│   ├── lab-02-cloud-logs-ingestion/
│   ├── lab-03-spl-fundamentals/
│   ├── lab-04-security-dashboards/
│   └── lab-05-cspm-alerts/
├── sample-data/          # Synthetic log files used across labs
├── dashboards/           # Exported Splunk dashboard XML/JSON
├── scripts/              # Helper scripts (log generators, ingest helpers)
└── .github/              # Issue templates, PR template
```

---

## Splunk Apps Referenced

The following Splunkbase apps are referenced or recommended across the labs. All are free.

- [Splunk App for AWS](https://splunkbase.splunk.com/app/1876) — pre-built inputs and dashboards for AWS services
- [Splunk Add-on for Microsoft Azure](https://splunkbase.splunk.com/app/3757) — Azure Activity Log and AAD ingestion
- [Splunk Add-on for Google Cloud Platform](https://splunkbase.splunk.com/app/3088) — GCP log ingestion via Pub/Sub
- [Splunk Security Essentials](https://splunkbase.splunk.com/app/3435) — 300+ detection use cases, MITRE ATT&CK mapped

---

## Roadmap

- [ ] Lab 06: Detecting IAM Misconfigurations (CloudTrail + SPL)
- [ ] Lab 07: Alert Triage Workflow with Splunk SOAR (free tier)
- [ ] Lab 08: CIM Compliance — mapping cloud logs to the Common Information Model
- [ ] Lab 09: Threat Hunting with MITRE ATT&CK for Cloud
- [ ] Lab 10: Custom Splunk App build — packaging dashboards for deployment

---

## Notes

All sample data in this repo is synthetic. No real credentials, tokens, account IDs, or personal data are included. If you fork this repo and add your own data, check the [.gitignore](.gitignore) before committing.
