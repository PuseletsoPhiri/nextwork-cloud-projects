<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Secure Secrets with Secrets Manager

**Project Link:** [View Project](https://nextwork.ai/projects/d6a05ea4-6c31-5e53-8688-de54814d6209)

---

![](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_r7s8t9u0)

## Introducing Today's Project!

In this project, I will demonstrate how to fix an insecure web app by moving hardcoded AWS keys into a secure vault and cleaning up old commits that leaked them. I'm doing this project to learn practical secret management skills like using AWS Secrets Manager, spotting leaked keys with GitHub scanning, and rewriting Git history to remove accidental exposure.

### ✍️ What are we doing in this step?

In this step, I'm going to set up the project code and add fake AWS keys to it because I need to see how dangerous it is to store passwords directly in the code before I learn how to fix it.

### Tools and concepts

Services I used were AWS Secrets Manager and GitHub. Key concepts I learnt include avoiding hardcoded credentials using a secure vault instead and cleaning up Git history to remove leaked keys.

### Project reflection

This project took me approximately 2 h 30 min to complete.\
The most challenging part was setting up my Python virtual environment and resolving errors while trying to run the application on my computer. It was most rewarding to learn how AWS Secrets Manager helps protect sensitive information and to improve my practical skills in Python, AWS and troubleshooting.

I chose to do this project today because I wanted to learn how to keep my passwords safe. Something that would make learning with NextWork even better is having more real-world examples.

## Hardcoding credentials

In this project, a sample web app is exposing fake AWS keys that look like real passwords. It is unsafe to hardcode credentials because hackers can easily find them if you share your code on GitHub and cause serious damage.

I've set up the initial configuration with fake AWS keys. These credentials are just examples because they are not real. This prevents anyone from accidentally accessing a real account if the code is shared.

### ✍️ What are we doing in this step?

In this step, I'm going to push my code with hardcoded credentials to GitHub to see how its secret scanning feature blocks the upload. I'm doing this because I need to understand how easy it is to accidentally leak sensitive data and why tools like GitHub scanning are essential for protecting it.

![Hardcoding credentials](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_j2k3l4m5)

## Using my own AWS credentials

As an extension of my NextWork project, I decided to run the web application on my own computer. I created a Python virtual environment and installed Flask, boto3, aws-secretsmanager-caching, and botocore \[crt\].

Flask helps run the web application, boto3 allows Python to communicate with AWS, and aws-secretsmanager-caching helps retrieve and cache stored secrets. I also installed botocore\[crt\] to support AWS login authentication.

Lastly, I installed AWS CLI to configure and connect my computer to AWS.

When I first ran the app, I ran into an error because I used fake AWS keys. The error means the app could not connect to my account. I need real keys to make it work.

To resolve the 'InvalidAccessKeyId' error, I updated my AWS access keys in the vault. It now contains my real credentials.

![Using my own AWS credentials](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_wghjteykut)

## Pushing Insecure Code to GitHub

Once I updated the web app code with credentials, I forked the repository because I needed my own public copy on GitHub to test pushing the code. A fork is different from a clone because a fork creates a copy online on GitHub, while a clone just makes a local copy on my computer

To connect my local repository to the forked repository, I used git remote add origin with my fork URL. Then I used git add and git commit to save my changes locally. Finally git push uploads my code to GitHub.

Normally, GitHub's push protection blocks pushes containing secrets to prevent accidental exposure of credentials. In my case, the push went through but triggered an email notification. This happened because secret scanning detected the active keys in my public repository after the push, even though the pre-push block was bypassed.

### ✍️ What are we doing in this step?

In this step I'm going to store my AWS credentials in a secure vault because I need to replace the unsafe hardcoded keys in my code with a protected method that keeps them safe from public view.

![Pushing Insecure Code to GitHub](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_o2p3q4r5)

## Secrets Manager

Secrets Manager is a secure digital vault for sensitive data. I'm using it to store my AWS access keys safely. Other common use cases include storing database passwords and API keys.

Another feature in Secrets Manager is secret rotation, which means automatically changing your secrets on a regular schedule. It's useful in situations where you want to limit damage if a key gets stolen, like with database passwords or admin API keys.

Secrets Manager provides sample code in various languages like Python and JavaScript. This is helpful because developers can copy and paste the code directly into their apps without writing complex security logic from scratch.

### ✍️ What are we doing in this step?

In this step I'm going to replace my hardcoded credentials with secure code from Secrets Manager because I want to make sure my passwords stay hidden and safe from hackers.

![Secrets Manager](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_h2i3j4k5)

## Updating the web app code

I updated the config.py file to retrieve credentials from Secrets Manager using the sample code provided by AWS. The get\_secret() function will fetch the encrypted keys from the vault and return them to my app so it can connect to AWS without exposing the actual passwords in the code

I also added code to config.py to extract the access key and secret key from the retrieved vault data. This is important because my app needs those specific keys to connect to AWS, but now it gets them safely instead of storing them in plain text.

![Updating the web app code](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_v0w1x2y3)

## Rebasing the repository

Git rebasing is rewriting your commit history. I used it to remove the old commit that leaked my keys. This was necessary because just deleting the keys wasn't enough. The secret was still hiding in my old history, and anyone could find it. Git rebasing is rewriting your commit history. I used it to remove the old commit that leaked my keys. This was necessary because just deleting the keys wasn't enough. The secret was still hiding in my old history, and anyone could find it.

A merge conflict occurred during rebasing because I changed the same file in two different commits. I resolved the merge conflict by deleting the old hardcoded keys and keeping only the new secure code.

I checked my GitHub repository to make sure my config file only has the safe code now. I also looked through my commit history to confirm the old commit with my keys is completely gone.

![Rebasing the repository](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_t5u6v7w8)
