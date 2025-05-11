Amazon EC2 stands for Amazon Elastic Compute Cloud.

### Amazon EC2 Instance Types
***

1. **General purpose Instances**
    They provide a balance of compute, memory and networking resources.
    You can used them for 
     1) Application Servers
     2) Gaming Servers
     3) Backend Servers for enterprise applications
     4) Small and medium databases

1. **Compute Optimized Instances**
     They are ideal for compute-bound applications that benefit from high-performance processors.
     You can use them for 
     1) High performance web servers
     2) Compute intensive application servers
     3) Dedicated gaming servers
     4) Batch processing workloads

  1.  **Memory Optimized Instances**
      They are designed to deliver fast performance of workloads that process large datasets in memory.
      You can use them for 

      1) When you need large amount of data to be preloaded before running an application. This scenario may be high-performance database or workload that real-time processing of large amount of unstructured data.
      

 1. **Accelerated computing Instances**
     They use hardware accelerators or coprocessors that perform some functions efficiently then running on a CPU. Hardware accelerators are components that expedite data processing.
       You can use them for 
      1. Floating point number calculations
      1. Graphics processing
      1.  Data Pattern matching
      1. Graphics applications
      1.  Game streaming
      1. Application streaming


1. **Storage Optimized Instances**
      They are designed for workloads that require high, sequential read and write access to large datasets on local storage. 
      You can use them for 
      1. Distributed File Systems
      1. Data warehousing systems
      1. High Frequency Online transaction processing (OLTP) systems.
      

### Amazon EC2 pricing

***

1.    **On Demand Instances**
      They are ideal for short term, irregular workloads that cannot be interrupted. No upfront costs or minimum contracts apply.
      Instances run continuously till you stop them and you pay only for what you use.
      Sample use cases
      1) Developing and testing applications and running applications that have unpredictable usage patterns.  
      3) Not recommended for workloads longer than an year, use Reserved Instances instead.


1.    **Reserved Instances**
      They are billing discount applied to on Demand Instances. You can purchase them for 1 year or 3 year term.
      They are 2 types.
      1) Standard Reserved Instances
         This option is a good fit if you know Instance type, size, Region, Platform, Tenancy and availability zone.
      2) Convertible Reserved Instances
         If you need to run EC2 instances on different availability zone or different instance type, then Convertible Reserved Instance is right option.

1.    **EC2 Instance Savings plan**
      EC2 Instance Savings plan reduces your EC2 instance costs when you make an hourly spend commitment to an instance family and region for 1 or 3 year term.This term commitment results in upto 72% savings as compared to on demand rates. You have the benefit of saving costs of running any instance of EC2 family in chosen region regardless of Availability zone, instance size, OS or tenancy. You don't need to commit to certain number of EC2 instances for this plan.


1.    **Spot Instances**
      Spot Instances are ideal for workloads with flexible start and end times or that can withstand interruptions. They offer savings upto 90% than on-demand rates. Example is background processing job that can start and stop as needed.

1.    **Dedicated Hosts**
       Dedicated Hosts are physical servers with Amazon EC2 instance capacity that is fully dedicated for use. Dedicated Hosts are most expensive. You can purchase On-demand Dedicated Hosts and Dedicated Hosts Reservations. You can use per-socket, per-core or per-VM software licenses to help maintain license compliance.

### Scaling Amazon EC2

***

Amazon EC2 AutoScaling enables you to automatically add or remove EC2 instances in response to changing application demand.
You can use 2 approaches.
1) Dynamic scaling - responds to changing demand.
2) Predictive scaling - automatically schedule right number of EC2 instances based on the predicted demand.

When creating an Autoscaling group you can set
1) minimum capacity - Minimum number of EC2 instances that will launch.
2) desired capacity - Desired number of EC2 instances to launch. If not specified, defaults to minimum number of EC2 instances.
3) maximum capacity - Maximum number of EC2 instances to launch.

Elastic load balancing is AWS service that automatically distributes the incoming traffic to EC2 instances. A load balancer acts as a single point of contact for your auto scaling group.

### Amazon Simple Notification Service (SNS) 

***

Amazon SNS is a publish/subscribe service. Using Amazon SNS, a publisher publishes message to subscribers.Subscribers can be web servers, email addresses, AWS lambda functions or others. 

Amazon SNS can 
1) Publish updates from a single topic
2) Publish updates from multiple topics.

### Amazon Simple Queue Service (SQS)

***

Amazon SQS is a message queue service. Using Amazon SQS you can send, store and receive messages between software components without losing messages.In Amazon SQS, an application sends message to the queue. A user or service retrieves message from queue, processes it and deletes it from the queue. 
For decoupled applications and microservices, Amazon SQS enables you to send , store and retrieve messages between various components.

### AWS Lambda

***

AWS Lambda is a serverless compute service that lets you run the code without needing to provision or manage servers.
You only pay for the compute time you use. 

How AWS Lambda works.
1) You upload your code to Lambda.
2) You set your code to trigger from an event source such as AWS services, mobile applications or Http endpoints.
3) Lambda runs your code only when triggered. 
4) You pay only for the compute time you use.

### Amazon Elastic Container Service (Amazon ECS)

***

Amazon ECS is a highly scalable and high-performance container management system that enables you to run and scale containerized applications on AWS.
Amazon ECS supports Docker containers.
ECS supports use of open-source docker community edition and subscription based docker enterprise edition.
With Amazon ECS, you can use API calls to launch and stop docker enabled applications.

### Amazon Elastic Kubernetes Service (Amazon EKS)

***

Amazon EKS is a fully managed service that you can use to run kubernetes on AWS.

### AWS Fargate

***

AWS Fargate is a serverless compute engine for containers. It works with both Amazon EKS and Amazon ECS.
When using AWS Fargate , you do not need to provision or manage servers.





