## Class 1:
My Intro
Participant's Intro


Ground Rules:
 - Default - Mute
 - Use chat for communication. May use voice if needed
 - Refresher Course
    - Fast Paced

================================================
Course Agenda
 - Anaytics Services [ More Detail
   EMR + Athena + Glue + Lambda + Step Function + Data Pipeline + KInesis + QuickSight + Redshift
 - Other Services [ Overview]
    - IAM, EC2, S3, DYnamo DB, RDS, API Gateway, Route 53, VPC


RDBMS -> ER Model
DW -> Dimesional Modeling
     Star Schema , Snowflake

=================================
Day 1
 - Overview
 - EC2
 - EMR

Day 2:
- S3
- EMR Vs Glue
- Glue

==========================================================================================================================
What is CLoud Computing?
  - Accessing IT resources [machine, database, network etc] over the internet as a SERVICE
  - On demand computng [as soon as or whenever]
  - PAy as you Go
  - Shared Pool of resources

Categorize - Service Models:
- IaaS -> Infra As a Service
          Building blocks of IT[machine] as a service
- PaaS -> Paltform as a sevice
          Building Block of IT + Run time Env
          Machine + Tomcat is installed
          Elastic Beanstalk
- SaaS -> SOftware As a service
         Machine + Run Time Env + SOftware code deployed
             eg dropbox, salesforce, web mail, gmail

- FaaS -> Function As a Service [lambda]
- DBaaS

IaC -> Infra As Code -> CLoud Formation/ Terraform


Categorize - Deployment Models
- Public, Private, Hybrid Cloud

POpular Cloud Vendors
 - AWS/Azure/GCP*

How do you choose a cloud vendor
- Cost
- Regional Presence
- Documentation
- Specific Service
- Support
- Free Tier Usage
===========================================================================================================
AWS 
- Global Infra
    Regions [ Every region has atleast 2 AZs)
        - AZ -> Data Center /isolated
        - Edge Location [ cache your data/ low latency]
                 CDN [CLoud Front]
              A site that CloudFront uses to cache copies of your content for faster delivery to users at any location. 

- EC2
 - virtual machine
 - AMI
     - Market Place (Paid)
     - Free Tier
           m5.xlarge -> 
            m-> instance class
            5-> Generation
            x-> size

           COmpute (C) --> MAchine LEarning
           Memory (R) -> In memory Processing

Types of EC2 instance (Price)
 - On demand
 - Reserved Isntance
 - Spot Instance (upto 90% cheaper)
     0.00335
     0.00338


Types of IP address:
- PUblic Vs Private Vs ELastic IP
- Public IP changes if you stop and start a machine
- ELastic IP will be charged if it is not connected to a running instance

=================================================================================================
EMR
 - Managed Hadoop/Spark on AWS
 - Usecase: Heavy Transformation on Big Data
             - Typecasting
             - Encrypting (Masking)
             
- Decouples Computing(EC2s) and Storage (S3)



What is Big Data i.e parameter
- 5Vs
   - Volume (size)
   - Variety (Different formats/different sources)
   - Velocity (pace at which data is coming)
   - Veracity (Quality)
   - Valence (How much data is connected)

Big Data Analyitcs
  - We need to generate VALUE of this BIg data

BEfore we do analyitcs, we need to HANDLE Big data
HANDLE : Storage + Processing

 Processing: Transformation / Filtering / Encrichment/Cleaning

Two Popular Tools for handling Big Data:
- Hadoop [ Batch Processing/ data is at REST]
    Keeps on writting/read data on Disk
- Spark [ In Memory/ Real Time Processing/ data streams]
   Operations happens in memory 
     - DAG- Optimized flow of execution [Tasks]


Hadoop Ecosystem:
- HDFS -> Storage
- Map Reduce -> Processing
- YARN -> Resource Manager
- COmmon Libs
- Sqoop
- Pig 
- Hive
- Flume (send Logs)
- Hue
- Hbase
- Zookeper (Internal Coordination)
- Spark


Hadoop has many distributions
- CLoudera
- Hortonworks
- MapR
- EMR


Features Hadoop:
- Distributed Processing across multiple commodity hardware
- Fault Tolerant (HA)
- Doug Cutting
- Name Node -> Data Nodes



Data Source ----> Queue/Broker(Kafka)  -> ETL --> STorage ---> Analyis(Descriptive/ Predictive)

Analyitcs
- Descriptive -> What happened in Past
- Predictive -> Based on past data, we train a machine (algo) --> Model



## Agenda Day 2:
- QUick recap
- EMR Demo
   - Common Issues
   - Submit a spark -job
   - Programmatically create a cluster/destroy
   
Note: boto3 a pyton library to interact with aws services

- Glue
   - ETL
   - Data Catalog [ Schema Discovery using crawlers, Table Defination]
   - Demo
- EMR Vs Glue
- Big Data usecases
- Data Pipeline
==============================================================================
Quick recap
 - Region  -> AZ
           -> Edge location
- EC2
    - AMI, SG, Key Pair, EBS, Bootstrap
    - Purchase option - On Demand, Reserved, Spot Instance
    - Family of EC2s
- EMR
   - Hadoop Vs Spark
   - Hadoop Ecosystem
   - Why Hadoop
   - Name Node Vs Data Node
   - Master/Core/Task
       Master/Core/Task Node can have spot instances

Lets go to the EMR demo


ssh -i emr-demo-key-123.pem hadoop@ec2-18-141-191-117.ap-southeast-1.compute.amazonaws.com
=========================================================================================================
AWS Glue
- Two Main Purpose
   1. ETL
      There are many ETL tools available
        - Informatica, Talend, Ab Initio ....... [Readymade Tools]
        - Hadoop/Spark [ Write your code]
      - GLue is serverless
      - Pay as you go
      - UI based flow, makes it user friendly
      - no need to manage spark under the hood
      - Run ETL Jobs
      - Jobs can be triggered/sheduled/on demand
      - ETL jobs under the hood uses Spark
      - Automatic Code generation in Glue. Can modify this code
      - Can write spark script from scratch. 
      - DYnamic Frames is a collection of dynamic records [like a dataframe]
      - filerting/ drop null fields/joins
      - remove duplicate records
      - csv, avro,parquet, xml,json
      - EMR Vs Glue
          EMR Cost : YOu have an extra job to do i.e need to decide on no. of core nodes/task/configure
          Glue Cost: No need to configure EC2 as it is serverles. Less Effort as compared to EMR

          Glue can be cheaper in some situation :
               In case you have limited no. of jobs to be executed 

          EMR = Spark + Haddop Things
          Glue = Spark only

         EMR/Glue  -> Transformation is the common



   2. Data Catalog
         - Central metadata repo for your data lake [i.e S3]
               What is Datalake: Store structured/semi structured/unstrcutured in a low cost way
         - It creates a layer on top of data stored in places like S3
         - Unstructured data can be treated as Structured data i.e it converts unstructured data to structured
         - It publish table to be used - Athena/EMR/Redshift
         - Hive - Lets you run SQL like queries for your data stored in Hadoop/HDFS
         - Glue catalog can act as HIve metastore
         - Can import existing Hive Metastore
         - Only table defination (i.e schema) is stored in data catalog. Data stays in S3 only


Tomorrow
- Data Pipeline
- Lambda
- Step Function Vs Data Pipeline


## Agenda Day 3:
- Quick recap
- Lambda
    - What/Why/How?
    - 3 Demos
- Big Data usecases
- Data Pipeline
=============================================================
Recap
 - EMR
    - Create a cluster
    - Ran a Spark Job
    - Data was in HDFS
    - Can read data from S3
    - Core/Master/Task -> Spot instance

- Glue
    1. ETL
        - UI Basesd/ USer friendly
        - Pay as you go/ Serverless
        - Spark Job
        - Can write our own Pyspark Script
        - Demo
    2. Data Catalog
          - Table discovers using crawlers / defination/schema
          - Metastore
          - Unstructured data to structured
          - We made some arrangements for the data in S3 so that it can be queried using SQL

=================================================================================================
EMR Vs Glue
  Common -> Tranformation [Processing], Both ETL

=============================================================================
Lambda
 - Write a function [i.e Business logic scope is small]
 - Serverless [ No need to Provision Servers]
 - Automatically Scalable [ We can specify RAM]            
 - Concurrent Execution [1000 -> LImit can be extended]
 - Pricing
    - Pay per request
    - pay as per the execution time [ 3ms]
    - Total no. of request
    - Free Tier -> 1 Million Request , 4lakh GB sec of compute time
- EC2 Vs Lambda
   EC2 machine needs to be running 24 X 7 . We need to pay cost for 24*7

- Lambda maximum execution time limit -> 15 minutes

- Lambda function has to be triggered from somewhere:
    - S3 
    - API Gateway
    - Code Commit
    - Add a record in DYnamoDB
    -
    -
    
- Write code in multiple languages
    - Java
    - Python
    - Node.js
    - Go
    - Ruby

Some extra Points:
- Using CLoud Watch EVent Bridge, we can schedule the trigger of Lambda Function
- To run docker image in amazon , we can use ECS (fargate)
- To run Lambda container image, we need to implement Lambda Runtime API


=============================================================================================
DataPipeline
 - Orchestration [ like Airflow, Azure ADF, Ozzie]
 - EMR can be a step in Data Pipeline
 - No custom resources
 - REadymade copy from one source to other like S3 to DynamoDB
 - Need to take care of Lifecycle of EC2.
 - Data Sources can be on premise

         
## Agenda Day 4:
- Recap
- Athena
   - WHy/What/Where
   - Demo
 Query(SQL) data stored in S3
  - Glue catalogue
- IAM 
    - Users/Usergroups
    - Roles
- Some more Misc topics
=====================================================================
Recap
- EMR -> Processing data using hadoop/Spark
       - Pyspark/ Scala
- Glue
    -> Managed/Serverless ETL
    -> Quick and easy way to get started on ETL things
    -> UI
    -> Pay as per the usage (i.e one ETL job)

- Lambda
    - FaaS
    - Write a function
    - We can call one lambda function from other lambda function
    - Lambda can be triggered from:
               - S3
               - API Gateway
               - Cloud watch Event Bridge
               - Code Commit
   - Can be written in many languages
             - python
             - java
             - nodejs (Java Script)
             - RUby
             - Go

   - Max execution time : 15 minutes
   - EC2 Vs Lambda
============================================
ec2 ->
=========================================================================================================
Athena
 - Using SQL query you can analyze data stored in S3
 - Athena is Serverless
     i.e no infra to set up or manage
 - pay only for the queries you run
 - Athena scales automatically
 - Queries run in parallel - so results are faster with even large dataset and complex queries
 - No data warehouse or CLUSTERS to manage

- When should we use Athena?
  - Perfect for infrequent queries on huge data set e.g log analysis
  - Data in S3 as csv, json (No need to load data in Athena)


Handson  - 10 minutes Athena
 12:02 pm

=================================================================================================
IAM 
 - Identity and access management
 - Using IAM, we can give permissions to an user/usergroup
               for.eg Sagar (user) can access only EC2 and S3. He can access only thorugh management console
 - [ROLE] Using IAM, we can give permissions to aws resource (like ec2, lambda)
      for.e.g Ec2 (aws resource) can access S3





AWS can be accessed in two ways:
1. Management Console
2. Programmatic Access
          - APIs (SDK) e.g boto3
          - CLI -> command prompt


## Agenda Day 5:
- Quick Recap
- Databases
   - Types of databases
   - RDS
      - Benefit of database in cloud
      - Demo
      - Connect to RDS using some client

- Load Balancers
    - Demo
    - Theory
========================================================================
Quick recap
- Athena
   - Query data stored in S3
   - Pay per query
   - Serverless
   - Arrangements - S3 data to be available as a table (Glue data catalog)
       - Crawler/Discovers Schema
- IAM
   - Role
   - User/Usergroups
   
Permission (Policies)
  AWS resources can be access in 2 ways:
   - MC
   - Programmatics
          - API/SDK
          - CLI

====================================================================
Types of Databases:
1. RDBMS [ Relational Database Management System] OLTP
     - Structured Data [ Rows and columns]
     - Relationship in data
   e,g of RDBMS -> MySql, Oracle, MSSQL, Aurora, Postgresql, Maria DB     

2. NoSQL
    - Big data
    - Unstructured Data
  Typs of NOSQL databases:
    - Key Value -> Redis, DYnamoDB
    - Document Oriented -> MongoDB, ElasticSearch, Amazon DocumentDB
    - Columnar (High Transaction) -> Cassandra, Hbase, Amazon Keyspaces
    - Graph Database -> Neo4j, Neptune

CAP -> Consistency, Availability, Partition Tolerance

 Datawarehouse
    - Historial data
    - Complex Query
    - Dimesnioal Model  
    - OLAP

===========================================================
Lets talk about RDBMS flavour in Amazon i.e RDS

RDS Benefits
- High Availability
- Backups
   - Manual
   - Automatic Backup
- Managed Database
   - You will get an endpoint
   - You dont need to worry about on which machine this RDS instance is running
   - Security
- Auto Scaling
    [Vertical]
- Minor version upgrade [Automatic] e.g 5.6 -> 5.7
- Multi AZ support (not available in free tier)
   - copy of your data will be created in other AZ
- Read - Replicas
   More users access your DB, the performance will not suffer, if we increase number of read replicas.

AWS cost calculator
 https://calculator.aws/#/

Practice RDS & QA
 12:05 pm

=============================================================================================================
Load Balancer
- Distribute the load
    - Available
    - High Performance

ASG -> Auto Scaling Group
  


Few important configurationto be done to enable autoscaling
1. AMI
2. Metric -> What is the RULE to add/reduce the machine(s)
       e.g Increase no. of machines if "CPU utilization" is 85%
           Increase no. of machines if "total no. of requests" > 1000
3. Min and Max machines
    Min = 2
    Max = 10
4. Which Load Balancer is connected to ASG
5. Warm up/Cooling

================================================
Tomorrow Session
- VPC
   - Subnet
   - Subnet Mask [CIDR]



## Agenda Day 6:
- Quick recap
- VPC
   - WHAT/WHY/WHERE
   - Demo [ Detailed Demo]
=====================================================================
Recap:
 - Types of Databases
    1. RDBMS
           RDS -> Mysql, oracle.......
    2. NOSQL
         DynamoDB
- Benefits of using RDS
   - Multi AZ support
   - Automatic Backup
   - Read Replicas
   - Minor Version Upgrade
   - Autoscaling

Load Balancer and ASG
 - Availability/Performance
 - ASG
   - AMI
   - Metric - Rule -> CPU utilization/No. of requests
   - Min, Max
   - Load Balancer
   - Warm/Cool 

======================================================================
VPC [Virtual Private Cloud]
 - Private place within AWS
 - Can set security rules at network level/Subnet level
 - Provides Full control on your network
 - Specify your own private IP address


Summary -> More control on our network -> better security

VPC Components:
- Subnet
   Subnetwork i.e a small network within a big network

- Subnet Mask [10.0.1.23/32]
    - Decides the SIZE of the network/subnetwork
        /24 is smaller network than /16

   X.X.X.X   /24

- Internet Gateway
   - To provide internet connectivity within your network

- Route Table
   - Decides how the network packet will travel within the network

- ACL [ Access Control List]
   - Firewall Rules which are required to control traffic at subnetwork level



## Agenda DAy 7:
- Quick Recap
- Storage
   - S3 [Simple Storage Service]
   - EBS Vs EFS Vs Instance Store
- Dynamo DB
=====================================================================
Recap
 - VPC
   private space in public cloud
   control on the security
   Components
      - Subnet
      - Subnet mask -> size of the network /24
      - Internet Gateway
      - Route Table
           - Routes
      - ACL [ Firewall settings at subnetwork level]
           ACL Vs EC2 Security Group

     - VPC Peering
     - VPC flow logs -> Debug your network
=========================================================================
What is S3 ? Why S3? 
- Simple Storage Service
- used to store objects [e.g files - pdf, mp3, mp4]
- Storage Architectures
      - Object Based Storage [e.g S3]
           You cannot store a database or OS 
      - Block Based Storage [e.g EBS, HDFS]
- S3 provides most cost efffective way to store data
- Store a file of size 1b to 5TB
- Free Tier Limit : 5GB
- Durability -> 99.999999999 %
- High Availability [ data is duplicated across multiple AZs]
- Usecase
    S3 -> Cloud Front (CDN) -> Edge Location
    S3 is used to make Data Lake / Lake House
- We need to create a bucket
   - Bucket should have a unique name
- features 
   - HA
   - Static Web Site hosting [no server]    
   - Versioning
   - Stoarge Classes in S3
   - Logging
   - Life Cycle Managment

=====================================================================
EBS Vs EFS Vs Instance Store

EBS:
 - Block Storage
 - Types of EBS
    - SSD general
    - SSD Provisioned [IOPS] -> e.g Cassandra
    - HDD
        - Magnetic
 -> EBS is attached to EC2
     EBS and EC2 must be in same AZ
     One EBS can be attached to only 1 EC2*
     Not automatically Scalable

To solve these challenges, we have EFS [Elastic File System]

===================================================================
Dynamo DB
- Key-Value NOSQL Data base
- Create Tables
     - Items
- Partition Key [helps you search faster]
- Primary Key = Partition Key
- Primary Key (COmposite Key) = Paritition Key + Sort Key
- Secondary Indexes
   Local Secondary Index -> Parition Key is same and sort key can be different
   Global Secondary Index -> Searches across all paritions

- Query (Faster)  Vs Scan
- Typical usecase of DYnamo DB
   - Millions of records added every minute, needs to be stored in
    a distributed machines. Single Digit Latency less reponse time)
