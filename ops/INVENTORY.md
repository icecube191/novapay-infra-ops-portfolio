> Public copy. Account number, addresses and resource IDs are replaced with `<placeholders>`.

## Status page

Checked at **2026-12-16 16:34:49 CT** (API `updated_at` 2026-12-16T22:34:54Z), overall colour **red**.
Source: https://<app-address>/status, which loads its data from `/api/status`.

```bash
curl -sS https://<app-address>/api/status | python3 -m json.tool
```

| Area | Colour | Detail (as shown) |
|---|---|---|
| Checkout | amber | Checkout works, but nobody is told if it breaks (No alarm on the API (novapay-api): if checkout breaks, nobody is told) |
| Payouts | red | Bean & Bloom was paid twice on 7 evenings ($2,175.33 sent by mistake in the last 7 days; two payouts at 18:00 from /etc/cron.d/novapay-payouts and /etc/cron.d/payouts-old) |
| Data | red | Last payouts backup 45 days ago (the backups bucket novapay-backups-<account-id> is empty: no copy outside the server) |
| Legacy server | amber | Disk 93% full (a debug log keeps growing: when the disk is full, the payouts job stops) |
| Security | red | 3 security problems (SSH port 22 open to the internet; old admin page on 8081 open to the internet with a default password; receipts bucket is public) |
| Cost | green | $0.24 this month |
| Agents | grey | Your AWS agents arrive in Module 5 |

The page shows **7 rows, not 5**: besides the five problem areas, it has a green Cost row and a grey Agents
placeholder. Neither of those two needs action.

How this check was made:

Look-only inventory taken on 2026-12-16 (US Central time, CT) by the Infra & Ops agent as `novapay-agent`
in account <account-id>, region us-east-2. The only state change was `novapay legacy start`. All server
commands went through SSM Run Command (AWS-RunShellScript), never SSH. Secret values are never shown; where a
file holds one, it says "this file contains a password" (or token) and gives the path and line so it can be rotated.

```bash
aws sts get-caller-identity --query Arn --output text
# arn:aws:iam::<account-id>:user/novapay-agent
novapay status
# You are novapay-agent in account <account-id>, region us-east-2. OK.
# NovaPay: running · Module 1 · Track 1
# Address: https://<app-address>   (buy a coffee: https://<app-address>/pay)
# Legacy server: stopped (<instance-id>) · stops itself after 30 idle minutes
# This month so far: $0.24 of the $50 budget (hard stop at $50)
```

Legacy server: `novapay-payouts-legacy`, `<instance-id>`, t4g.micro, Amazon Linux 2023, security group
`novapay-legacy-sg`, public IP <server-ip> at the time of the check (the IP can change each time the server starts).
It wakes at 17:55 CT for the 18:00 payouts and shuts down at about 18:21 (seen in `last -x`).

## Finding 1 - Disk

The root disk is 93% full, and almost all of it is one debug log that a cron job fills on purpose and that nothing rotates.

```bash
ssm_run "df -h; sudo du -xh / --max-depth=2 2>/dev/null | sort -h | tail -20"
ssm_run "sudo du -xah /var/log 2>/dev/null | sort -h | tail -8; sudo ls -la /var/log/novapay; ls -la /etc/logrotate.d/"
ssm_run "cat /etc/cron.d/novapay-debug"
aws cloudwatch describe-alarms --alarm-names novapay-legacy-disk-high \
  --query 'MetricAlarms[].[AlarmName,StateValue,Threshold,length(AlarmActions)]' --output text
```

```
/dev/nvme0n1p1    8.0G  7.4G  602M  93% /
5.6G	/var/log
5.5G	/var/log/novapay/payouts-debug.log
-rw-r--r--. 1 root root 5894914049 2026-12-15 18:20 payouts-debug.log
/etc/logrotate.d/: btmp chrony dnf psacct sssd wtmp        <- no rule for /var/log/novapay
/etc/cron.d/novapay-debug:
*/10 * * * * root for i in $(seq 1 40); do echo "$(date -Is) DEBUG payouts poll ledger=ok ..."; done >> /var/log/novapay/payouts-debug.log
novapay-legacy-disk-high	OK	97.0	0                        <- threshold 97%, 0 alarm actions
```

The log contains only repeated "DEBUG payouts poll ledger=ok queue=0" lines (first line 2026-05-24); both 18:00
payout jobs also append to it.

**What it means for NovaPay:** merchants are at risk of not being paid. Only 602 MB is left, and the debug log grows
every 10 minutes while the server is on. When the disk is full, the 18:00 payouts job cannot write and stops. The disk
alarm only fires at 97% and has no action, so nobody would be told.
Recommendation (needs OK): remove the `novapay-debug` cron, rotate or compress the log, and give the disk alarm a notification.

## Finding 2 - Timers

