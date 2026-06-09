# Project 

1.	**Project Explanation**
  -	Explain your project?
  -	What is the requirement of project?
  -	Why are we making it?
  -	What problem were the client facing?
  -	What was your role n responsibility in project?
2.	**Project Implementation**
  -	Complete Project Deployment
  -	Database
  -	Backend
  -	Frontend
3.	**Adding Automation in Project to consume time**
  -	Companies Process
  -	Software Devlopment Process
  -	Add additional features
  -	What we use Automation?
  -	Where we need Automation?
  -	Why company require it?
  -	How we implement it?

###	What is Software ? 
-	A program /application that complete any task  OR  A applications that are used to ease your problems

## Project Information
###	Client Information
-	Software - MedPharm Drugs
-	Product - PARACETAMOL
-	Organization (Clients)
-	Order PARETAMOL 10
-	Stock PARACETAL 7
-	Transition
-	Login
 
###	Problems they were facing
-	Excel Sheet Multiple Mess
-	Data Duplicate
-	Data Consistency
-	Manual Entries
-	Human Errors

###	Solution
-	Software (ERP) Enterprise resource planning
-	Types of Software
  - ERP – Enterprice Resource Planning
  - CRM – Customer resource mang.
  - SMS – Student Management System
  - HMS – Hotel Management System
  - TMS – Tickets Management Sstem
  - IVR – Calling 

-------------------------------------------------------------------
## Development projects
-------------------------------------------------------------------
 - *IT Company:* HisanLabs Private Limited
 - *Client:* Medpharm Pvt Ltd
 - *Domain:* Medical
 - *App:* ERP
 - *Team Size:* 7 - [2 FD 2 BD 1 DE 1 T 1 PM]
 - *Duration:* 9M - 12M
 
###	SDLC -> *Req - Plan - Code - test - deploy - monitor*
 
###	PLAN:
-	Tech Stack: Frontend + Backend + DB
-	F = React – modern application are mostly build using react
-	B = Springboot-java – Heavy application uses it
-	D = MongoDB – NoSQL, Query processing speed is high, No need of schema
 
###	SERVICE:
-	product-app
-	order-app
-	user-app
 
###	INFRA:
-	S3(frontend) – EKS(backend) - Atlas (mongoDB)
 
###	BRANCHING STRATEGY:
-	Repo Name - medpharm-erp
  - Main branch developer – develop 
  - Main branch Feature – feature
  - Main branch tester – testing
  - Main branch for stake holder testing – UAT (User Acceptance Test)
  - Main branch for release – Production
  - Fixing bugs - hotfix
-	PR - PULL REQUEST
-	MR - MERGE REQUEST
-	Feature - Push - PR - Code Review – accepted


###	SCRUM/SPRINT 
-	2 weeks scrum
-	Sprint Planning - 1 hr
-	Daily Standup Meet - 15 - 30 Mins - Yesterday - Today - Blocker
-	Jira Ticketing - Tickets
-	Sprint Review - 30/1Hr
-	Sprint Restrospective - 30 Min


###	Complete Project Deployment

- **Database**
  - Will require 3 database
  - User, Product, Order

- **Backend**
  - Will be deployed on EKS – Elastic Kubernetes Service
  - Using deployment in k8s -> we deploy pods
  - We will deploy 3 application – User, Product, Order
  - Using deployment our containers will get created, for container we will use Docker
  - Each Pod/Container is connected to their resp. databases
  - To expose the application we will use services (ClusterIP) – We’ll need 3 service user, product, order
  - Each service exposes its own container/pod
  - Now we will expose these services  using ingress controller(AWS inbuilt ingress controller) – it will have ingress rules (specified path based routing)
  - Ingress is exposed using load balancer 
  - We have to expose load balancer endpoint using Route53 (sub domain)

- **Frontend**
  - We will use S3 buckets for frontend
  - We will enable static website hosting – we get a endpoint
  - S3 is exposed using CloudFront – we will get endpoint we have to map it to route53 
  - And Route53 where the domain is mapped
  - DomainName is required

##	How to Explain the Project

- **TITLE:**  
  - My last project was ERP software for a pharmaceutical company they needed a application to manage there inventory, orders and products. 

- **SHORT DESC:**
  - We are working on it from last 6 months, We had a team of 7 members – 2 FD, 2 BD, 1 Tester, 1 Project Manager and I was Devops Engineer on this project.
  - I have been working on it from scratch from Creating Repository till writing a CI/CD pipeline.