- Performance of DYnamo DB   
   - RCU
   - WCU


====================================================
Dynamo DB 
- Practice 
- Q/A

12:35 pm


## Agenda Day 8:
- Quick Recap
- Route 53
- Cloud Formation
==============================================================
Recap
 - EC2, VPC, Athena, Glue, EMR, S3, EBS Vs EFS, Dynamo DB,
   Lambda, RDS, Data Pipeline


Data Pipeline (Data Flow) Vs Step Function (Business Flow)

=============================================================
Route 53
- is used for 2 main purposes
1. DNS (Domain Name System)
2. Purchase a domain name
  
   Popular Domain Provider (registras)
   - GoDaddy
   - Google
   - AWS


DNS
 - Domain Name System
   Mapping

Domain Name Vs IP address is stored in DNS
            VS ELB EndPoint
            Vs S3 static websie End Point
            Vs 

DNS Mapping follows routing policy

Steps to configure a DNS in Route 53
1. Create a Hosted Zone (.5 dollars will be charged)
2. Create a record set
3. Within Record set we do 2 things:
    - Create a mapping
    - Define a routing policy

Please go through route 53
 11: 40 am

=============================================================
- Cloud Formation
  - IaC [ Infrastructure As Code Tool]
  - here we write a code, this code generates infra
  - offering from AWS

