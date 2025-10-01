# S3-to-Snowflake-Data-Load-Guide
This guide provides complete step-by-step instructions for loading data from Amazon S3 into Snowflake.

## Prerequisites
- AWS Account with S3 access
- Snowflake Account with `ACCOUNTADMIN` privileges
- S3 bucket with data files

## Step 1: AWS IAM Setup
## 1.1 Create IAM Policy for S3 Access

In AWS IAM Console:

- Go to IAM → Policies → Create policy
- Select JSON tab and paste:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": "arn:aws:s3:::your-bucket-name/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": "arn:aws:s3:::your-bucket-name"
        }
    ]
}
```

- Replace `your-bucket-name` with your actual bucket name

- Click Next
- Policy name: `SnowflakeS3ReadAccess`
- Description: Read-only access for Snowflake to S3 bucket
- Click Create policy

  ## 1.2 Create IAM Role
  Go to IAM → Roles → Create role

- Trusted entity type: Select AWS account
- An AWS account: Select Another AWS account
- Click Next
- Search and select the policy 'SnowflakeS3ReadAccess'
- Click Next
- Role name: `SnowflakeS3AccessRole'
- Description: `Role for Snowflake to read from S3'
- Click Create role

# Step 2: Snowflake Setup

## 2.1 Create Warehouse

```sql
USE ROLE ACCOUNTADMIN;

CREATE WAREHOUSE my_etl_warehouse
  WITH WAREHOUSE_SIZE = 'X-SMALL'
  AUTO_SUSPEND = 300
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;
```
## 2.2 Create Database and Schema

```sql
CREATE DATABASE my_data_db;
USE DATABASE my_data_db;

CREATE SCHEMA raw_data;
USE SCHEMA raw_data;
```

## 2.3 Create Storage Integration

```sql
CREATE STORAGE INTEGRATION s3_integration
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::123456789012:role/SnowflakeS3AccessRole'
  STORAGE_ALLOWED_LOCATIONS = ('s3://your-bucket-name/');
```
Note: Replace `123456789012` with your AWS account ID and `your-bucket-name` with your actual bucket name.

## 2.4 Get Snowflake Integration Details
```sql
DESC INTEGRATION s3_integration;
```
Save these values:

- `STORAGE_AWS_IAM_USER_ARN`
- `STORAGE_AWS_EXTERNAL_ID`

# Step 3: Update AWS IAM Role Trust Policy
## 3.1 Update Trust Relationship
In AWS IAM Console:
- Go to IAM → Roles → `SnowflakeS3AccessRole`
- Click Trust relationships tab
- Click Edit trust policy
- Replace entire policy with:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "PASTE_STORAGE_AWS_IAM_USER_ARN_HERE"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "PASTE_STORAGE_AWS_EXTERNAL_ID_HERE"
        }
      }
    }
  ]
}
```
- Replace placeholders with exact values from Step 2.4
- Click Update policy

## 3.2 Update IAM Policy with Actual Bucket Name
- Go to IAM → Policies
- Find `SnowflakeS3ReadAccess` policy
- Click Edit → Edit policy
- Update the JSON with your actual bucket name
- Save changes

# Step 4: Create Target Table
```sql
USE DATABASE my_data_db;
USE SCHEMA raw_data;

-- Example table structure - modify according to your data
CREATE TABLE customer_data (
    customer_id INTEGER,
    customer_name STRING,
    email STRING,
    signup_date DATE,
    lifetime_value FLOAT,
    load_timestamp TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```
# Step 5: Create External Stage

``` sql
CREATE STAGE my_s3_stage
  STORAGE_INTEGRATION = s3_integration
  URL = 's3://your-bucket-name/'
  FILE_FORMAT = (TYPE = 'CSV' FIELD_DELIMITER = ',' SKIP_HEADER = 1);
```
# Step 6: Load Data from S3

## 6.1 Test Stage Access
```sql
-- List files in stage
LIST @my_s3_stage;

-- Preview data
SELECT $1, $2, $3, $4, $5
FROM @my_s3_stage/your-file.csv
LIMIT 10;
```
## 6.2 Load Data into Table
```sql
-- Load all files from stage
COPY INTO customer_data
FROM @my_s3_stage
FILE_FORMAT = (TYPE = 'CSV' FIELD_DELIMITER = ',' SKIP_HEADER = 1)
ON_ERROR = 'CONTINUE';

-- Load specific file
COPY INTO customer_data
FROM @my_s3_stage/your-specific-file.csv
FILE_FORMAT = (TYPE = 'CSV' FIELD_DELIMITER = ',' SKIP_HEADER = 1);
```
## 6.3 Verify Data Load
```sql
-- Check record count
SELECT COUNT(*) FROM customer_data;

-- Preview loaded data
SELECT * FROM customer_data LIMIT 10;

-- Check for errors in load
SELECT * FROM TABLE(INFORMATION_SCHEMA.COPY_HISTORY(
  TABLE_NAME => 'CUSTOMER_DATA',
  START_TIME => DATEADD(HOURS, -1, CURRENT_TIMESTAMP())
));
```

