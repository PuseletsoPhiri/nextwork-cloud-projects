<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Encrypt Data with AWS KMS

**Project Link:** [View Project](https://nextwork.ai/projects/716e7f81-84d1-51d6-8945-d4860caebf77)

---

## Introducing Today's Project!

In this project, I will demonstrate how to create encryption keys, secure a DynamoDB database, and control user access. The goal is to learn how to encrypt data so only authorised users can read it.

### ✍️ What are we doing in this step?

In this step, I will create an encryption key and set up admins and users because this allows me to control who can lock and unlock the data.

### Tools and concepts

Services I used include AWS KMS DynamoDB and IAM. Key concepts I learnt include symmetric encryption keys and data protection.

### Project reflection

This project took me approximately one hour. The most challenging part was understanding the key policy settings. It was most rewarding to successfully unlock the data for the test user.

I chose to do this project today because it helps me learn how to lock data with a digital key so only the right people can open it. Something that would make learning with NextWork even better is including more real-world examples of security failures to highlight why these steps matter.

## Encryption and KMS

Encryption is the process of scrambling data into a secret code that only authorised people can read, and companies use it to keep sensitive information safe from hackers, while encryption keys act like the unique digital passwords needed to unlock that data

AWS KMS is a secure digital vault for storing encryption keys, and key management systems are important because they keep all those keys organized in one safe place so you never lose them or let the wrong people steal them.

Encryption keys are broadly categorized as symmetric and asymmetric, so I set up a symmetric key because it uses one key for both locking and unlocking which is faster and better for encrypting large amounts of data.

![Encryption and KMS](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_a2b3c4d5)

### ✍️ What are we doing in this step?

In this step, I will create a DynamoDB table and set up its encryption with KMS because this ensures that all data stored in the table is encrypted at rest, adding an extra layer of security.

## Encrypting Data

My encryption key will safeguard data in DynamoDB, which is a fast, flexible database service that stores information for apps needing quick access to large volumes of data, like games.

The different encryption options in DynamoDB include fully managed Amazon keys, AWS-managed keys and customer-managed keys. Their differences are based on who controls and manages the encryption key. I selected the customer-managed key because it gives me full control over the key security and access policies.

### ✍️ What are we doing in this step?

In this step, I will add data to the table and check if I can see it because this confirms the encryption is working while still allowing authorized users to access their information.

![Encrypting Data](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_q8r9s0t1)

## Data Visibility

Rather than controlling who has access to the key, KMS manages user permissions by using specific policies to grant or deny actions like encryption and decryption so only authorized users can unlock the data.

Despite encrypting my DynamoDB table, I could still see the table's items because DynamoDB uses transparent data encryption which means it automatically unlocks the data for you so you can view it while keeping it safe from everyone else.

### ✍️ What are we doing in this step?

In this step, I will create a test user and grant DynamoDB access without KMS permissions because this lets me verify that encryption blocks unauthorized users from reading the data.

![Data Visibility](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_c0d1e2f3)

## Denying Access

I configured a new IAM user to test access to the encrypted database. The permission policies I granted this user are full access to DynamoDB but not access to the KMS encryption key.

### ✍️ What are we doing in this step?

In this step, I will log in as the test user and try to view the table items because this proves that encryption actually blocks people without the right key from seeing the data

After accessing the DynamoDB table as the test user, I encountered an access denied error because the user lacked KMS decryption permissions. This confirmed that encryption effectively blocks unauthorised users from viewing the data.

![Denying Access](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_w0x1y2z3)

## EXTRA: Granting Access

To let my test user use the encryption key, I added them as a key user in the KMS console. My key's policy was updated to allow them to perform actions like encrypt, decrypt and describe the key.

Using the test user, I retried accessing the database. I observed the items successfully, which confirmed that the encryption access was granted.

Encryption secures data instead of just controlling who has access to the resource. I could combine encryption with access controls to protect the data even if someone bypasses the system or steals the information.

![EXTRA: Granting Access](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/716e7f81-84d1-51d6-8945-d4860caebf77_feffb2fb8)