Cloud Formation Vs terraform
Terraform is an open source software which is also IaC.
    Benefit of teraaform : Same code can work for all cloud
    provides

If you have to create 2 EC2/ 2ELIP/ 1 ELB/ 2 S3 buckets multiple times:
- Management Console
- CLI/SDK

If we write a script/code (Json/YAML) for setting up this infrastructure, it will save a lot of TIME

====================================================
More Details of Cloud Formation:
 - template [Json/YAML]
 - Components of template
    - resources
    - paratmeters 
    - Mapping
    - conditions
    - intrinsic function


==========================================
Practice Cloud- Formation
 12: 15 pm


Any questions, you can ask 
   

SQS, SNS, redshift, CLI, ECS, CLoud Trail, CLoudwatch



## Agenda DAy 9:
- Quick recap
- SQS [Queue] & SNS [Notification]
- Cloud Watch
    [can create alarms]
- End to end Usecase

======================================================
Recap
- Route 53
   - DNS [ Domain name Vs IP]
   - Domain Name registration
- CLoud Formation
  - IaC tool
  - automatically create resources by just writing a code/script
     [yaml/Json]  



EC2 [t2.micro -> 1 GB RAM] -> 750hrs per month is free
                              744 < 750
RDS [ t2.micro -> 20GB] -> 750hrs
domain name : 12 dollars per year 
Route 53 -> 0.5 dollars per month

