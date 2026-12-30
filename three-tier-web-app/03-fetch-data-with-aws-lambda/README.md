<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Fetch Data with AWS Lambda

**Project Link:** [View Project](https://nextwork.ai/projects/465096ce-f136-53fb-8a99-ebab7c406cd9)

---

## Introducing Today's Project!

In this project, I will demonstrate how to connect AWS Lambda to DynamoDB using code and fix permission errors so the function can read your database. I'm doing this project to learn how to build scalable serverless apps that handle data without managing any servers.

### ✍️ What are we doing in this step?

In this step, I will create a database table named UserData with a userId partition key because it acts like a filing cabinet to organise and store user information efficiently in the cloud.

### Tools and concepts

Services I used were AWS Lambda and DynamoDB. Key concepts I learnt include Lambda functions, execution roles, and permission policies.

### Project reflection

This project took me approximately 1 hour 30 minutes, including documentation. The most challenging part was troubleshooting the permission errors. It was most rewarding to see the data successfully return after fixing the IAM policy.

I chose to do this project today because I want to learn how to build scalable serverless apps that handle data without managing any servers. Something that would make learning with NextWork even better is having more real-world examples for debugging common permission errors.

## Project Setup

I created a database using DynamoDB. The partition key is userId, which means it uniquely identifies each user so AWS can store their data efficiently.

### ✍️ What are we doing in this step?

In this step, I will add a sample user to my table because it gives me test data to verify that my Lambda function can successfully retrieve information later.

In my DynamoDB table, I added a user with a userId of 1, a name of Test User, and an email of test@example.com. DynamoDB is schemaless, which means I can add new attributes on the fly without defining the structure beforehand.

### ✍️ What are we doing in this step?

In this step, I will create a Lambda function named RetrieveUserData because it acts as a serverless worker that can fetch user data on demand without needing to manage any infrastructure.

![Project Setup](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_a112c3d5)

### AWS Lambda

AWS Lambda is a service that runs code without managing any servers. I'm using Lambda in this project to fetch user data from the database when needed without setting up or paying for a constant server.

## AWS Lambda Function

My Lambda function has an execution role, which is an identity that defines what the function is allowed to do. By default, the role grants permission to write logs to CloudWatch.

### ✍️ What are we doing in this step?

In this step, I will write code to retrieve user data from DynamoDB and deploy the function because it allows the Lambda function to communicate with the database and makes the code live so it can be tested.

My Lambda function will take a userId as input, find the matching user in the database, and return their details like name and email. If the user isn't found or there's an error, it will return a clear message instead of crashing.

The code uses AWS SDK, which is a set of tools that let developers build apps that interact with AWS services. My code uses SDK to connect to DynamoDB and fetch data without having to write complex networking code from scratch.

![AWS Lambda Function](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_a1b2c3d5)

### ✍️ What are we doing in this step?

In this step, I will create and run a test event because it lets me check if my Lambda function works correctly before using it in a real app.

## Function Testing

To test whether my Lambda function works, I send a sample event with a userId to the Lambda Test tab. The test is written in JSON format. If the test is successful, I'd see the user data returned in the response.

The test displayed a 'success' because the code ran without crashing. But the function's response was actually an error because the Lambda function lacked the necessary permissions to access the DynamoDB table.

### ✍️ What are we doing in this step?

In this step, I will grant my Lambda function read access to DynamoDB because the function was getting blocked by security rules and needed a key to enter the data room.

### 🤔 Which policy should you pick?

AmazonDynamoDBReadOnlyAccess

![Function Testing](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_u1v2w3x4)

## Function Permissions

To resolve the AccessDenied error, I am attaching the AmazonDynamoDBReadOnlyAccess policy because it grants the specific GetItem permission the Lambda function needs to read data without giving unnecessary full access to the database.

There were six DynamoDB permission policies I could choose from, but I didn't pick AWSLambdaDynamoDBExecutionRole or AWSLambdaInvocation-DynamoDB because those are for streaming data changes, not for simple reading of table items like my function needs.

I also didn't pick AmazonDynamoDBFullAccess because it grants too much power, like creating or deleting tables, which my function doesn't need. AmazonDynamoDBReadOnlyAccess was the right choice because it gives only the read access required, keeping the database secure.

### ✍️ What are we doing in this step?

In this step, I will re-run the Lambda function test because it confirms that the permission fix allows the function to successfully read data from the database.

![Function Permissions](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_3ethryj2)

## Final Testing and Reflection

To validate my new permission settings, I re-ran the test with the userId. The results were successful because the updated permissions allowed the Lambda function to access DynamoDB and retrieve the data.

Web apps are a popular use case of using Lambda and DynamoDB. For example, I could build a user profile system that instantly loads customer data or create a product catalogue for an online store.

![Final Testing and Reflection](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_p9thryj2)

## Enahancing Security

For my project extension, I challenged myself to tighten security by creating a custom inline policy. This will restrict the Lambda function's access to only the specific table it needs, following the principle of least privilege.

To create the permission policy, I used the JSON tab because it allows me to write the specific policy directly without guided checkboxes, which is more efficient for defining exact permissions.

When updating a Lambda function's permission policies, you could risk breaking the function's ability to access the database. I validated that my Lambda function still works by running the test event again and confirming the user data returned successfully.

![Enahancing Security](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_1qthryj2)