- **TECH STACK:**
  - For the technology stack, the frontend was developed using React. The backend was developed using Spring Boot microservices, and MongoDB Atlas was used as the database. 
  - The application follows a microservices architecture and consists of three major services.
  - The first service is the User Service, which is responsible for user authentication, JWT token generation, role management, and organization management.
  - The second service is the Product Service, which manages product catalogs, inventory, stock tracking, and batch information.
  - The third service is the Order Service, which handles order creation, order processing, billing simulation, and complete order lifecycle management.

- **INFRA:**
  - We deployed the frontend on S3 which is exposed through cloudfront and integrated the domain with Route53 with cloudfront Endpoint – this is how the user will interact with frontend
  - Backend is deployed on EKS Cluster where we use ingress to expose the application and integrated with  subdomain. So whenever FE communicated with BE they always use these sub domain
  - And Database we deployed on Atlas MangoDB Server. 

- **BRANCH:**
  - In Branching Strategy – we implemented 4 Branches
  - Develop, Test, UAT, Prod  - apart from these we implemented 2 more branches feature and hotfix 
  - Develop branch – it is the main branch for developer and no developers were allowed to push the code directly into this branch. They always have to create a feature branch make changes and create PR to Merge Chnages after the Code Review.
  - After completing sprint the develop branch will be merged into Test Branch
  - Test  Branch -  it is the main branch for tester where usually testers do testing in next sprint
  - And  after testing if there are any bugs that are to be fixed they simply raise the bug tickets in jira 
  - After fixing the bugs we move towards the next sprint if the testers give us a green signal then the test branch is merged into UAT branch
  - Through that we provide access to our stakeholders (CLient) to review and test and when everything goes well then  We decide when to merge the code in Production Branch and Go LIVE.
  - Hotfix branch is used if there is critical bugs are found and which has to be fixed on Priority and it is created from the Production Branch and merged directly in it.
  - So this is how the complete branching strategy is implemented.

- **DevOPs Tools:**
  - Devops tools used to smoothen all these process
  - We have used GitHub to store the Source Code
  - We implemented Terraform for complete Infrasturture Deployment, all the IaC Code are also stored in GitHub
  - For Depolyment in K8s we used AWS EKS Cluster , we have used docker and all images were stored on the ECR
  - We used S3 for storing the frontend
  - We used CloudFront for CDN Network
  - We used Route53 for Domain mapping also
  - ACM we  have used for SSL Certificate
  - And load balncer, Auto Scaling, IAM – these are from AWS 

- **Jenkins Pipeline:**
  - The complete backend deployment is automated using CI/CD there we have used Jenkins Server and implemented CI/CD.
  - Where we created a 4 staged pipeline – Pull, Build, Test, Deploy
  - Pull – to pull the source code
  - Build – used docker build and pushed that image on ECR
  - Test – used to test using trivy and sonarqube
  - Deployed – and deployed it on EKS
  - This is how the complete pipeline works – for dev Branch the flow is automatic but for Test, UAT, Prod,  we have added Approval Stage in between Test and Deploy
  - Every branches is ingerated with respective pipeline using webhooks, so whenever the developer pushes the code the pipeline is triggered automatically there is no manual intervention

- **Responsibilties:** 
  - If I talk about the responsibility in this complete project. I will start with Planning Infrastructure, application, the tools which we are going to use, Github Repo, branching and more
  - I will start with Github, so my responsibility in Github was to Create and manage repos, Accept the Merge Request
  - Providing access to developers team and testers
  - manage tokens and ssh keys
  - If I found any Conflicts in branch merges then the resolution of that conflict was my responsibility
  - If talk about the Infrastructure management I have wrote the Terraform scripts
  - Secured the tfstate file in s3 bucket 
  - make sure any changes in infrastructure should be done using terraform
  - I have also written  dockerfile for microservices after discussing with developer
  - I have also written manifest files for the complete deployment, service and ingress
  - Deployment of Infra on  EKS, S3, MongoDB server creation I was responsible for it
  - I have also Setup the Jenkins server bcoz there were no CI/CD before that and wrote the CI/CD Pipeline - Fix
  - I am also responsible for Documentation maintaining that was a major responsibility – taking care for tickets 
  - If any issues raise , so finding the root cause of it and noting down in the tickets and  documenting it
  - So here is the complete workflow of the project and its explanation.

-----------------------------------------------------------------------------------------------------
# Day -2