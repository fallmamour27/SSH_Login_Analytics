# SSH Login Analytics with Splunk

## Goal
Analyze OpenSSH logs to monitor login activity, detect failed attempts, and visualize trends for security insights.

## Tools
- Splunk Enterprise
- Regex for field extraction
- Dashboards for data visualization

## Project Steps
1. Created custom index (`ssh_logs`) and sourcetype (`openssh_log`)
2. Ingested 4000 OpenSSH log events
3. Extracted fields using regex:
   - `action` → Accepted / Failed
   - `user` → SSH username
   - `ip` → Source IP
4. Built a recruiter-ready dashboard with four panels:
   - Failed Logins by User (bar chart)
   - Login Attempts Over Time (line chart)
   - Top IPs by Login Attempts (table/bar chart)
   - Success vs Failure Ratio (pie chart)
5. Added interactivity: time picker, optional filters by `user` and `ip`

## Sample Searches
See `searches.md` for queries used in dashboard panels.

## Skills Demonstrated
- Log ingestion & indexing
- Field extraction using regex
- Dashboard creation & visualization
- Security monitoring & analytics
- Interactive Splunk dashboards

## Dashboard Screenshot
![SSH Dashboard](dashboard.png)

## Optional Enhancements
- Ingest multiple log types (Linux syslogs, Windows events)
- Add alerts for suspicious activity
- Integrate AWS or cloud logs for multi-cloud security demo
