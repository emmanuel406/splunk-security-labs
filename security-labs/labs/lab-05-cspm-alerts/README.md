# Lab 05: CSPM Alert Correlation

**Level:** Intermediate  
**Time:** 60–90 minutes  
**Prerequisite:** Labs 01–04 completed  
**Wiz/Prisma Cloud account needed:** No (synthetic alert data provided)

---

## What You Will Do

Ingest synthetic CSPM alert data representing the output of tools like Wiz and Prisma Cloud into Splunk. Write correlation searches that link misconfiguration alerts to CloudTrail activity — the pattern used in real security operations to investigate whether a finding has been actively exploited.

---

## Background: Where CSPM and SIEM Meet

CSPM tools like Wiz and Prisma Cloud detect misconfigurations — exposed S3 buckets, overly permissive IAM roles, unencrypted volumes. They tell you what is wrong. Splunk tells you what has happened. The combination answers the question: "Is this misconfiguration being actively exploited?"

That correlation is high-value work in cloud security. This lab builds the foundation for it.

---

## Sample Data

`lab05-cspm-alerts.json` — 30 synthetic CSPM alerts in a generic format compatible with both Wiz and Prisma Cloud exports. Each alert has:

- `alert_id` — unique identifier
- `severity` — CRITICAL, HIGH, MEDIUM, LOW
- `rule_name` — the misconfiguration detected
- `resource_id` — the affected resource ARN or identifier
- `resource_type` — S3, IAM Role, EC2, etc.
- `cloud_account` — affected account ID
- `status` — OPEN, IN_PROGRESS, RESOLVED
- `first_seen` — when the finding was first detected
- `last_seen` — most recent detection

---

## Step 1: Ingest the CSPM Alert Data

1. Upload `lab05-cspm-alerts.json` via Settings > Add Data > Upload
2. Set sourcetype to `cspm:alerts` (you may need to create this as a custom sourcetype)
3. Set index to `security_labs`

Confirm ingest:

```spl
index=security_labs sourcetype=cspm:alerts
| table _time, severity, rule_name, resource_id, status
```

---

## Step 2: Profile the Alert Landscape

Get a breakdown of open findings by severity:

```spl
index=security_labs sourcetype=cspm:alerts status=OPEN
| stats count by severity
| sort case(severity=="CRITICAL",1,severity=="HIGH",2,severity=="MEDIUM",3,true(),4)
```

Get the most common rule violations:

```spl
index=security_labs sourcetype=cspm:alerts status=OPEN
| stats count by rule_name
| sort -count
| head 10
```

---

## Step 3: Find CloudTrail Activity Against Affected Resources

This is the core correlation: take a resource flagged in CSPM and look for CloudTrail API calls targeting it.

First, extract the affected resource IDs from CSPM alerts:

```spl
index=security_labs sourcetype=cspm:alerts severity=CRITICAL status=OPEN
| fields resource_id
| dedup resource_id
```

Then check CloudTrail for any calls referencing those resources. In a production environment you would use a subsearch or lookup to join these automatically. For this lab, try a manual example:

Suppose `resource_id` is an S3 bucket ARN like `arn:aws:s3:::my-exposed-bucket`. Search for API calls against it:

```spl
index=security_labs sourcetype=aws:cloudtrail
| search requestParameters.bucketName="my-exposed-bucket"
| table _time, eventName, userIdentity.arn, sourceIPAddress, errorCode
| sort _time
```

Activity like `GetObject`, `ListObjects`, or `PutBucketPolicy` against a bucket flagged as publicly exposed is a significant signal.

---

## Step 4: Automated Correlation Search

This search joins CSPM alerts to CloudTrail events in a single SPL pipeline using a subsearch. It finds CloudTrail events for any resource currently flagged as CRITICAL.

```spl
index=security_labs sourcetype=aws:cloudtrail
[ search index=security_labs sourcetype=cspm:alerts severity=CRITICAL status=OPEN
  | fields resource_id
  | rename resource_id as requestParameters.bucketName
  | return 20 requestParameters.bucketName ]
| table _time, eventName, userIdentity.arn, sourceIPAddress
| sort _time
```

This is a simplified version of the pattern. Production implementations typically use Splunk ES correlation searches or lookup-based joins for performance at scale.

---

## Step 5: Build an Alert Summary Panel

Add a panel to the dashboard from Lab 04:

```spl
index=security_labs sourcetype=cspm:alerts status=OPEN
| stats count as open_findings by severity, resource_type
| eval priority_score=case(
    severity=="CRITICAL", count*10,
    severity=="HIGH", count*5,
    severity=="MEDIUM", count*2,
    true(), count*1
  )
| sort -priority_score
| table severity, resource_type, open_findings, priority_score
```

---

## Step 6: CSPM to MITRE ATT&CK Mapping

The alerts in the sample data include rule names that map to MITRE ATT&CK for Cloud techniques. This table shows the mapping for the rules in the sample:

| Rule Name | MITRE Technique | Tactic |
|-----------|----------------|--------|
| S3 bucket publicly accessible | T1530 – Data from Cloud Storage | Collection |
| IAM role with wildcard permissions | T1078.004 – Cloud Accounts | Persistence |
| CloudTrail logging disabled | T1562.008 – Disable Cloud Logs | Defense Evasion |
| Security group allows unrestricted SSH | T1021.004 – Remote Services | Lateral Movement |
| Root account used | T1078.004 – Cloud Accounts | Initial Access |

Including this mapping in alerts significantly speeds up triage.

---

## What This Demonstrates to a Client

When showing this work, the talking points are:

1. You understand both the misconfiguration detection layer (CSPM) and the activity monitoring layer (SIEM) and can operate across both
2. You can write searches that correlate posture findings with live activity — not just report one or the other
3. You can structure data from different tools (Wiz, Prisma, CloudTrail) into a coherent investigation workflow

---

## Next Steps (Roadmap)

Lab 06 will extend this to detect specific IAM misconfiguration patterns — overly permissive roles, unused credentials, and privilege escalation paths — entirely through SPL and CloudTrail analysis.