===============================================================
SQS
-> Simple Queue Service
-> First Service invented by AWS
-> Broker [Hold the messages]
-> Why we need a queue?
    Producers -> Consumers
   SOmetimes producers are faster than consumers. SO we need a buffer to store
   mesages, so that the messages are not LOST.
- Some more Queues?
     - MQueue, RabbitMQ
     - Kafka, Kinesis [ More than a Queue]
- SQS features
   - Messages needs to be pulled by Consumer(s)
   - Message size is 256KB
   - SQS Standard [ Best effort for ordering]
     SQS FIFO
   - Examples of consumers
           - Java app running in EC2
           - Lambda
           - Many more
 - More low level details
    EC2 (consumers) scale these consumers using ASG
    e.g If my messages increased to 20000, trigger a consumer via ASG
- Visibility Time out
   - If the message is not consumed by the consumer in 30 sec, message will be
     send back to the queue


Producer sends message to Queue
COnsumer polls the message
Imp: After consuming the message, the consumer should delete the message. This deletion
    is a confirmation/acknowledgement of message is consumed

====================================================================================
Kafka Vs Normal Queue
- Different topics in kafka
- Multiple consumers can consume messages from Kafka. Each consumer
  keeps the track of messages it read.


===============================================================================
SNS
- Simple Notification Service
- Messages are PUSHED to subscribers
- Publisher/Subscribers
How it works?
- We first need to create a TOPIC [ channel name]
- We can have multiple topics [placeholders]

