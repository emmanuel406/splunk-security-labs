# Lab 02: Ingesting Cloud Logs

**Level:** Beginner  
**Time:** 45–60 minutes  
**Splunk licence needed:** No (Free tier)  
**Cloud account needed:** No (sample data provided)

---

## What You Will Do

Ingest synthetic cloud logs from AWS CloudTrail, Azure Activity Log, and GCP Audit Log into Splunk. Understand how each log format is structured, how Splunk parses them, and how to run basic searches across each source.

This lab uses sample data only — no live cloud account or API keys are required.

---

## Why Cloud Logs Matter in Splunk

CloudTrail, Azure Activity, and GCP Audit Logs are the primary sources for detecting misconfigurations, unauthorised access, privilege escalation, and policy violations in cloud environments. Getting these into Splunk is the foundation of any cloud security monitoring programme.

---

## Sample Data

All three log files are in the [sample-data](../../sample-data/) folder:

- `lab02-cloudtrail.json` — 50 synthetic AWS CloudTrail events
- `lab02-azure-activity.json` — 50 synthetic Azure Activity Log events  
- `lab02-gcp-audit.json` — 50 synthetic GCP Audit Log events

Each file contains a realistic mix of read, write, and admin events including a few intentionally suspicious ones for you to find.

---

## Step 1: Ingest the AWS CloudTrail Sample

1. Go to Settings > Add Data > Upload
2. Select `lab02-cloudtrail.json`
3. Set sourcetype to `aws:cloudtrail`
4. Set index to `security_labs`
5. Submit

Run a basic search to confirm ingest:

```spl
index=security_labs sourcetype=aws:cloudtrail
| table _time, eventName, userIdentity.arn, sourceIPAddress, errorCode
```

---

## Step 2: Ingest the Azure Activity Log Sample

1. Repeat the upload process for `lab02-azure-activity.json`
2. Set sourcetype to `azure:activity`
3. Same index: `security_labs`

Basic search:

```spl
index=security_labs sourcetype=azure:activity
| table _time, operationName.value, caller, resourceGroup, resultType
```

---

## Step 3: Ingest the GCP Audit Log Sample

1. Upload `lab02-gcp-audit.json`
2. Set sourcetype to `google:gcp:pubsub:message`
3. Same index: `security_labs`

Basic search:

```spl
index=security_labs sourcetype=google:gcp:pubsub:message
| table _time, protoPayload.methodName, protoPayload.authenticationInfo.principalEmail, resource.type
```

---

## Step 4: Compare the Three Formats

Each cloud provider structures their audit logs differently. This table summarises the key fields:

| Concept | AWS CloudTrail | Azure Activity | GCP Audit |
|---------|---------------|----------------|-----------|
| Who did it | `userIdentity.arn` | `caller` | `protoPayload.authenticationInfo.principalEmail` |
| What they did | `eventName` | `operationName.value` | `protoPayload.methodName` |
| Where from | `sourceIPAddress` | `httpRequest.clientIpAddress` | `requestMetadata.callerIp` |
| Did it succeed | `errorCode` (blank = success) | `resultType` | `protoPayload.status.code` |
| Resource affected | `requestParameters` | `resourceId` | `resource.labels` |

Understanding these field mappings is the foundation of writing cross-cloud detection searches.

---

## Step 5: Find the Suspicious Events

Each sample file contains a small number of events that should stand out. Try to find them before looking at the answers below.

Hints:
- One AWS event involves a `DeleteTrail` API call
- One Azure event involves a role assignment to an external identity
- One GCP event involves disabling audit logging on a project

Search approach for AWS:

```spl
index=security_labs sourcetype=aws:cloudtrail
| search eventName IN ("DeleteTrail", "StopLogging", "PutBucketPolicy", "CreateUser", "AttachUserPolicy")
| table _time, eventName, userIdentity.arn, sourceIPAddress
```

---

## What You Have Learned

After this lab you should be able to ingest JSON-format cloud logs into Splunk, understand the field structure of each major cloud audit log format, and run targeted searches to identify high-risk event types.

---

## Splunk Apps That Automate This

In a real deployment you would use these Splunkbase add-ons rather than manual uploads:

- AWS: [Splunk Add-on for AWS](https://splunkbase.splunk.com/app/1876) — configures SQS/S3 inputs for CloudTrail automatically
- Azure: [Splunk Add-on for Microsoft Azure](https://splunkbase.splunk.com/app/3757) — Event Hub input for Activity Logs
- GCP: [Splunk Add-on for Google Cloud Platform](https://splunkbase.splunk.com/app/3088) — Pub/Sub input for audit logs

Lab 06 (in the roadmap) will cover deploying these add-ons properly.

---

## Done

Move to [Lab 03](../lab-03-spl-fundamentals/) to start writing more powerful SPL searches.