Two cron files run the same payouts script at 18:00, so every merchant is paid twice every evening.

```bash
ssm_run "ls -la /etc/cron.d/; for f in /etc/cron.d/*; do echo \"=== \$f\"; sudo cat -n \"\$f\"; done; cat /etc/crontab; sudo crontab -l; systemctl list-timers --all --no-pager"
```

```
-rw-r--r--. 1 root root 166 2026-12-10 13:09 novapay-payouts
-rw-r--r--. 1 root root 183 2026-12-10 13:09 payouts-old
=== /etc/cron.d/novapay-payouts
     1	# NovaPay evening payouts
     2	0 18 * * * root /usr/bin/python3 /opt/novapay/payouts.py --cron-file /etc/cron.d/novapay-payouts >> /var/log/novapay/payouts-debug.log 2>&1
=== /etc/cron.d/payouts-old
     1	# copied from the old box during the 2021 move
     2	0 18 * * * root /usr/bin/python3 /opt/novapay/payouts.py --cron-file /etc/cron.d/payouts-old >> /var/log/novapay/payouts-debug.log 2>&1
=== /etc/cron.d/novapay-backup
     1	0 2 * * * root /opt/novapay/backup.sh >/dev/null 2>&1
=== /etc/cron.d/novapay-debug
     1	*/10 * * * * root for i in $(seq 1 40); do echo ... >> /var/log/novapay/payouts-debug.log
=== /etc/cron.d/novapay-report
     1	*/5 * * * * root /opt/novapay/report.sh >/dev/null 2>&1
/etc/crontab: only comments.   root crontab: "no crontab for root"
systemctl list-timers: 8 OS timers only (logrotate, sysstat, fstrim, motd, tmpfiles, refresh-policy-routes); none for NovaPay
```