SNS + ELB + EC2 + CLoudwatch

What is cloud watch?
- two things
    - Create alarms
         Alarms = Rule create on some metric [e.g cpu utilization]
    - Create logs
        lambda logs gets generated in cloud watch


## Agenda Day 10
- Quick Recap
- Kinesis
- Redshift
=====================================================
Recap
 - SQS
    Producers & Consumers
    FIFO/Standard
    PULLED by consumers
 - SNS
    Publishers & Subscribers
    Topic
    PUSHED to subscribers

- End to ENd Use case
   - Cloud Watch - created an alaram on metric [i.e       HealthyHostCount]
   - ELB
   - EC2
   - SNS Topic
   - Subscriber Email

================================================================
Kinesis
 - Amazon's Kafka [ Managed Kafka by AWS]
 - Main Purpose of Kinesis : Gathers/Ingest of real-time data
 - Examples of real-time data: logs/metrics/iot
 - Highly avaialble : Data is replicated across 3 AZ
 - Advantages -> Can Scale/Real Time Analytics
 - Usecases -> Fraud Detection, Ecommerce

Kinesis:
 - Kinesis Data Streams (Main): Gathers/Ingest of real-time data [at avery low latency]
 - Kinesis Analytics : Real Time Analyitcs on streams
 - Kinesis Firehose : Load streams into S3, Redshift, ELasticSearch

