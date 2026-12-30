> Public copy. Account number, addresses and resource IDs are replaced with `<placeholders>`.

# Runbook

One card per finding in `ops/INVENTORY.md`. The fixes are for **later**. Each one needs the OK of the person named
in its `Call:` line (POLICY.md section 6) before anyone runs it. Run them one step at a time.

**Before any card:**
- **Region.** Work only in `$AWS_DEFAULT_REGION` (us-east-2 at the time of the inventory).
- **Waking the server.** The legacy server `novapay-payouts-legacy` (`<instance-id>`) is usually off. Wake it
  with `novapay legacy start`, then define `ID` and the `ssm_run` helper from the `ssm-inventory` skill
  (`.claude/skills/ssm-inventory/SKILL.md`). Every server command goes through SSM Run Command. Never use SSH.
- **Payouts window.** Do not change the server between 17:55 and 18:25 CT, while the payouts are running.
- **Secrets.** Never print a secret. `/opt/novapay/admin.py` contains a password. `/etc/novapay/payouts.conf` contains
  a token. Do not `cat` either file.

---

## Card 1 - Disk

**Symptom:** The status page row "Legacy server" is amber and says "Disk 93% full (a debug log keeps growing: when
the disk is full, the payouts job stops)". No alarm reaches a person: `novapay-legacy-disk-high` only fires at 97%
and has 0 alarm actions.

**Confirm:** (read-only)
```bash
ssm_run "df -h /"                                                    # Use% for / (93% in the inventory)
ssm_run "sudo ls -la /var/log/novapay; ls -la /etc/logrotate.d/"     # payouts-debug.log size; no rule for /var/log/novapay
ssm_run "cat /etc/cron.d/novapay-debug"                              # the */10 cron that writes 40 DEBUG lines each time
aws cloudwatch describe-alarms --alarm-names novapay-legacy-disk-high \
  --query 'MetricAlarms[].[AlarmName,StateValue,Threshold,length(AlarmActions)]' --output text
```
The problem is confirmed if `/` is 90% or more full, `payouts-debug.log` is several GB, `/etc/logrotate.d/` has no
NovaPay rule, and the alarm shows `97.0  0`.

**Safe fix:** (later, after the OK. Finish well before 17:55 CT, never during the 17:55-18:25 CT payouts window.
Before **each** step, run `ssm_run "df -h /"` and stop if Use% is higher than at the start. Steps 2 and 3 write
nothing new to the local disk: they stream straight to the backups bucket, so first run the bucket checks from
Card 4 step 1 (public access blocked, encryption on). If an upload fails, stop and do not truncate.)
1. Turn off the cron that fills the disk. Move the file out of `/etc/cron.d` instead of deleting it:
   `ssm_run "sudo mkdir -p /root/cron-disabled && sudo mv /etc/cron.d/novapay-debug /root/cron-disabled/"`
   *Undo:* `sudo mv /root/cron-disabled/novapay-debug /etc/cron.d/`
2. Keep the real payout output. Both 18:00 payout jobs also write to this log, so save every line that is not
   DEBUG noise before you shrink it. Stream it, compressed, straight to the backups bucket (no local copy):
   `ssm_run "set -o pipefail; sudo grep -v 'DEBUG payouts poll' /var/log/novapay/payouts-debug.log | gzip -c | aws s3 cp - s3://novapay-backups-<account-id>/logs/payouts-output-$(date +%F).log.gz --sse AES256"`
   Then check the object exists with a non-zero size:
   `aws s3 ls s3://novapay-backups-<account-id>/logs/`
