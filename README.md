Designed and implemented a highly available 3-tier web application architecture on AWS using VPC, EC2, RDS and S3.
Configured public and private subnets with security groups to isolate Web, Application and Database tiers.
Hosted application code in Amazon S3 and deployed it to EC2 instances using IAM roles for secure access.
Configured Node.js application servers and managed application processes using PM2.
Deployed MySQL database on Amazon RDS and configured connectivity from application servers in private subnets.
Implemented internal and external load balancers to distribute traffic between web and application tiers.
Configured Nginx as a reverse proxy to route API requests from the web tier to the application tier.
Implemented high availability and fault tolerance using load balancing across application components.



## Architecture Overview
![Architecture Diagram](https://github.com/aws-samples/aws-three-tier-web-architecture-workshop/blob/main/application-code/web-tier/src/assets/3TierArch.png)

In this architecture, a public-facing Application Load Balancer forwards client traffic to our web tier EC2 instances. The web tier is running Nginx webservers that are configured to serve a React.js website and redirects our API calls to the application tier’s internal facing load balancer. The internal facing load balancer then forwards that traffic to the application tier, which is written in Node.js. The application tier manipulates data in an Aurora MySQL multi-AZ database and returns it to our web tier. Load balancing, health checks and autoscaling groups are created at each layer to maintain the availability of this architecture.