Kinesis Streams ---> Kinesis Analytics ---> Kinesis Firehose [S3/redshift]

Low Level Points
- A kinesis data stream is a set of shards. Each shard has a sequence of data records.
- Each data records has a sequence number that is assigned by kinenis streams

Kinessis Streams are divided into shards
Data is retained 24hrs by default and upto 7 days
Ability to replay/reprocess data
    - Mutiple application can use same streams of data [for different analysis]

Billing per shard

===============================================
Redshift:
- Fully Managed DW
- Petabyte Scalable
- Designed for OLAP (Not for OLTP)
- 10X better performance than other DW
- SQL Interface
- Scale up/down
- Built in Replication & Backup
- Monitoring using CLoud Watch
- LEader Node & Compute Nodes
- Connect to S3 via Redshift Spectrum (something like Athena)
- Query exabytes of unstructured data in S3 (without loading data in redshift cluster)
- Horizontally scalable
- Limitless concurrency

Very clear to follow link for practice:
 https://docs.aws.amazon.com/redshift/latest/gsg/rs-gsg-sample-data-load-create-cluster.html

=======================================
Tomorrow:
 Q/A
 ECS (Docker/Fargate) -> Bonus Lecture
 Code Pipeline
 Code commit
 Certification related any question
   SHort notes / exam prep
 Summary