3. Stream a compressed copy of the whole log to the backups bucket, test it, then empty the file in place. Use
   `truncate`, not `rm`, because cron keeps the file open for appending. Nothing is written to the local disk.
   Check `df -h /` again before this step:
   `ssm_run "set -o pipefail; sudo gzip -c /var/log/novapay/payouts-debug.log | aws s3 cp - s3://novapay-backups-<account-id>/logs/payouts-debug-$(date +%F).log.gz --sse AES256 && aws s3 cp s3://novapay-backups-<account-id>/logs/payouts-debug-$(date +%F).log.gz - | gzip -t && sudo truncate -s 0 /var/log/novapay/payouts-debug.log"`
   *Undo:* do not unpack 5.5 GB back onto the disk. The full copy stays in S3; read what you need from it as a
   stream, for example `aws s3 cp s3://novapay-backups-<account-id>/logs/payouts-debug-<date>.log.gz - | gunzip -c | grep -c <pattern>`.
4. Add a log rotation rule so this cannot happen again. Write `/etc/logrotate.d/novapay` with
   `/var/log/novapay/*.log { daily rotate 7 compress missingok notifempty copytruncate maxsize 100M }`, then do a
   dry run with `sudo logrotate -d /etc/logrotate.d/novapay`.
   *Undo:* `sudo rm /etc/logrotate.d/novapay`.
5. Make the disk alarm reach a person. Save the current settings first:
   `aws cloudwatch describe-alarms --alarm-names novapay-legacy-disk-high > disk-alarm-before.json`.
   Then run `aws cloudwatch put-metric-alarm` with the same metric, namespace and dimensions, a lower threshold
   (for example 80) and `--alarm-actions <SNS topic ARN>`. The inventory does not name a notification topic, so
   agree on one with Priya first.
   *Undo:* run `put-metric-alarm` again with the values saved in `disk-alarm-before.json` (threshold 97.0, no actions).

**Check:**
- `ssm_run "df -h /"` shows a low Use% and several GB free.
- `ssm_run "ls /etc/cron.d/"` no longer lists `novapay-debug`.
- Run `ssm_run "sudo ls -la /var/log/novapay"` twice, more than 10 minutes apart. `payouts-debug.log` should not
  grow by thousands of DEBUG lines between the two runs.
- `describe-alarms` (from Confirm) shows the new threshold and `1` alarm action.
- The `/status` row "Legacy server" is no longer amber and no longer says "Disk 93% full".

**Call:** Priya Raman, Head of Infra & Operations

---

## Card 2 - Double payouts

**Symptom:** The status page row "Payouts" is red and says "Bean & Bloom was paid twice on 7 evenings ($2,175.33
sent by mistake in the last 7 days; two payouts at 18:00 from /etc/cron.d/novapay-payouts and
/etc/cron.d/payouts-old)". That is 217533 cents sent by mistake.

**Confirm:** (read-only)
```bash
ssm_run "ls -la /etc/cron.d/; sudo cat -n /etc/cron.d/novapay-payouts /etc/cron.d/payouts-old"
ssm_run "cat /etc/crontab; sudo crontab -l; systemctl list-timers --all --no-pager"
```
The problem is confirmed if both files contain `0 18 * * * root /usr/bin/python3 /opt/novapay/payouts.py ...` and
no other timer runs payouts. `payouts-old` is the leftover from the 2021 move.

**Safe fix:** (later, after the OK. Do it before 17:55 CT, never during the payouts window)
1. Turn off only the leftover cron. Move it out of `/etc/cron.d` and keep it for undo. Do not touch
   `novapay-payouts` or `/opt/novapay/payouts.py`:
   `ssm_run "sudo mkdir -p /root/cron-disabled && sudo mv /etc/cron.d/payouts-old /root/cron-disabled/payouts-old"`
   cron reads `/etc/cron.d` by itself, so no restart is needed.
   *Undo:* `ssm_run "sudo mv /root/cron-disabled/payouts-old /etc/cron.d/payouts-old"`
2. Do not try to recover the money already paid twice (217533 cents) from the server. Recovering it is a Payments
   decision for Mei Chen.

**Check:**
- `ssm_run "ls -la /etc/cron.d/"` lists `novapay-payouts` and does not list `payouts-old`.
- After the next 18:00 run, `ssm_run "sudo journalctl -u crond --since today --no-pager | grep payouts.py"` shows
  exactly **one** run of `payouts.py`, with `--cron-file /etc/cron.d/novapay-payouts`.
