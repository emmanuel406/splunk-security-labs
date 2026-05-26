# Lab 03: SPL Fundamentals for Security

**Level:** Beginner–Intermediate  
**Time:** 60–90 minutes  
**Prerequisite:** Labs 01 and 02 completed (data already indexed)

---

## What You Will Do

Work through the core SPL commands used most frequently in security investigations and detection engineering. Each section introduces a command, explains what it does, and applies it to the cloud log data from Labs 01 and 02.

---

## The SPL Mental Model

![SPL pipeline explainer](../../assets/screenshots/lab-03-spl-pipeline-explainer.png)


Every SPL search is a pipeline. Data flows left to right through a series of commands separated by `|`. The first segment retrieves events from an index; every command after it transforms, filters, or aggregates the data.

```
index=security_labs sourcetype=aws:cloudtrail
| where errorCode!=""
| stats count by userIdentity.arn, errorCode
| sort -count
```

Read this as: get all CloudTrail events, keep only the ones with an error, count them grouped by identity and error type, show highest counts first.

---

## Section 1: Filtering

### `search`

Filters events by keyword or field value. Most useful mid-pipeline.

```spl
index=security_labs sourcetype=aws:cloudtrail
| search eventName="ConsoleLogin"
```

### `where`

Evaluates a condition. More powerful than search for comparisons and functions.

```spl
index=security_labs sourcetype=aws:cloudtrail
| where isnotnull(errorCode)
```

### `dedup`

Removes duplicate events based on one or more fields.

```spl
index=security_labs sourcetype=aws:cloudtrail
| dedup userIdentity.arn
```

---

## Section 2: Aggregation

### `stats`

The workhorse aggregation command. Computes counts, sums, averages, and more.

Count events by event type:
```spl
index=security_labs sourcetype=aws:cloudtrail
| stats count by eventName
| sort -count
```

Count distinct source IPs per user:
```spl
index=security_labs sourcetype=aws:cloudtrail
| stats dc(sourceIPAddress) as unique_ips by userIdentity.arn
| sort -unique_ips
```

A user appearing from many distinct IPs in a short window is a useful detection signal.

### `timechart`

Like stats but buckets results by time. Essential for dashboards.

```spl
index=security_labs sourcetype=aws:cloudtrail
| timechart span=1h count by eventName
```

---

## Section 3: Shaping Output

### `table`

Selects which fields to display and in what order.

```spl
index=security_labs sourcetype=aws:cloudtrail
| table _time, eventName, userIdentity.arn, sourceIPAddress, errorCode
```

### `rename`

Makes field names more readable.

```spl
index=security_labs sourcetype=aws:cloudtrail
| table _time, eventName, userIdentity.arn, sourceIPAddress
| rename userIdentity.arn as identity, sourceIPAddress as source_ip
```

### `eval`

Creates new fields or transforms existing ones.

Flag events with errors:
```spl
index=security_labs sourcetype=aws:cloudtrail
| eval is_error=if(isnotnull(errorCode), "yes", "no")
| stats count by is_error
```

---

## Section 4: Field Extraction

### `rex`

Extracts fields using regex. Useful when Splunk has not auto-extracted a field you need.

```spl
index=security_labs sourcetype=linux_secure "Failed password"
| rex "for (?P<failed_user>\S+) from (?P<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by failed_user, src_ip
| sort -count
```

### `spath`

Extracts fields from JSON or XML. Useful when working with raw cloud log JSON.

```spl
index=security_labs sourcetype=aws:cloudtrail
| spath output=account_id path=userIdentity.accountId
| table _time, account_id, eventName
```

---

## Section 5: Lookups

Lookups let you enrich events by joining against a CSV or KV store. This is how you would add context like "is this IP known malicious" or "is this user a privileged account."

Create a simple lookup file `privileged_accounts.csv`:
```
identity,role
arn:aws:iam::123456789:user/admin,admin
arn:aws:iam::123456789:role/SecurityAudit,auditor
```

Upload it at Settings > Lookups > Lookup Table Files, then use it:

```spl
index=security_labs sourcetype=aws:cloudtrail
| lookup privileged_accounts.csv identity AS userIdentity.arn OUTPUT role
| where isnotnull(role)
| table _time, userIdentity.arn, role, eventName
```

---

## Section 6: Putting It Together — A Detection Search

This search looks for brute-force patterns in the auth log: more than 5 failed logins from the same IP within 10 minutes.

```spl
index=security_labs sourcetype=linux_secure "Failed password"
| rex "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)"
| bucket _time span=10m
| stats count as attempts by _time, src_ip
| where attempts > 5
| sort -attempts
| table _time, src_ip, attempts
```

This is the pattern used in real detection rules — the only difference in production is that it would be saved as a scheduled search with an alert action.

---

## SPL Quick Reference

| Command | What it does |
|---------|-------------|
| `search` | Filter by keyword or field |
| `where` | Filter by evaluated condition |
| `stats` | Aggregate with functions (count, dc, avg, etc.) |
| `timechart` | Aggregate over time |
| `table` | Choose and order output fields |
| `eval` | Create or transform fields |
| `rex` | Extract fields with regex |
| `spath` | Extract fields from JSON |
| `dedup` | Remove duplicate events |
| `sort` | Order results |
| `lookup` | Enrich with external data |

---

## Done

Move to [Lab 04](../lab-04-security-dashboards/) to turn these searches into a working dashboard.
