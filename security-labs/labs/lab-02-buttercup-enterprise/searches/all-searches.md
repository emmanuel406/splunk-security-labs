# Lab 02 — Buttercup Enterprise: Saved Searches Reference

Copy and run these searches in Splunk. Each one maps to a dashboard panel.
All searches assume index=main and sourcetype=access_combined.

---

## IT Operations Team

### Web Requests Over Time by Status

```spl
index=main sourcetype=access_combined
| timechart count by status limit=10
```

Visualisation: Line Chart or Area Chart
Panel title: Web Requests Over Time by Status

---

## DevOps Team

### Most Popular Operating Systems

```spl
index=main sourcetype=access_combined
| rex field=useragent "\((?P<os>[^;)]+)"
| stats count as requests, dc(clientip) as unique_visitors by os
| sort -requests
```

Visualisation: Bar Chart
Panel title: Most Popular Operating Systems

### Web Failures by OS Over Time

```spl
index=main sourcetype=access_combined status>=400
| rex field=useragent "\((?P<os>[^;)]+)"
| timechart count by os limit=5
```

Visualisation: Area Chart
Panel title: Web Failures by OS Over Time

---

## Business Analytics Team

### Preview the Product Lookup

```spl
| inputlookup product_codes.csv
```

Run this standalone to confirm the lookup loaded. Not saved as a panel.

### Failed Purchases with Product Detail

```spl
index=main sourcetype=access_combined action=purchase status>=400
| lookup product_codes.csv product_id
| table _time, clientip, product_id, product_name, product_price, status
```

Run this to investigate individual failed purchase events. Not saved as a panel.

### Lost Revenue — Single Value KPI

```spl
index=main sourcetype=access_combined action=purchase status>=400
| lookup product_codes.csv product_id
| stats sum(product_price) as lost_revenue
```

Visualisation: Single Value
Panel title: Business Analytics — Lost Revenue

### Lost Revenue Over Time

```spl
index=main sourcetype=access_combined action=purchase status>=400
| lookup product_codes.csv product_id
| timechart sum(product_price) as lost_revenue
```

Visualisation: Line Chart
Panel title: Lost Revenue Over Time

---

## Security and Fraud Team

### Customer Locations Map

```spl
index=main sourcetype=access_combined
| iplocation clientip
| geostats count by Country
```

Visualisation: Cluster Map
Panel title: Security and Fraud — Customer Locations

### Purchase Locations with Revenue

```spl
index=main sourcetype=access_combined action=purchase
| iplocation clientip
| lookup product_codes.csv product_id
| stats count as purchases, sum(product_price) as revenue by Country
| sort -purchases
```

Visualisation: Statistics Table
Panel title: Purchases by Country

---

## Notes

- The `rex` field extraction for OS can be saved as a persistent field extraction via Settings > Fields > Field Extractions so you do not need to repeat the `rex` command in every search.
- The `lookup` command requires the lookup file to be registered in Splunk under Settings > Lookups > Lookup Table Files first.
- `iplocation` enriches events in real time — it does not modify the index. Internal RFC1918 IPs (10.x, 192.168.x, 172.16.x) will not resolve to a geolocation.
