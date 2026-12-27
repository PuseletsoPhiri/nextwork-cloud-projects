<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# APIs with Lambda + API Gateway

**Project Link:** [View Project](https://nextwork.ai/projects/2af91800-3f42-5fc1-b405-c5069180c0df)

---

## Introducing Today's Project!

In this project, I will demonstrate creating a Lambda function, setting up an API Gateway, connecting them together, and deploying a live API endpoint. I'm doing this project to learn how to build backend logic using serverless architecture without managing traditional servers.

### ✍️ What are we doing in this step?

In this step, I will create and configure a Lambda function because it acts as the backend code that fetches user data from a database when triggered.

### Tools and concepts

Services I used were AWS Lambda and API Gateway. Key concepts I learnt include that Lambda functions allow serverless code execution. API Gateway manages incoming requests and routes them to the backend. Resources define specific API endpoints. Methods like GET define actions on resources. Staging separates development from production environments. API documentation helps developers understand how to use the API.

### Project reflection

This project took me approximately 1 hour, including documentation. The most challenging part was understanding how Lambda and API Gateway connect. It was most rewarding to see my API deployed and live.

I chose to do this project today because I wanted to gain hands-on experience with serverless architecture. Something that would make learning with NextWork even better is more real-world examples for complex AWS services.

## Lambda functions

AWS Lambda is like a personal assistant that only works when you need it, so you don’t pay for idle time. I'm using Lambda in this project to process user requests and fetch data from the database without managing any servers.

The code I added to my function will look for specific user data using a userId and return that information. If the user exists, it sends the data back. If not, it sends a clear message saying the user was not found.

### ✍️ What are we doing in this step?

In this step, I will create and configure an API Gateway API because it acts as the front door that receives user requests and forwards them to my Lambda function for processing.

![Lambda functions](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_a1b2c3d5)

## API Gateway

APIs are like waiters in a restaurant that take your order to the kitchen and bring the food back. There are different types of APIs, like REST, SOAP, and GraphQL. My API is a REST API that uses standard HTTP methods to fetch user data from the database.

Amazon API Gateway acts as the front door for your application. I'm using API Gateway in this project to manage incoming requests and forward them securely to my Lambda function.

When a user makes a request to the API Gateway, it acts like a messenger that passes the request directly to the Lambda function. The Lambda function processes the request, fetches the necessary data or performs the action, and sends the response back to the API Gateway. Finally, the API Gateway passes that response back to the user's browser so they can see the result.

![API Gateway](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_m3n4o5p6)

### ✍️ What are we doing in this step?

In this step, I will create a new API resource because it defines the specific endpoint path where users can access the data.

## API Resources and Methods

An API is made up of resources. These are the individual sections or pages of your API that handle different parts of its functionality. For example, an API for a messaging app might have separate resources for retrieving messages and for retrieving user profiles.

![API Resources and Methods](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_u1v2w3x4)

### ✍️ What are we doing in this step?

In this step, I will create a GET method and connect it to my Lambda function because this defines the specific action users can take and links the API endpoint directly to the code that retrieves the data.

Each resource consists of methods, which define the actions you can perform on a resource. For example, GET to retrieve data, POST to add data, PUT to update data, and DELETE to remove data.

I created a GET method that retrieves user data from the database and connects it to the Lambda function.

### ✍️ What are we doing in this step?

In this step, I will deploy my API to a live stage because it makes the API accessible through a public endpoint so users can actually use it.

![API Resources and Methods](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_c9d0e1f2)

## API Deployment

A stage is like a different version of your app, such as a testing area or the live production site. I deployed it to the production stage so the API is live and ready for real users.

To visit my API, I used the invoke URL found in the AWS console. The API displayed an error because the DynamoDB table containing the user data has not been created yet.

![API Deployment](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_3ethryj2)

## API Documentation

For my project's extension I am writing API documentation because it provides a clear guide for developers on how to use the API endpoints and parameters. You can do this in JSON format within the API Gateway console.

Once I have prepared my documentation, I can publish it at a specific stage. You have to publish your API to a specific stage because this ensures the documentation matches the exact version of the API that is currently live.

My published and downloaded documentation showed me metadata like my API's version and title, resources like /users, and methods like GET that can be performed on these endpoints.

![API Documentation](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_z9a0b1c2)
