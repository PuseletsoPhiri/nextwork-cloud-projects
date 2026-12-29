<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Three-Tier Web App

**Project Link:** [View Project](https://nextwork.ai/projects/f10f5983-0a15-5628-94b2-1cc37b19cb8c)

---

![](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_2b3c4d5e)

## Designing a Three-Tier Web Application

### Project goals and learning objectives

In this project, I will demonstrate the ability to build a three-tier architecture that stores files in S3, delivers them via CloudFront, runs serverless logic with Lambda, manages APIs with API Gateway, and stores data in DynamoDB. I'm doing this project to learn how to connect these AWS services to create a functional web application.

## Delivering the Website Through CloudFront

### Presentation tier architecture

For the presentation tier, I will set up an S3 bucket and CloudFront because it acts like the storefront of the app where users actually see and interact with the website. S3 stores the website files like a hard drive in the cloud, and CloudFront speeds up delivery by caching content closer to users globally.

![Delivering the Website Through CloudFront](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_3a4b5c6d)

### Accessing the delivered website

I accessed my delivered website by visiting the CloudFront distribution domain name in my web browser.

## Building Serverless Application Logic

### Logic tier architecture

For the logic tier, I will set up a Lambda function and an API Gateway REST API because it acts like the brain of the app. The Lambda function processes the data requests, and the API Gateway acts as the front door that receives user requests and sends them to the Lambda function.

![Building Serverless Application Logic](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_6a7b8c9d)

### Retrieving data with Lambda

The Lambda function retrieves data by receiving a user ID sent from the website, using that ID to look up the matching record in the DynamoDB database, and then sending that data back to the user. It is like a librarian who gets a book request number, finds the exact book in the storage room, and hands it to you.

## Creating the DynamoDB Data Layer

### Data tier architecture

For the data tier, I will set up a DynamoDB table because it acts like a digital filing cabinet where user information is kept safe and ready to use

### DynamoDB table design

We are using DynamoDB to store user data like a digital filing cabinet. The partition key for my DynamoDB table is userId, which means every user has a unique ID to keep records organised and easy to find.

![Creating the DynamoDB Data Layer](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_u1v2w3x4)

## Connecting the Application Tiers

### Integration strategy

Once all three layers of my three-tier architecture are set up, the next step is to update the script.js file to connect the website to the API and verify the data displays because this integrates the presentation layer with the logic and data layers so users can see the information.

![Connecting the Application Tiers](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_a112c3d5)

### Testing API responses

To test my API, I copied the prod stage Invoke URL from API Gateway, appended /users?userId=1 to the end, and pasted the full link into my web browser. The results were the user data from the DynamoDB table returned successfully in JSON format.

### Investigating missing user data

The website can’t connect to the API yet because the script.js file still has a placeholder URL instead of your actual API gateway address. It’s like trying to call a friend but using a fake phone number.

### Diagnosing the CloudFront error

The error in my distributed site was because the CloudFront URL and the API Gateway URL are different domains. The browser blocks this communication by default for security reasons unless the API explicitly allows it.

### Updating the website script

To resolve the error, I updated script.js by replacing the placeholder API URL with the actual CloudFront distribution domain name. I then reuploaded it into S3 because the website serves files from S3, so the updated script is needed for the frontend to communicate with the backend API.

## Troubleshooting and Validating the Full Web App

### End-to-end validation plan

In this step, I will test the CloudFront site again and resolve the CORS error because this allows the browser to safely accept data from the API Gateway, making the web app fully functional.

![Troubleshooting and Validating the Full Web App](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_a1b2c3d5)

### Diagnosing the browser error

I ran into a second error after updating script.js. This was an error with CORS because the website and API are on different domains. The browser blocks this communication by default for security reasons.

### Resolving CORS in the API

To resolve the CORS error, I first enabled CORS on the API Gateway and added my CloudFront domain to the allow list. This acts like a security guard getting a VIP pass for my website, allowing it to safely talk to the API.

![Troubleshooting and Validating the Full Web App](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_1qthryj2)

### Updating Lambda for CORS

I also updated my Lambda function because the Lambda proxy integration sends the full HTTP response directly from Lambda to the user. The changes I made were adding the Access-Control-Allow-Origin header to every response so the browser accepts the data from the different domain.

### Verifying the completed connection

I verified the fixed connection between API Gateway and CloudFront by refreshing my CloudFront domain and successfully seeing the user data fetched from DynamoDB displayed on the website.

## Reflecting on the Serverless Build

### Services and concepts learned

Services I used were S3, CloudFront, Lambda, API Gateway, and DynamoDB. Key concepts I learnt include Lambda functions as the serverless brain, API Gateway as the front door, and DynamoDB as the digital filing cabinet

### Project experience and challenges

This project took me approximately 2 hours. The most challenging part was troubleshooting the CORS errors because it felt like trying to fix a broken bridge between two separate islands. It was most rewarding to finally see all three layers working together like a well-oiled machine.

### Learning reflection

I chose to do this project today because I wanted to build a real-world app using AWS. Something that would make learning with NextWork even better is more visual guides for complex errors like CORS.
