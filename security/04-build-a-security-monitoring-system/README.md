<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Security Monitoring System

**Project Link:** [View Project](https://nextwork.ai/projects/a6948fcf-cdce-53e8-9037-892917ce7585)

---

![](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_reghtjy)

## Introducing Today's Project!

In this project, I will demonstrate how to build an AWS security monitoring system using CloudTrail, CloudWatch, and SNS. I'm doing this project to learn how to track who accesses sensitive secrets and get instant email alerts when they are viewed.

### ✍️ What are we doing in this step?

In this step, I will create a secret in AWS Secrets Manager because it acts like a safe digital vault where we securely store sensitive information (like API keys or passwords) instead of keeping them in plain text where anyone could see them.

### Tools and concepts

Services I used were AWS Secrets Manager, CloudTrail, CloudWatch, and SNS. Key concepts I learnt include securely storing secrets, monitoring access events, creating metric filters to track specific actions, and setting up real-time email alerts.

### Project reflection

This project took me approximately 2 h 30 minutes. The most challenging part was troubleshooting the notification chain. It was most rewarding to finally receive the email alert.

### ❤️ Thanks for doing this project!

I did this project to learn how to secure sensitive data and get instant alerts when it is accessed. It met my goals by showing me how to build a working monitoring system that stops secrets from being viewed without permission. A learning timer that tracks how long each step takes would make the experience even better.

## Create a Secret

Secrets Manager is AWS's secure vault for storing sensitive data like passwords and API keys. You could use Secrets Manager to keep database credentials out of your code, preventing accidental leaks and making it easy for apps to fetch login details safely.

To set up for my project, I created a secret called TopSecretInfo that contains a custom value like "I need 3 coffees a day to function."

### ✍️ What are we doing in this step?

In this step, I will create a CloudTrail trail and store its logs in an S3 bucket because we need a reliable place to record all account activities so we can later track who accesses our secrets.

![Create a Secret](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_o5p6q7r8)

## Set Up CloudTrail

CloudTrail is an activity recorder throughout your AWS account. It documents every action taken, like who did what, when they did it, and where they did it from. I set up a trail to tell CloudTrail exactly what activity to record and where to save those recordings.

CloudTrail events include types like management events for admin actions, data events for resource operations, insights events for unusual patterns and network activity events for VPC changes. API activities are split into Read for viewing resources and Write for creating or modifying them.

### Read vs Write Activity

Read API activity involves viewing or listing resources without changing them. Write API activity involves creating, modifying or deleting resources. For this project we need Write access because retrieving a secret value changes the access state and must be logged for security monitoring.

### ✍️ What are we doing in this step?

In this step I will access my secret and verify CloudTrail captured the event because this confirms our monitoring system is working and we can detect when secrets are viewed.

## Verifying CloudTrail

I retrieved the secret in two ways: First through the AWS Secrets Manager console by clicking Retrieve secret value. Second, using the AWS CLI command in CloudShell to get the secret value programmatically.

To analyze my CloudTrail events, I visited the Event History page and filtered by event source secretsmanager.amazonaws.com. I found multiple GetSecretValue events listed. This tells me that CloudTrail successfully recorded every time the secret was accessed.

### ✍️ What are we doing in this step?

In this step, I will send CloudTrail logs to CloudWatch and create a metric filter because this lets us automatically count and alert on secret access events in real time.

![Verifying CloudTrail](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_s8t9u0v1)

## CloudWatch Metrics

CloudWatch Logs is a service that collects and stores log data from various AWS services for centralized analysis. It's important for monitoring because it enables real-time alerting and pattern detection, allowing us to trigger notifications when specific events like secret access occur.

CloudTrail's Event History is useful for quick recent investigations, while CloudWatch Logs are better for long-term storage and real-time alerting.

A CloudWatch metric is a numerical measure of performance that tracks events over time. When setting up a metric, the metric value represents the count recorded each time the filter matches a log entry. The default value is used when no matching logs are found during a time period so the chart shows zero instead of leaving a gap.

### ✍️ What are we doing in this step?

In this step I will set up a CloudWatch Alarm and SNS topic because this combination lets us trigger an immediate email alert whenever the metric detects that our secret has been accessed.

![CloudWatch Metrics](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_a9b0c1d2)

## CloudWatch Alarm

A CloudWatch alarm is a notification tool that watches your metrics and alerts you when they cross a set limit. I set my CloudWatch alarm threshold to trigger when the secret is accessed one or more times in a 5-minute period so the alarm will trigger when anyone views the secret.

An SNS topic is a broadcast channel for sending notifications. My SNS topic is set up to send email alerts to my inbox whenever the alarm triggers.

AWS requires email confirmation because it validates that the subscription request is legitimate and comes from the actual email owner. This helps prevent unauthorised users from subscribing to others spam or malicious notification lists.

### ✍️ What are we doing in this step?

In this step I will retrieve my secret value again to trigger the alarm and troubleshoot why I am not getting notified because this confirms the entire monitoring and alerting system works end to end and helps me fix any broken links in the notification chain.

![CloudWatch Alarm](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_fsdghstt)

## Troubleshooting Notification Errors

To test my monitoring system, I retrieved my secret value again to trigger the alarm. The results were that I did not receive the email notification immediately, which required troubleshooting to fix the notification chain.

When troubleshooting the notification issues, I checked CloudTrail for event recording, verified CloudWatch Logs received the data, tested the metric filter pattern, confirmed the CloudWatch Alarm state and validated the SNS email subscription.

I initially didn't receive an email before because the CloudWatch alarm was configured with the average statistic instead of the sum. This meant the alarm never triggered on its own. The key solution was to change the statistic to Sum. I also verified the email system works by manually triggering the alarm state using the AWS CLI.

## Success!

To validate the system, I checked my CloudWatch console and confirmed the alarm was in an ALARM state. I received an email notification from AWS SNS confirming the alert

![Success!](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_ageraergearge)

## Comparing CloudWatch with CloudTrail Notifications

In a project extension, I enabled direct CloudTrail SNS notifications to compare it against the CloudWatch Alarm approach. This showed that CloudTrail sends too many emails because it alerts on every log file rather than just specific secret access events.

After enabling CloudTrail SNS notifications, my inbox was flooded with multiple emails. In terms of the usefulness of these emails, I thought there were too many because of CloudTrail alerts on every log file instead of just secret access events.

![Comparing CloudWatch with CloudTrail Notifications](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/a6948fcf-cdce-53e8-9037-892917ce7585_d7e8f9g0)