- The next evening, the `/status` row "Payouts" shows no new double payout for Bean & Bloom.

**Call:** Mei Chen, Engineering Manager, Payments (money)

---

## Card 3 - Open ports

**Symptom:** The status page row "Security" is red and says "3 security problems (SSH port 22 open to the internet;
old admin page on 8081 open to the internet with a default password; receipts bucket is public)". This card covers
port 22 and port 8081. The public receipts bucket was not inspected in the inventory and needs its own finding.

**Confirm:** (read-only)
```bash
ssm_run "sudo ss -tlnp; sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'"
ssm_run "systemctl status novapay-admin --no-pager | head -4"
aws ec2 describe-instances --instance-ids <instance-id> \
  --query 'Reservations[0].Instances[0].[PublicIpAddress,SecurityGroups]'
aws ec2 describe-security-groups --group-ids <security-group-id> --query 'SecurityGroups[].IpPermissions'
```
The problem is confirmed if `novapay-legacy-sg` (`<security-group-id>`) has `tcp 22` and `tcp 8081` from
`0.0.0.0/0`, `0.0.0.0:8081` is served by `/opt/novapay/admin.py` running as root, and `permitrootlogin yes`.

**Safe fix:** (later, after the OK. We reach the server through SSM, which needs neither port)
1. Close both doors in the security group:
   `aws ec2 revoke-security-group-ingress --group-id <security-group-id> --protocol tcp --port 22 --cidr 0.0.0.0/0`
   `aws ec2 revoke-security-group-ingress --group-id <security-group-id> --protocol tcp --port 8081 --cidr 0.0.0.0/0`
   *Undo:* never re-open with `0.0.0.0/0`. If access is truly needed, and only with Sam Okafor's OK, allow one
   named address on port 22 only:
   `aws ec2 authorize-security-group-ingress --group-id <security-group-id> --protocol tcp --port 22 --cidr <one named IP>/32`
   Keep port 8081 closed until the admin password (step 4) has been changed.
2. Stop the old admin page and keep it from starting at boot:
   `ssm_run "sudo systemctl disable --now novapay-admin"`
   *Undo:* only after the admin password in `/opt/novapay/admin.py` has been changed (step 4), and with port 8081
   still closed to the internet: `ssm_run "sudo systemctl enable --now novapay-admin"`
3. Stop root logins over SSH. Back up the config, set `PermitRootLogin no`, test the config, then reload:
   `ssm_run "sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak-$(date +%F) && sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config && sudo sshd -t && sudo systemctl reload sshd"`
   *Undo:* copy the `.bak-<date>` file back over `/etc/ssh/sshd_config`, then run `sudo sshd -t && sudo systemctl reload sshd`.
4. Rotate the secrets. Never write their values anywhere:
   - `/opt/novapay/admin.py` line 10 holds a fixed admin username and password. Assume the password is known to
     outsiders and change it, even with the page off.
   - The `LEGACY_TOKEN` in `/etc/novapay/payouts.conf` line 2 and in the `novapay-api` environment variable
     (probably the same token) must also be rotated. Payouts use this token, so do it as **one planned change with
     Mei Chen, finished before 17:55 CT**, in this order:
     a. Create the new token, but keep the old one valid for now.
     b. Store it in SSM Parameter Store as a `SecureString` (or in Secrets Manager) under
        `<parameter name starting with /novapay/>`, tagged `project=novapay` and `managed-by=hand`. Store the
        current token first and the new one second, so the old value stays available as the previous version for
        the undo. Never type or print the value in a command line, a file or the output.
     c. Back up the config without reading it: `ssm_run "sudo cp -p /etc/novapay/payouts.conf /etc/novapay/payouts.conf.bak-$(date +%F)"`.
     d. Update **both places** in the same change: line 2 of `/etc/novapay/payouts.conf` (filled from the parameter,
        not typed) and the `LEGACY_TOKEN` variable of `novapay-api` (keep all its other variables; do not print them).
     e. Lock the file and its backup to root: `ssm_run "sudo chown root:root /etc/novapay/payouts.conf* && sudo chmod 600 /etc/novapay/payouts.conf*"`.
        Check with `ssm_run "sudo stat -c '%U %a %n' /etc/novapay/payouts.conf*"`, which must show `root 600`.
     f. Revoke the old token **only after one payout succeeds** with the new one (the Card 2 Check shows one
        18:00 run of `payouts.py` and the `/status` row "Payouts" shows no new error).
     *Undo (only while the old token is still valid):* copy `payouts.conf.bak-<date>` back over
     `/etc/novapay/payouts.conf`, keep it `root 600`, and set the `novapay-api` variable back from the previous
     version of the parameter.