## Agenda Day 11 [Last Day]:
- Quick Recap
- ECS - ELastic Container Service
     Docker
- Code Pipeline, Code Build, Code Commit
- Summary and Q/A
===============================================================
Recap
 - Kinesis
    1. Kinesis Data Streams Main Purpose -> Ingestion of real time data (logs, metric, iot, clicks)                            
    2. Kinesis Analytics
    3. Kinesis Firehose -> sink data to s3, redshift

Demo
  - aws user via CLI
  - Created a kinesis stream
  - Put the records
  - retreive the record [ shard iterator]

- Redshift
   - Datawarehouse
   - OLAP [Online analytical Processing] 
       a lot of historical records and you want to tun a complex query[analysis]
       Very less updated and mostly we query historical data. 
  - Behind BI tool[helps in easy analyis by drag and drop/maps/pie chart), we have Datawarehouse
  - Datwarehouse
         - DImensional Modeling
             - Star Schema
             - Snowflake Schema

  - Scalable
  - Leader Node and COmpute Nodes
  - Redhshift spectrum - is compareable to athena i.e you can query data stored in S3
  - Redshift can be compared with Synapse [Azure]

======================================================================================================================
ECS
 - Elastic Container Service
 - Service from amazon which is used to manage docker images(i.e containers)
 - These docker images can be stored in 2 places:
     1. Public Repo [ Docker Hub]
     2. Private repo [ECR]

Crash Course on Docker:
Why Container?

Software Code (Tested on Windows/works fine) ---> Same software code - Doesnot Work (Linux -Production) 

Conclusion -> The issue was due to Environment


Software Code + Environment = Docker Image 

This Docker Image is static in nature. When we run this Docker image, we call it as Docker container
 
   Docker Image [Static] ------------> Runs as Docker COntainer

Dokcer image/container these words are used interchangeably


When we run a docker image we call it as container


If we have hundreds of docker images, we need to manage/orchestrate them. To achieve this we have following option:
- ECS (ELastic Container Service)
- Kubernetes
- Docker Swarm

=========================================================================================================
Devops = Development + Operation

Aim of Devops = Rapid Sofwtare Development. Here we use set of tools to automate development and integration[ CD/CI]

CD -> Continous Deployment
CI -> COntinous Integration

===========================================================












































