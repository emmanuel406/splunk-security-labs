# Lab 01: Getting Started with Splunk Free

**Level:** Beginner  
**Time:** 30–45 minutes  
**Splunk licence needed:** No (Free tier)

---

## What You Will Do

Install Splunk Enterprise on a local machine using the free licence, create your first index, ingest a sample log file, and run your first SPL search. By the end you will understand how Splunk receives, stores, and searches data.

---

## Prerequisites

- A laptop or VM running Windows, macOS, or Linux
- At least 4GB RAM free
- ~2GB disk space
- No prior Splunk experience needed

---

## Step 1: Download and Install Splunk

1. Go to https://www.splunk.com/en_us/download/splunk-enterprise.html
2. Register for a free account if you do not have one
3. Download the installer for your OS
4. Run the installer and accept the default paths
5. Set an admin username and password when prompted — note these down
6. Splunk will start automatically and open at `http://localhost:8000`

The free licence allows 500MB of data ingestion per day, which is more than enough for all labs in this repo.

---

## Step 2: Create an Index

Splunk stores data in indexes. Think of an index as a database table — you decide what data goes where.

1. Log in at `http://localhost:8000`
2. Navigate to Settings > Indexes
3. Click New Index
4. Set the Index Name to `security_labs`
5. Leave all other settings as default and click Save

---

## Step 3: Ingest a Sample Log File

The sample data for this lab is in [../../sample-data/lab01-sample-auth.log](../../sample-data/lab01-sample-auth.log). This is a synthetic Linux auth log with a mix of successful logins, failed logins, and sudo events.

To ingest it:

1. In Splunk, go to Settings > Add Data
2. Choose Upload (for a one-time file ingest)
3. Select the `lab01-sample-auth.log` file
4. On the Input Settings screen, set the index to `security_labs`
5. Set the sourcetype to `linux_secure`
6. Click Review, then Submit

Splunk will index the file. You will be taken to the search screen.

---

## Step 4: Run Your First Search

In the search bar, run:

```spl
index=security_labs sourcetype=linux_secure
```

You should see events appear in the timeline and list below. Each row is one log line, parsed into fields by Splunk.

Try narrowing the search:

```spl
index=security_labs sourcetype=linux_secure "Failed password"
```

This returns only failed authentication attempts.

---

## Step 5: Explore Fields

On the left panel you will see Interesting Fields — Splunk has automatically extracted fields like `user`, `src_ip`, and `action`. Click any field to see the top values.

Click the `user` field to see which accounts had the most activity in this sample.

---

## Key SPL Concepts Introduced

`index=` — specifies which index to search  
`sourcetype=` — filters by the type of data (how Splunk parsed it)  
Free-text search — any term in quotes searches across the raw event  
Fields panel — Splunk auto-extracts fields from known sourcetypes

---

## What to Try Next

Run this search to count failed logins by user:

```spl
index=security_labs sourcetype=linux_secure "Failed password"
| rex "for (?P<failed_user>\S+) from"
| stats count by failed_user
| sort -count
```

Do not worry if this looks complex — Lab 03 covers SPL in detail. For now just run it and observe the output.

---

## Done

Move to [Lab 02](../lab-02-cloud-logs-ingestion/) to start working with real cloud log formats.