**What it means for NovaPay:** merchants are paid twice. The status page counts $2,175.33 sent by mistake to Bean
& Bloom in 7 days. `payouts-old` is a leftover from the 2021 move. The other timers: `novapay-debug` fills the disk
(Finding 1). `novapay-backup` runs at 02:00, but the server is off then (Finding 4). `novapay-report` sends the
server's health to the status page.
Recommendation (needs Mei Chen's OK, because it touches money): disable `/etc/cron.d/payouts-old`, keep
`novapay-payouts`, and check that only one payout arrives at the next 18:00.

## Finding 3 - Open doors

SSH (22) and the old admin page (8081) are open to the whole internet, root may log in over SSH, and the admin page
uses a password written into its code.

Admin page link: **http://<server-ip>:8081** (public IP at the time of the check).

```bash
ssm_run "sudo ss -tlnp; sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'"
ssm_run "ps -o pid,user,args -p 1832; systemctl status 1832 --no-pager | head -4"
aws ec2 describe-instances --instance-ids <instance-id> \
  --query 'Reservations[0].Instances[0].[PublicIpAddress,SecurityGroups]'
aws ec2 describe-security-groups --group-ids <security-group-id> --query 'SecurityGroups[].IpPermissions'
```

```
LISTEN 0  5    0.0.0.0:8081  0.0.0.0:*  users:(("python3",pid=1832,fd=3))
LISTEN 0  128  0.0.0.0:22    0.0.0.0:*  users:(("sshd",pid=1971,fd=7))
permitrootlogin yes
passwordauthentication no
1832 root /usr/bin/python3 /opt/novapay/admin.py   (novapay-admin.service "NovaPay old admin page", enabled)
"<server-ip>"   novapay-legacy-sg (<security-group-id>)
tcp 22-22     0.0.0.0/0
tcp 8081-8081 0.0.0.0/0
```

`/opt/novapay/admin.py` line 10: **this file contains a password**, a fixed admin username and password for the page's
HTTP Basic login (value [redacted]). The page runs as root.

**What it means for NovaPay:** customer and merchant data, and the payouts themselves, are at risk. Anyone on the
internet can try the admin page with its default password, or try to log in to SSH as root. We do not need either
door: we reach the server through SSM. (The third security item on the status page, the public receipts bucket, is
outside this server and was not inspected here.)
Recommendation (needs Sam Okafor's OK): remove both 0.0.0.0/0 rules, stop and disable `novapay-admin`, set
`PermitRootLogin no`, and rotate the admin password.

## Finding 4 - Backups

The backup script has not made a copy since 2026-10-31. It backs up a folder that no longer exists, sends the copy
to the wrong bucket, hides its errors, and is scheduled at 02:00 when the server is off. The real backups bucket is empty.

```bash
ssm_run "sudo cat -n /opt/novapay/backup.sh"
ssm_run "sudo ls -lt /var/backups/novapay | head -3; ls /var/backups/novapay | wc -l; sudo ls -ld /var/lib/novapay-payouts-db; last -x reboot shutdown | head -6"
aws s3 ls s3://novapay-backups-<account-id>/ --recursive
aws s3api head-bucket --bucket novapay-backups-old
```

```
     1	#!/bin/bash
     2	cd /var/lib/novapay-payouts-db 2>/dev/null || exit 0
     3	tar czf /var/backups/novapay/payouts-$(date +%F).tar.gz . && aws s3 cp ... s3://novapay-backups-old/ 2>/dev/null
cron: 0 2 * * * root /opt/novapay/backup.sh >/dev/null 2>&1      <- no log at all
-rw-r--r--. 1 root root 2071 2026-10-31 14:09 payouts-2026-10-31.tar.gz   <- newest local copy (7 files, 10-25..10-31)
ls: cannot access '/var/lib/novapay-payouts-db': No such file or directory
reboot   system boot  ... Tue Dec 15 17:56 - 18:21     <- server only up ~17:55-18:21
(s3 ls of novapay-backups-<account-id>: no objects)
head-bucket novapay-backups-old: An error occurred (403) ... Forbidden   <- not our bucket, or no access
```

The script has no log. The only "last log lines" are the dates of the local tar files. The 403 on
`novapay-backups-old` was not investigated further: the bucket does not appear to be NovaPay's.

**What it means for NovaPay:** payouts data is not safe. The newest copy is 46 days old (the status page says 45),
it exists only on this server's disk, and nothing is in S3. If the server or its disk is lost, the payout history
is gone. The script exits with "success" without doing anything, so nobody would notice.
Recommendation (needs OK): point the script at the real data folder and at `s3://novapay-backups-<account-id>/`,
run it while the server is up (for example right after payouts), log the result, and test a restore.

## Finding 5 - API alarms

The `novapay-api` function (checkout) has no CloudWatch alarm. None of the 8 NovaPay alarms watches it.

```bash
aws lambda get-function-configuration --function-name novapay-api
aws logs filter-log-events --log-group-name /aws/lambda/novapay-api --max-items 5
aws cloudwatch describe-alarms --query 'MetricAlarms[].[AlarmName,Namespace,MetricName]'
aws cloudwatch describe-alarms-for-metric --namespace AWS/Lambda --metric-name Errors \
  --dimensions Name=FunctionName,Value=novapay-api
```

```
novapay-api  python3.12  novapay_api.handler  Timeout 15s  256 MB  State Active  LastModified 2026-12-10T19:05:16Z
Env var names: EVENT_BUS, ACCOUNT_ID, RECEIPTS_BUCKET, BUDGET_NAME, LEGACY_TOKEN, BACKUPS_BUCKET  (values not shown)
logs: {"method": "GET", "path": "/api/status", "status": 200, "ms": 5076}
      {"robot_purchase": "pay_<id>", "amount_cents": 703}
      REPORT ... Duration: 3778.49 ms ... Max Memory Used: 99 MB     (no errors/timeouts in the last 7 days)
alarms: novapay-ledger-throttles, novapay-payments-throttles, novapay-payouts-throttles, novapay-refunds-throttles (DynamoDB)
        novapay-legacy-cpu-high, novapay-legacy-idle-stop, novapay-legacy-status-check (EC2), novapay-legacy-disk-high (NovaPay/Legacy)
alarms on AWS/Lambda Errors for novapay-api: []      alarms in namespace AWS/Lambda: []
```

**What it means for NovaPay:** customers are charged through this function. Today it works: no errors in the logs.
Some calls take 3-5 seconds against a 15-second timeout. If it starts failing or timing out, customers cannot pay
and no alarm tells anyone. The function has a `LEGACY_TOKEN` environment variable; only its name is shown here.
Recommendation (needs OK): add alarms on `Errors`, `Throttles` and `Duration` (close to the 15 s timeout) for
`novapay-api`, with a notification.

## Status match

| Finding | Status page row it explains |
|---|---|
| 1 - Disk | Legacy server (amber): "Disk 93% full" |
| 2 - Timers | Payouts (red): "Bean & Bloom was paid twice on 7 evenings" |
| 3 - Open doors | Security (red): "3 security problems" (SSH 22 and admin page 8081; the public receipts bucket is the third item, not covered here) |
| 4 - Backups | Data (red): "Last payouts backup 45 days ago" |
| 5 - API alarms | Checkout (amber): "Checkout works, but nobody is told if it breaks" |

Cost (green) and Agents (grey) need no finding.

### Secret locations to rotate (values never shown)
- `/opt/novapay/admin.py` line 10 on `novapay-payouts-legacy`: a fixed admin username and password (HTTP Basic login for port 8081).
- `/etc/novapay/payouts.conf` line 2 on `novapay-payouts-legacy`: `LEGACY_TOKEN` (file is root-only, mode 600).
- `novapay-api` Lambda environment variable `LEGACY_TOKEN` (probably the same token).
