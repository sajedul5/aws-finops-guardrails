# Example: single account

The quickest way to stop AWS bill surprises in **one account**. It takes about 10 minutes and changes nothing that's already running.

| Guardrail | What you get |
|---|---|
| Budgets | Email at 50%, 80% and 100% of your monthly budget, and when AWS forecasts you'll go over |
| Cost anomaly detection | Email as soon as spend jumps unexpectedly by more than the threshold |
| Off-hours scheduler | Stops tagged dev/test EC2 and RDS at 20:00 and starts them at 08:00, Mon–Fri by default (set `stop_schedule` and `start_schedule` for another working week). **Dry-run first.** |
| S3 lifecycle (optional) | Moves old objects to cheaper storage in the buckets you list |

## Run it
First check for an existing anomaly monitor. AWS allows one all-services monitor per account and creates `Default-Services-Monitor` in many accounts:
```bash
aws ce get-anomaly-monitors --query "AnomalyMonitors[].MonitorName"   # not [] ? set enable_cost_anomaly = false
```

```bash
cp terraform.tfvars.example terraform.tfvars   # edit owner, budget, emails, timezone, working days
terraform init
terraform plan                                  # review, then apply it yourself
```

## After the first deploy
1. **Confirm the emails.** Everyone in `alert_emails` gets "AWS Notification - Subscription Confirmation" emails (one for budgets, one for anomalies). They click **Confirm subscription**; no AWS login is needed. Until they click, they get no alerts.
2. **Tag dev/test resources** that should sleep at night:
   ```bash
   aws ec2 create-tags --resources i-0123456789abcdef0 --tags Key=Schedule,Value=office-hours
   ```
3. **Watch the dry-run for a week.** Check the scheduler logs (the `scheduler_logs` output) to see what *would* be stopped. When you're happy, set `scheduler_dry_run = false`.

## Cost to run
Budgets, anomaly detection and IAM are free. The Lambda and the scheduler stay within the AWS free tier, and SNS costs about $0 at this volume. **Typically under $1/month.**

## Not included here
Tag enforcement needs AWS Config, and GitHub OIDC is only needed if you deploy from CI. See [`../complete`](../complete) for those.
