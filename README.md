# Data Engineer (ETL) Project – Apache Spark with AWS Glue

Welcome to my Data Engineering (ETL) project. In this project, we will build an end-to-end ETL pipeline using Apache Spark on AWS Glue, Amazon S3 for storage, and Amazon Redshift for analytics.  

**Note:** Running this project on AWS may incur costs. Please remember to delete jobs, clusters, and resources after use.

---

## Table of Contents
1. [Create IAM Role](#create-iam-role)
2. [Set Up S3, Glue Database, Table, and Notebook](#set-up-s3-glue-database-table-and-notebook)
3. [Transform Data](#transform-data)
4. [Create Redshift Cluster](#create-redshift-cluster)
5. [Load Data into Redshift](#load-data-into-redshift)
6. [Conclusion](#conclusion)

---

## Create IAM Role
- Go to **AWS IAM → Roles → Create Role**  
- Use case: **Glue**  
- Attach policy: **AdministratorAccess**  
- Role name: `IAM-Role-etl-project`

---

## Set Up S3, Glue Database, Table, and Notebook
First, create an S3 bucket and folder structure. Go to **AWS S3 → Create bucket** and name it `etl-project-for-medium`. Inside the bucket, create a folder called `etl-project-for-medium-database`, and then create two subfolders: `raw_data` and `transformed_data`. Upload the dataset file `marketing_campaign.csv` to the `raw_data` folder.  

Next, create a Glue Database. Go to **AWS Glue → Data Catalog → Databases → Add Database** and name it `etl-project-for-medium-database`. Set its location to the S3 URI of the database folder. Then, create a table using a Glue Crawler. Name the crawler `etl-project-for-medium-crawler`, set the data source as the `raw_data` folder in S3, choose the IAM Role `IAM-Role-etl-project`, set the target database to `etl-project-for-medium-database`, and run it on-demand. After running the crawler, verify that the table schema is created successfully.  

Finally, create a Glue Notebook job. Go to **AWS Glue → ETL → Interactive Sessions → Notebooks**, and create a new job called `etl-project-for-medium-job`. Use the IAM role `IAM-Role-etl-project` and select **Spark** as the kernel. This will be used for transforming the data.

---

## Transform Data
Inside the Glue Notebook, start an interactive session. Load the raw data from Glue Data Catalog, convert it from DynamicFrame to Spark DataFrame, and inspect the schema. Drop unnecessary columns such as `id`, `year_birth`, `education`, `marital_status`, `income`, and `dt_customer`. Check for missing values in each column and fill missing values in the `income` column with the mean value.  

Once cleaned, save the transformed data back into the S3 bucket under the `transformed_data` folder in both CSV and JSON formats. Verify that the output files are present in the bucket.

---

## Create Redshift Cluster
First, create an IAM Role for Redshift. Go to **AWS IAM → Roles → Create Role**, select **Redshift (Customizable)** as the use case, attach the **AdministratorAccess** policy, and name the role `IAM-Role-etl-project-redshift`.  

Next, create a Redshift cluster. Go to **AWS Redshift → Clusters → Create cluster**. Use the identifier `etl-project-cluster`, select node type `dc2.large` (1 node), and enable sample data. Attach the IAM Role `IAM-Role-etl-project-redshift` to the cluster. Once created, open the Query Editor v2 to work with databases (`dev` and `sample_data_dev`).

---

## Load Data into Redshift
First, create a new table in Redshift:

```sql
CREATE TABLE etl_project_transformed_data_table(
  id INTEGER,
  year_birth INTEGER,
  education VARCHAR,
  marital_status VARCHAR,
  income INTEGER,
  dt_customer DATE
) ENCODE AUTO;

```

## Next, load the transformed data from S3 into Redshift using the COPY command:
COPY etl_project_transformed_data_table
FROM 's3://etl-project-for-medium/etl-project-for-medium-database/transformed_data/part-00000-xxxx.csv'
IAM_ROLE 'arn:aws:iam::1234567890:role/IAM-Role-etl-project-redshift'
IGNOREHEADER 1
DELIMITER ',';


Verify that the data is loaded:
```sql
SELECT * FROM etl_project_transformed_data_table;
```
Run an analytics query to test:

```sql
SELECT education, COUNT(id), AVG(income)
FROM etl_project_transformed_data_table
GROUP BY education;
```

---

## Conclusion
We successfully implemented a full ETL workflow:
Extracted raw data into Amazon S3
Transformed it using AWS Glue and Apache Spark
Loaded the final dataset into Amazon Redshift
This completes the ETL project. Thank you for following along!

---
