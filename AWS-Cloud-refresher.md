**## Class 1:**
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



Agenda Day 2:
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


Agenda Day 3:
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

         
Agenda Day 4:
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


Agenda Day 5:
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





























































 
          