**Check:**
- `describe-security-groups` (from Confirm) shows no `0.0.0.0/0` rule for port 22 or port 8081.
- `ssm_run "sudo ss -tlnp"` no longer shows `0.0.0.0:8081`.
- `ssm_run "sudo sshd -T | grep -i permitrootlogin"` prints `permitrootlogin no`.
- `aws ssm describe-instance-information --filters "Key=InstanceIds,Values=$ID" --query 'InstanceInformationList[0].PingStatus' --output text`
  still says `Online`.
- The `/status` row "Security" drops from 3 problems to 1 (only the receipts bucket remains).

**Call:** Sam Okafor, Head of Security

---

## Card 4 - Backups

**Symptom:** The status page row "Data" is red and says "Last payouts backup 45 days ago (the backups bucket
novapay-backups-<account-id> is empty: no copy outside the server)".

**Confirm:** (read-only)
```bash
ssm_run "sudo grep -nE '(^|[[:space:]])cd |exit|s3://' /opt/novapay/backup.sh; grep -nE '^[0-9*]' /etc/cron.d/novapay-backup"   # only the cd, exit, s3:// and cron lines; never print the whole script
ssm_run "sudo ls -lt /var/backups/novapay | head -3; sudo ls -ld /var/lib/novapay-payouts-db; last -x reboot shutdown | head -6"
aws s3 ls s3://novapay-backups-<account-id>/ --recursive
```
The problem is confirmed if any of these is true:
- The script `cd`s into `/var/lib/novapay-payouts-db`, which does not exist, and then exits with `exit 0`.
- The script uploads to `s3://novapay-backups-old/`. That bucket is not NovaPay's (it gave a 403).
- The cron runs at `0 2 * * *` while the server is only up around 17:55 to 18:21.
- The newest local copy is `payouts-2026-10-31.tar.gz`.
- The S3 bucket lists no objects.

**Safe fix:** (later, after the OK)
1. Save the copies that exist today. The 7 local files in `/var/backups/novapay` (2026-10-25 to 2026-10-31) may be
   the only copies of the payouts data. Before any upload, check the bucket (read-only):
   `aws s3api get-public-access-block --bucket novapay-backups-<account-id>` must show all four settings `true`, and
   `aws s3api get-bucket-encryption --bucket novapay-backups-<account-id>` must show a default encryption rule.
   If either check fails, stop and ask Sam Okafor. Then upload them encrypted:
   `ssm_run "sudo aws s3 cp /var/backups/novapay/ s3://novapay-backups-<account-id>/ --recursive --sse AES256"`
   This also tells you whether the server's role is allowed to write to that bucket.
2. Find the real payouts data folder. The inventory does not say where it is now. Look for the path in
   `/opt/novapay/payouts.py`, but do not print `/etc/novapay/payouts.conf`, which contains a token.
3. Back up the script: `sudo cp /opt/novapay/backup.sh /opt/novapay/backup.sh.bak-$(date +%F)`. Then change the
   script so that it:
   - fails loudly: `set -euo pipefail`, with no `|| exit 0` and no `2>/dev/null`;
   - `cd`s into the real data folder;
   - uploads to `s3://novapay-backups-<account-id>/` with `--sse AES256`, never to `novapay-backups-old`;
   - writes the result to a log (for example `/var/log/novapay/backup.log`, which the Card 1 rotation rule covers).
   *Undo:* copy the `.bak-<date>` file back.
