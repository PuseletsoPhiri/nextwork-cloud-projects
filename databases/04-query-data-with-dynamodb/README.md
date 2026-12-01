<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Query Data with DynamoDB

**Project Link:** [View Project](https://nextwork.ai/projects/0001cf4c-8256-52ae-b09c-6e99ed36462f)

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In today's project, I will be creating DynamoDB tables, loading data into them, querying that data to find insights, and using transactions to update multiple tables at once.

### ✍️ What are we doing in this step?

In this step, I am going to configure the AWS CloudShell environment because it provides a built-in terminal with AWS CLI pre-installed, allowing me to create DynamoDB tables using command-line scripts instead of manually clicking through the console.

### ✍️ What are we doing in this step?

In this step, I am going to load JSON data files into the DynamoDB tables using batch write commands because it allows me to efficiently insert multiple items into specific tables at once, making data population faster and simpler than adding records one by one.

### ✍️ What are we doing in this step?

In this step, I am going to run queries on my DynamoDB tables using partition and sort keys because it allows me to quickly find specific data without scanning the entire database, making searches faster and more efficient.

### ✍️ What do you think this table is displaying?

I think this table displays comments left by users on specific posts in the NextWork community, where each comment is linked to its parent post using the post ID and ordered by time.

### What is Amazon DynamoDB?

Amazon DynamoDB is a fast, flexible database that stores data like a stack of index cards instead of rigid tables. It is useful because it scales automatically and handles massive amounts of data without slowing down.

### How I used Amazon DynamoDB in this project

In today's project I used Amazon DynamoDB to create tables, load data, query for specific insights and update multiple tables at once using transactions.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is that DynamoDB items can have completely different attributes, like how a project and a video can have unrelated fields.

### This project took me...

This project took me 1 hour and 30 min, including documentation

## Querying DynamoDB Tables

A partition key is like a filing cabinet drawer tag that tells DynamoDB exactly where to look for your data, so it can find what you need instantly without searching through the entire database.

A sort key is like a secondary label that helps organise items within the same partition, so DynamoDB can retrieve related records in a specific order instead of just finding one item.

![Querying DynamoDB Tables](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_d105b0b0)

## Limits of Using DynamoDB

I ran into an error when I queried for comments by user Abdulrahman. This was because I tried to filter by the PostedBy attribute without specifying the required partition key, which means DynamoDB couldn't locate the data efficiently.

Insights we could extract from our Comment table include comments posted by a specific user within a certain date range or comments on a particular post. Insights we can't easily extract from the Comment table include finding all comments by a specific user across all posts or counting total comments per user because the partition key is tied to the post ID, not the user.

### ✍️ What are we doing in this step?

In this step, I am going to query DynamoDB tables using AWS CLI commands because it allows me to retrieve specific data efficiently using command-line scripts instead of clicking through the console.

### ✍️ Before read the explanation for this query, what do you think it'll return?

I think this query will return nothing because the item with ID 101 does not exist in the ContentCatalog table.

![Limits of Using DynamoDB](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_cb3e260c)

## Running Queries with CLI

A query I ran in CloudShell was getting an item from the ContentCatalog table with a consistent read and only showing specific attributes. This query will return the most recent version of that item with only the Title, ContentType, and Services fields displayed.

Query options I could add to my query are consistent read to get the most updated version of data, projection expression to only show specific fields, and return consumed capacity to see how much processing power the query used.

### ✍️ What are we doing in this step?

In this step, I am going to update both the Comment and Forum tables at the same time using a transaction because it ensures both changes happen together perfectly so the data stays accurate and consistent across all tables.

![Running Queries with CLI](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_18379f04)

### ✍️ How are your DynamoDB tables related?

My DynamoDB tables are related to each other because forums contain posts and posts contain comments, so I need to update multiple tables at once when someone adds a new comment to keep the data consistent.

![Running Queries with CLI](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_733d9399)

## Transactions

A transaction is like a bundle of actions that all succeed together or fail together so your data stays perfectly consistent across multiple tables.

I ran a transaction using AWS CLI to add a new comment and update the forum count at the same time. This transaction did two things: adding Connor's comment to the Comment table and increasing the Events forum's comment count by one.

![Transactions](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_2f65f83e)
