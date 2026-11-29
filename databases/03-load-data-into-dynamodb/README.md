<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Load Data into DynamoDB

**Project Link:** [View Project](https://nextwork.ai/projects/8bd82466-f5ee-569e-9125-2c4c6ce7a07f)

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In today's project, I will be setting up Amazon DynamoDB to store NextWork's data (projects, videos, and community activity) as their data engineer.

### ✍️ What are we doing in this step?

In this step, I am going to create the NextWorkStudents DynamoDB table with manual console settings because I need a free-tier-friendly table to store student records and test how DynamoDB items and attributes work before moving to automated table creation.

### What is Amazon DynamoDB?

Amazon DynamoDB is a fast, flexible database that stores data like a stack of index cards instead of rigid tables. It is useful because it scales automatically and handles massive amounts of data without slowing down.

### How I used Amazon DynamoDB in this project

In today's project, I used Amazon DynamoDB to store NextWork's content library like a smart filing cabinet where each item has its own unique labels.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is that every item can have completely different labels. It is like a shopping cart, where a laptop has different fields than a t-shirt.

### This project took me...

This project took me 1 hour and 30 minutes, including documentation

## Create a DynamoDB table

DynamoDB tables organise data using items and attributes instead of rows and columns. Each item is like a flexible record that can have different fields, making it easy to store varied information without rigid structures.

### ✍️ What are we doing in this step?

In this step, I will use AWS CloudShell to run CLI commands that create multiple DynamoDB tables because it is faster and more efficient than creating tables one by one in the console, and it mirrors how real engineers automate cloud tasks.

An attribute is a single piece of data about an item, like a field on a form. For example, "ProjectsComplete" with value 4 is an attribute for the student Nikko. Unlike rows with fixed columns, each item can have its own unique set of attributes, making DynamoDB highly flexible.

![Create a DynamoDB table](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_a3cefee0)

## Read and Write Capacity

Read capacity units (RCUs) and write capacity units (WCUs) are the "engines" powering your DynamoDB table: 1 RCU handles up to 2 reads per second, while 1 WCU handles 1 write per second. AWS bills you based on how many of these engines you keep running.

Amazon DynamoDB's free tier covers 25 GB of storage plus 25 read and 25 write capacity units per month. I turned off auto-scaling because it could accidentally increase capacity beyond the free limits if demand spikes unexpectedly.

![Read and Write Capacity](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_ef47dd8f)

## Using CLI and CloudShell

AWS CloudShell is a ready-to-use terminal inside your AWS console. Think of it like a borrowed laptop that already has all the AWS tools installed, so you can run commands without setting up anything on your own computer.

AWS CLI is a tool that lets you control AWS by typing commands instead of clicking buttons. It's like texting instructions to your cloud instead of using a mouse.

I ran a CLI command in AWS CloudShell that created four DynamoDB tables (ContentCatalog, Forum, Post, Comment) with one command each.

### ✍️ What are we doing in this step?

In this step, I will load sample data into the DynamoDB tables using CLI commands and then view and edit it in the console because a table is useless until real data lives in it.

![Using CLI and CloudShell](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_81e0258b)

## Loading Data with CLI

I ran a CLI command in AWS CloudShell that used batch write to import JSON files into DynamoDB tables. Think of it like dumping a box of sorted mail into the right trays at once instead of placing each letter by hand.

![Loading Data with CLI](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_791c600b)

## Observing Item Attributes

![Observing Item Attributes](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_b481c731)

I checked a ContentCatalog item, which had the following attributes: Id (partition key), Authors, ContentType, Difficulty, Price, ProjectCategory, Published, Title, and URL.

I checked another ContentCatalog item, which had a different set of attributes like Id, ContentType, Services, Price, Title, URL, and VideoCategory.

![Observing Item Attributes](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_9078b333)

## Benefits of DynamoDB

A benefit of DynamoDB over relational databases is flexibility, because each item can have different attributes. It is like having a stack of index cards where each card can have different labels.

Another benefit over relational databases is speed, because DynamoDB uses partition keys to find data quickly. It is like finding a file in a labelled cabinet instead of searching through an entire filing room.

![Benefits of DynamoDB](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_b481c730)

### ✍️ What do you think this table is displaying?

I think this table displays NextWork’s content library, showing projects and videos with their metadata like ID, title, and category
