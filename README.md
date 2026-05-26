# Lab 01: Buttercake Enterprise — Web Log Analysis & Dashboard Build

**Level:** Beginner  
**Time:** 60–90 minutes  
**Splunk licence needed:** No (Free tier)  
**Prerequisite:** Lab 01 completed (Splunk installed and running)

---

## Scenario

buttercake Enterprise is an online clothing retailer. You have been given access to their web server logs. Three internal teams each need answers from the same dataset — the IT Operations team, the DevOps team, and the Business Analytics team. Your job is to build the searches and a shared dashboard that answers all three.

This mirrors a real engagement pattern: one data source, multiple stakeholders, one Splunk app delivering value to all of them.

---

## Step 1: Create the Splunk App

1. Go to Apps > Manage Apps > Create App
2. Name: `buttercake Enterprise`, Folder: `buttercake_enterprise`, Version: `1.0`
3. Save — you will now see the app in the Apps menu

---

## Step 2: Add the Data

Upload `sample-data/buttercake-access.log` via Settings > Add Data > Upload. Set sourcetype to `access_combined`, index to `main`.

![Data ingest success screen](../../assets/screenshots/lab-02-step2-data-ingest.png)

Confirm ingest with a basic search:

```spl
index=main sourcetype=access_combined
| head 10
```

![First search results](../../assets/screenshots/lab-02-step4-first-search.png)

---

## Step 3: IT Operations Team — Requests Over Time by Status

The IT Ops team wants to see server request volume over time split by HTTP status code.

```spl
index=main sourcetype=access_combined
| timechart count by status limit=10
```

![IT Ops timechart solution](../../assets/screenshots/lab-02-step3-itops-timechart.png)

Save as a panel to a new dashboard named `buttercake Enterprise`. Panel title: `IT Ops Web Server Status Codes Over Time`. Visualisation: Line or Area Chart.

---

## Step 4: DevOps Team — OS Distribution and Failures

The OS is embedded in the `useragent` field and needs to be extracted as a new field.

### Step 4a: Extract the OS Field

Use the Field Extractor (Event Actions > Extract Fields > Regular Expression) or use `rex` inline:

![Field extraction steps](../../assets/screenshots/lab-02-step4b-field-extraction.png)

```spl
index=main sourcetype=access_combined
| rex field=useragent "\((?P<os>[^;)]+)"
| stats count as requests, dc(clientip) as unique_visitors by os
| sort -requests
```

### Step 4b: OS Distribution Bar Chart

![OS bar chart saved to dashboard](../../assets/screenshots/lab-02-step4c-os-barchart.png)

Save as: `DevOps Most Popular Operating Systems` — Bar Chart.

### Step 4c: Failures by OS Over Time

```spl
index=main sourcetype=access_combined status>=400
| rex field=useragent "\((?P<os>[^;)]+)"
| timechart count by os limit=5
```

![Failures by OS timechart](../../assets/screenshots/lab-02-step4d-failures-timechart.png)

Save as: `DevOps Web Browsers with Most Failures` — Area Chart.

---

## Step 5: Business Analytics Team — Lost Revenue

### Step 5a: Preview the Product Lookup

Upload `lookups/product_codes.csv` via Settings > Lookups > Lookup Table Files, then preview it:

```spl
| inputlookup product_codes.csv
```

![Inputlookup result showing product names and prices](../../assets/screenshots/lab-02-step5b-inputlookup-result.png)

### Step 5b: Lost Revenue Single Value KPI

```spl
index=main sourcetype=access_combined action=purchase status>=400
| lookup product_codes.csv product_id
| stats sum(product_price) as lost_revenue
```

![Lost revenue single value panel](../../assets/screenshots/lab-02-step5d-lost-revenue-single.png)

Save as: `Business Analytics Lost Revenue` — Single Value visualisation.

### Step 5c: Lost Revenue Over Time

```spl
index=main sourcetype=access_combined action=purchase status>=400
| lookup product_codes.csv product_id
| timechart sum(product_price) as lost_revenue
```

---

## Step 6: Security and Fraud — Customer Locations Map

```spl
index=main sourcetype=access_combined
| iplocation clientip
| geostats count by Country
```

![iplocation and geostats command explainer](../../assets/screenshots/lab-02-iplocation-explainer.png)

Switch the visualisation to **Cluster Map** after running the search.

![Geo map cluster view with save panel dialog](../../assets/screenshots/lab-02-geo-map-save.png)

Save as: `Security and Fraud Customer Locations` — Cluster Map.

---

## Final Dashboard

After adding all panels your buttercake Enterprise dashboard looks like this:

![Completed buttercake Enterprise dashboard](../../assets/screenshots/lab-02-dashboard-overview.png)

The final dashboard shows £1,045.64 in lost revenue, Windows as the most popular OS, and the full timechart of web browser failures — all from a single web access log source.

---

## Key Concepts Covered

`timechart` — time series aggregation for operational dashboards  
`stats` with `sum` and `dc` — aggregating numeric fields for business metrics  
`rex` — field extraction from unstructured strings like user agents  
`inputlookup` — previewing a lookup file  
`lookup` — enriching events with external CSV data  
`iplocation` — enriching IPs with geographic data on the fly  
`geostats` — aggregating geo data for map visualisations  
Single Value panel — presenting a KPI as a headline number with trend  

---

## How This Applies to Cloud Security

`lookup` against a CSV of known-bad IPs or compromised accounts is how you enrich CloudTrail or Azure Activity logs with threat intelligence.

`iplocation` against `sourceIPAddress` in CloudTrail catches API calls from unexpected countries — a strong signal for credential compromise.

`timechart` on API error rates by identity is how you detect brute-force credential stuffing against cloud management APIs.

`rex` is how you pull structured data out of cloud log fields that Splunk has not auto-parsed.

---

## Done

Move to [Lab 03](../lab-03-spl-fundamentals/) to go deeper on SPL.
