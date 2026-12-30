> Public copy. Account number, addresses and resource IDs are replaced with `<placeholders>`.

# NovaPay Infra & Ops: five findings, by risk

For Priya Raman. Summary of the look-only inventory of 2026-12-16 (evidence in `ops/INVENTORY.md`). Nothing has been changed yet.
Each fix is a card in `ops/RUNBOOK.md` and needs the OK of the person named on that card's `Call:` line.

## 1. Merchants are paid twice every evening
Two timers on the old server start the same payouts job at 18:00: the real one and a leftover copied over in the
2021 move. Ranked first because money is leaving the company right now, every evening.
Means: 217533 cents ($2,175.33) sent to Bean & Bloom by mistake over 7 evenings, and it repeats at each 18:00 run; recovering it is a Payments decision.
Status line: "Payouts" (red): "Bean & Bloom was paid twice on 7 evenings ($2,175.33 sent by mistake in the last 7 days; two payouts at 18:00 from /etc/cron.d/novapay-payouts and /etc/cron.d/payouts-old)"
Card: Card 2 - Double payouts

## 2. The payouts server has two doors open to the whole internet
SSH (port 22) and an old admin page (port 8081) accept connections from anywhere; root may log in over SSH, and the
admin page runs as root behind a fixed password written in its code. Ranked second because anyone online can try it,
and whoever gets in controls payouts and their data.
Means: no loss measured yet (0 cents known), but a break-in could change or send payouts and expose merchant data; the admin password and the payouts token must be treated as known and rotated.
Status line: "Security" (red): "3 security problems (SSH port 22 open to the internet; old admin page on 8081 open to the internet with a default password; receipts bucket is public)"
Card: Card 3 - Open ports

## 3. Payout records have no working backup
The backup job has made nothing since 2026-10-31: it looks in a folder that no longer exists, aims at a bucket that is
not ours, hides its errors, and runs at 02:00 when the server is off. The real backups bucket is empty. Ranked third
because one lost disk would erase the payout history for good.
Means: no money lost yet (0 cents known), but if the server or disk is lost we cannot prove or rebuild who was paid what; the newest copy is 46 days old and sits only on the server itself.
Status line: "Data" (red): "Last payouts backup 45 days ago (the backups bucket novapay-backups-<account-id> is empty: no copy outside the server)"
Card: Card 4 - Backups

## 4. The payouts server's disk is almost full
The disk is 93% full (602 MB left), almost all of it one 5.5 GB debug log that a timer fills every 10 minutes and
nothing ever trims. The disk alarm only fires at 97% and notifies nobody. Ranked fourth: not yet failing, but when
the disk fills, the 18:00 payouts job stops.
Means: no money lost yet (0 cents known); when it fills, merchants are not paid that evening and nobody is warned.
Status line: "Legacy server" (amber): "Disk 93% full (a debug log keeps growing: when the disk is full, the payouts job stops)"
Card: Card 1 - Disk

## 5. Nobody is told if checkout breaks
The `novapay-api` function that charges customers has no alarm at all. It works today (no errors in 7 days), but some
calls already take 3-5 seconds against a 15-second limit. Ranked last because nothing is broken now.
Means: no money lost (0 cents known); if it fails, customers cannot pay and merchants lose sales until someone happens to notice.
Status line: "Checkout" (amber): "Checkout works, but nobody is told if it breaks (No alarm on the API (novapay-api): if checkout breaks, nobody is told)"
Card: Card 5 - API alarm

---
Secrets to rotate (locations only): `/opt/novapay/admin.py` line 10 (admin password), `/etc/novapay/payouts.conf`
line 2 and the `novapay-api` variable `LEGACY_TOKEN` (token).
Gaps: the public receipts bucket (third Security item) has not been inspected yet; no alert topic (SNS) exists for
Cards 1 and 5, so one must be chosen with Priya first.