4. Move the schedule to a time when the server is up, after the payouts. Change `/etc/cron.d/novapay-backup` from
   `0 2 * * *` to, for example, `10 18 * * *`, and send its output to the log instead of `/dev/null`.
   *Undo:* put back `0 2 * * * root /opt/novapay/backup.sh >/dev/null 2>&1`.
5. Run the script once by hand outside the payouts window, then test a restore. Download the new file from S3 to a
   temporary folder on the server, list it with `tar tzf`, then delete the temporary folder so no extra copy of the
   payouts data stays on the server:
   `ssm_run "T=\$(mktemp -d) && aws s3 cp s3://novapay-backups-<account-id>/<new file> \$T/ && tar tzf \$T/<new file>; rm -rf \"\$T\""`

**Check:**
- `aws s3 ls s3://novapay-backups-<account-id>/ --recursive` shows today's file with a non-zero size.
- `ssm_run "sudo tail -n 5 /var/log/novapay/backup.log"` shows a successful upload.
- The restore test lists the expected payouts files.
- The next day, S3 has a new file from the 18:10 run.
- The `/status` row "Data" shows a recent backup and is no longer red.

**Call:** Priya Raman, Head of Infra & Operations

---

## Card 5 - API alarm

**Symptom:** The status page row "Checkout" is amber and says "Checkout works, but nobody is told if it breaks (No
alarm on the API (novapay-api): if checkout breaks, nobody is told)".

**Confirm:** (read-only)
```bash
aws lambda get-function-configuration --function-name novapay-api --query '[FunctionName,Timeout,State]'
aws cloudwatch describe-alarms-for-metric --namespace AWS/Lambda --metric-name Errors \
  --dimensions Name=FunctionName,Value=novapay-api
aws cloudwatch describe-alarms --query 'MetricAlarms[].[AlarmName,Namespace,MetricName]' --output text
aws logs filter-log-events --log-group-name /aws/lambda/novapay-api --max-items 5 \
  --query 'events[].timestamp' --output text                         # timestamps only, never the message text
```
The problem is confirmed if `describe-alarms-for-metric` returns `[]` and no alarm in the list uses `AWS/Lambda`.
Do not print the function's environment values. `LEGACY_TOKEN` is a secret: show only its name.

**Safe fix:** (later, after the OK)
1. Choose the notification target (an SNS topic). The inventory names none, so agree on one with Priya first.
2. Create 3 alarms on `AWS/Lambda` with the dimension `FunctionName=novapay-api`. Give each a name starting with
   `novapay-` and the tags `project=novapay` and `managed-by=hand`. Set `--alarm-actions <SNS topic ARN>` on each:
   - `Errors`, Sum, 1 or more over 5 minutes;
   - `Throttles`, Sum, 1 or more over 5 minutes;
   - `Duration`, Maximum, 12000 ms or more (80% of the 15 s timeout). Some calls already take 3 to 5 seconds.
   Use `aws cloudwatch put-metric-alarm` for each one. Use `--treat-missing-data notBreaching` so that quiet hours
   do not raise an alarm.
   CloudWatch alarms add a small monthly cost.
   *Undo:* `aws cloudwatch delete-alarms --alarm-names <the 3 names>`.

**Check:**
- `describe-alarms-for-metric` (from Confirm) now returns the `Errors` alarm. Run the same command for `Throttles`
  and `Duration`.
- Each alarm shows state `OK` (or `INSUFFICIENT_DATA` until there is traffic) and `1` alarm action.
- Test the notification once with `aws cloudwatch set-alarm-state --state-value ALARM --state-reason "runbook test"`
  on one alarm, check that the message arrives, then let the alarm go back to OK. This is a change, so it is part
  of the OK.
- The `/status` row "Checkout" is no longer amber.

**Call:** Priya Raman, Head of Infra & Operations
