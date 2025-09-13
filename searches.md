1. Show all events:
index=ssh_logs sourcetype=openssh_log | table _time action user ip

2. Failed logins by user:
index=ssh_logs sourcetype=openssh_log action=Failed | stats count by user | sort -count

3. Login attempts over time:
index=ssh_logs sourcetype=openssh_log | timechart count by action

4. Top IPs by login attempts:
index=ssh_logs sourcetype=openssh_log | stats count by ip | sort -count

5. Success vs failure ratio:
index=ssh_logs sourcetype=openssh_log | stats count by action

