# The Punch's AWS Stack Overview
This document explains every cloud service used in The Punch backend, what it does, and why we use it

***

## ⭐️ Amazon Web Services (AWS)
### What it is:
The cloud platform hosting all Punch backend infrastructure.
### Why we use it:
* Industry standard
* Scales well
* Fine-grained control over servers, databases, and storage
* AWS is the umbrella, everything below lives inside it.

## ⭐️ Amazon EC2 (Elastic Compute Cloud)
### What it is:
A virtual Linux server (basically a computer in the cloud).
### What runs on it:
* Node.js + Express backend
* API routes (posts, users, likes, follows, comments)
* Business logic
* Authentication middleware
### How it works:
* You SSH into the instance
* Code lives on the server
* You pull updates from GitHub
* You restart the Node server when deploying changes
### Why we use it:
* Full control over environment
* Simple mental model (it’s just a server)
* Perfect for early-stage + capstone projects
* Easier debugging than “magic” serverless setups
### Key concept:
EC2 = where your backend code actually runs

## ⭐️ Amazon RDS (Relational Database Service)
### What it is:
A managed MySQL database hosted by AWS.
### What’s stored here:
* Users
* Posts
* Comments
* Likes
* Follows
### How it works:
* EC2 connects to RDS over the network
* RDS handles backups, uptime, patching
* You never SSH into RDS — it’s DB-only
### Why we use it:
* Safer than running MySQL on EC2
* Automatic backups
* Easier scaling later
* Cleaner separation of concerns
### Key concept:
RDS = persistent data layer

## ⭐️ Amazon S3 (Simple Storage Service)
### What it is:
Object storage for files (images, media, uploads).
### What we store here:
* Profile pictures
* Future post images
* Basically, any user-uploaded media
### How it works:
* Backend uploads files to S3
* S3 returns a public (or signed) URL
* URL is stored in RDS, not the image itself
### Why we use it:
* Way cheaper than storing images in DB
* Designed for static files
* Extremely scalable
* Industry best practice
### Key concept:
S3 = file storage, not logic

## ⭐️ AWS IAM (Identity & Access Management)
### What it is:
Permission system for AWS resources.
### What it controls:
* EC2 access
* S3 read/write permissions
* Service-to-service security
### How it works:
* Roles define what a service is allowed to do
* EC2 gets a role that lets it talk to S3
* No hard-coding AWS secrets in code
### Why we use it:
* Security best practice
* Prevents credential leaks
* Required for production setups
### Key concept:
IAM = who is allowed to do what
