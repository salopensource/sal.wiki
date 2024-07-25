In order to migrate an existing Sal deployment's AWS RDS (Postgres) authentication method from password-based to IAM-based, the following conditions will need to be met within your deployment environment:
1. You must be deploying Sal as a container
2. You must be running a Sal release >= 4.3.0
3. You _should_ be running Postgres Engine version >= 15.5<sup>[1]</sup>
4. You have read and understood -- and your environment will not be affected by -- the [Limitations for IAM database authentication] https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html#UsingWithRDS.IAMDBAuth.Limitations)
5. Your environment must allow for the Sal container(s) to assume an IAM Role 

[1] While AWS supports IAM Auth as far back [as RDS for Postgres 10](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RDS_Fea_Regions_DB-eng.Feature.IamDatabaseAuthentication.html#Concepts.RDS_Fea_Regions_DB-eng.Feature.IamDatabaseAuthentication.pg), this feature was only tested as far back as Engine version 15.5

"IAM DB authentication" will need to be enabled on the RDS database
rds_iam role will need to be granted to the authenticating Postgres user
n.b. it is advisable to make a net-new, non-"Master username" user which will solely be used for IAM authentication; this user will need the same exact database roles/permissions as the original database user
Example: CREATE USER mycoolsaliamuser WITH LOGIN; GRANT rds_iam to mycoolsaliamuser; GRANT rds_superuser to mycoolsaliamuser; GRANT ALL PRIVILEGES ON DATABASE $DB_NAME TO mycoolsaliamuser;
AWS_IAM must be set to "true" within the container environment
AWS_RDS_REGION must be set (to the region string where your database lives; i.e. "us-west-2") within the container environment
Sal container must be able to perform AssumeRole against an IAM Role that has an attached policy permitting the rds-db:connect action for your target database (as the container must have a valid STS session token in order for the django-iam-dbauth custom database wrapper to generate an RDS authentication token).

**Example AWS IAM Policy:**
```json
{
    "Statement": [
        {
            "Action": [
                "rds-db:connect"
            ],
            "Effect": "Allow",
            "Resource": [
                "arn:aws:rds-db:<YourRDSRegion>:<YourAWSAccountID>:dbuser:<YourRDSDatabaseResourceID>/<YourPostgresUserForIAMAuth>"
            ]
        },
        {
            "Action": [
                "rds:DescribeDBInstances",
                "rds:DescribeDBClusters",
                "rds:DescribeDBEngineVersions"
            ],
            "Effect": "Allow",
            "Resource": "*"
        }
    ],
    "Version": "2012-10-17"
}
```