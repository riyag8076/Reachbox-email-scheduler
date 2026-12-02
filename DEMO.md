# Five-minute demo plan

Prepare: `docker compose up -d`, API and worker running, frontend open, Google and Slack configured, a CSV with about 12 addresses (include one invalid and one duplicate). Set the sender's hourly limit to 5 and interval to 2 s for the demo.

1. **0:00 Login.** Click Continue with Google. Point out the name, email and avatar in the sidebar.
2. **0:30 Compose.** Click Compose. Add a sender with Create an Ethereal test sender.
3. **1:00 CSV.** Upload the list. Show the valid count, the duplicate removed and the rejected address. Review the list.
4. **1:30 Schedule.** Write a subject and body. Use Send later to schedule two minutes ahead and read the schedule summary. Click Schedule.
5. **2:00 Scheduled tab.** Show the emails waiting. Open one to show its status.
6. **2:15 Restart.** Stop the worker and API, start them again. Show the Scheduled count is unchanged and that the worker log reports reconciliation with nothing duplicated.
7. **2:45 Delivery.** When the time arrives, show emails moving to Sent. Open a preview link in Ethereal.
8. **3:30 Rate limit.** With the limit at 5, show that the remaining emails stay in Scheduled with a later next-send time instead of failing.
9. **4:00 Slack.** Show the notification in the Slack channel with sender, limit, count and next eligible time. Mention it is sent once per hour.
10. **4:30 Queue dashboard.** Open `/admin/queues` (admin account) and show delayed and completed jobs.
