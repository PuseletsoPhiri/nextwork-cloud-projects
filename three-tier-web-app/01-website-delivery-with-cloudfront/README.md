<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Website Delivery with CloudFront

**Project Link:** [View Project](https://nextwork.ai/projects/c1513937-a6bf-53e9-9512-a7d466c0e79c)

---

![](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_1dddddwe)

## Introducing Today's Project!

In this project, I will demonstrate hosting website files on S3 and configuring CloudFront to serve them faster to users worldwide. I'm doing this project to learn how to use CDNs to improve website speed and handle permissions between S3 and CloudFront.

### ✍️ What are we doing in this step?

In this step, I will create an S3 bucket because it acts like a secure cloud hard drive to store the website files.

### Tools and concepts

Services I used were S3 and CloudFront. Key concepts I learnt include content delivery network (CDN), bucket policies, and origin access control.

### Project reflection

This project took me approximately one hour, including documentation. The most challenging part was understanding and configuring the OAC bucket policy. It was most rewarding to see my website load successfully through the global CloudFront network.

Thanks for doing this project! I chose to do this project today because I wanted to learn how to make websites load faster for users around the world. Something that would make learning with NextWork even better is adding more interactive quizzes to test my understanding.

## Set Up S3 and Website Files

I started the project by creating an S3 bucket to store the website files. I can't use CloudFront for this task because it is a content delivery network, not a storage service.

### ✍️ What are we doing in this step?

In this step I will upload the website files to the S3 bucket because it acts like a secure cloud hard drive to store the website files.

The three files that make up my website are index.html, which organises the text and structure of the page; style.css, which controls the visual appearance like fonts and colours; and script.js which adds interactivity like button clicks and animations.

I validated that my website files work by opening index.html in my browser and checking that the page displays correctly.

![Set Up S3 and Website Files](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_qgo7wcd3)

### ✍️ What are we doing in this step?

In this step I will set up CloudFront to host the site because it acts like a global delivery network that caches files closer to users for faster loading.

## Exploring Amazon CloudFront

Amazon CloudFront is a content delivery network, which means it caches website content in servers around the world to deliver it faster to users. Businesses and developers use CloudFront because it reduces loading times and improves the user experience by serving content from the nearest location.

To use Amazon CloudFront, you set up distributions, which are the rules for delivering content. I set up a distribution for my website files. The origin is the S3 bucket where the files are stored.

My CloudFront distribution's default root object is index.html. This means when someone visits my website URL, they will automatically see the main homepage file.

### ✍️ What are we doing in this step?

In this step I will view my CloudFront distributed site because it lets me check if the website is loading correctly through the global delivery network.

### ✍️ Why do you think you ran into an access denied error?

the default root object was not set to index.html

![Exploring Amazon CloudFront](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_qgo7wcdt)

## Handling Access Issues

When I tried visiting my distributed website I ran into an access denied error because the default root object was not set to index.html.

### ✍️ What are we doing in this step?

In this step I will update my CloudFront origin settings because it grants CloudFront the permission needed to access my private S3 bucket.

My distribution's origin access settings were public. This caused the access denied error because the S3 bucket objects are private by default, so CloudFront cannot access them without explicit permission

To resolve the error, I set up origin access control (OAC). OAC is a security feature that lets CloudFront access my private S3 bucket without making the bucket public.

![Handling Access Issues](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_egrhntyu)

## Updating S3 Permissions

Once I set up my OAC, I still needed to update my bucket policy because the OAC just creates the permission identity, but the bucket policy is required to actually grant that identity access to the files.

### ✍️ What are we doing in this step?

In this step I will update my S3 bucket permission settings because it grants CloudFront the access it needs to retrieve and serve the website files to users.

Creating an OAC automatically gives me a policy. I could copy, which grants CloudFront permission to access my S3 bucket and its files.

![Updating S3 Permissions](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_eg98ntyu)

## S3 vs CloudFront Load Times

Load time means the speed it takes for a webpage to fully display in a browser. The load times for the CloudFront site were faster than the S3 site because CloudFront caches content on servers closer to the user, reducing the distance data must travel.

A business would prefer CloudFront when users are spread across different regions because it delivers content from servers closer to them. S3 static website hosting might be sufficient when the audience is local because it is simpler and cheaper for small-scale projects.

![S3 vs CloudFront Load Times](https://nextwork.ai/exuberant_purple_zany_armadillo/uploads/c1513937-a6bf-53e9-9512-a7d466c0e79c_12verpuh)
