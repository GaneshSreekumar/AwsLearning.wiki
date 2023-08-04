Class 1:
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














    
  




































































