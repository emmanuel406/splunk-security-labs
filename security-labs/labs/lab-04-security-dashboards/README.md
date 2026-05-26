# Lab 04: Building a Cloud Security Dashboard

**Level:** Intermediate  
**Time:** 60–90 minutes  
**Prerequisite:** Labs 01–03 completed

---

## What You Will Do

Build a multi-panel cloud security dashboard in Splunk Dashboard Studio covering authentication events, API error rates, privilege escalation signals, and cross-cloud activity. Export the dashboard as JSON so it can be stored in version control and re-imported.

---

## Dashboard Design

The dashboard has four panels:

1. Authentication events over time (timechart, all sources)
2. Top API errors by identity (bar chart, AWS CloudTrail)
3. Privileged operations heatmap (stats table, all cloud sources)
4. Failed login source IPs (map or table, linux_secure)

---

## Step 1: Create the Dashboard

1. In Splunk, go to Dashboards > Create New Dashboard
2. Choose Dashboard Studio (the newer editor)
3. Title it: Cloud Security Overview
4. Select a blank layout

---

## Step 2: Panel 1 — Authentication Events Over Time

Add a Line chart panel. Use this search:

```spl
index=security_labs (sourcetype=aws:cloudtrail OR sourcetype=azure:activity OR sourcetype=linux_secure)
| eval source_type=sourcetype
| timechart span=1h count by source_type
```

Set the time range to Last 24 hours. Label the Y axis Events.

---

## Step 3: Panel 2 — Top API Errors by Identity

Add a Bar chart panel. Use this search:

```spl
index=security_labs sourcetype=aws:cloudtrail
| where isnotnull(errorCode)
| stats count as error_count by userIdentity.arn, errorCode
| sort -error_count
| head 20
| rename userIdentity.arn as Identity, errorCode as Error, error_count as Count
```

A high error rate for a single identity often signals a compromised credential or a misconfigured tool hammering the API.

---

## Step 4: Panel 3 — Privileged Operations Table

Add a Statistics table panel. Use this search:

```spl
index=security_labs sourcetype=aws:cloudtrail
| search eventName IN (
    "CreateUser", "DeleteUser", "AttachUserPolicy", "DetachUserPolicy",
    "CreateRole", "DeleteRole", "AttachRolePolicy",
    "DeleteTrail", "StopLogging", "PutBucketPolicy",
    "CreateAccessKey", "UpdateAccessKey"
  )
| stats count by eventName, userIdentity.arn
| sort -count
| rename eventName as Operation, userIdentity.arn as Identity, count as Occurrences
```

These are the AWS events most commonly associated with privilege escalation and defence evasion.

---

## Step 5: Panel 4 — Failed Login Sources

Add a Statistics table panel. Use this search:

```spl
index=security_labs sourcetype=linux_secure "Failed password"
| rex "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count as attempts by src_ip
| sort -attempts
| head 15
| rename src_ip as Source_IP, attempts as Failed_Attempts
```

---

## Step 6: Add a Time Range Filter

In Dashboard Studio, add an input of type Time at the top. Link it to all four panels so the viewer can adjust the time window without editing individual panels.

---

## Step 7: Export the Dashboard as JSON

1. In Dashboard Studio, click the three-dot menu > Edit Source
2. Copy the full JSON
3. Save it to this repo at: [../../dashboards/cloud-security-overview.json](../../dashboards/cloud-security-overview.json)

The exported file in this repo is a working example you can import directly into any Splunk instance that has the Lab 01–03 data loaded.

---

## Step 8: Import on a New Instance

To re-import the dashboard:

1. Go to Dashboards > Create New Dashboard > Dashboard Studio
2. Click Edit Source and paste the JSON from the file above
3. Save — the dashboard will render immediately if the data is present

This is how you would deploy a pre-built dashboard to a client environment.

---

## What Good Dashboards Do

A security dashboard should answer a question at a glance — not show data for data's sake. Each panel in this lab answers one specific question:

- Is my authentication volume normal right now?
- Which identities are generating API errors?
- Who has been doing privileged operations?
- Where are failed logins coming from?

When you build dashboards for real use, start from the question, not the data.

---

## Done

Move to [Lab 05](../lab-05-cspm-alerts/) to work with CSPM alert data from tools like Wiz and Prisma Cloud.
