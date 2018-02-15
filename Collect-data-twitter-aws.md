## Workflow in AWS

### Deploy the stack
1. Login to the account
2. Navigate to Services -> CloudFormation
3. Choose Browse.. -> Select the stack ("workflow-tw-nofh.template")
4. Next
5. Input a name
6. Select a Keypair. i.e. the one you need to login to the EC2 instance
7. Next
8. Give a CloudFormation Role with Admin permission [check here how to](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-iam-servicerole.html)
9. Complete and Deploy. This should be no error if the Role has enough permissions

## Create a Firehose to store all the raw data
1. Navigate to Services -> Kinesis -> Create delivery stream
2. Give a stream name
3. Select Source* Kinesis Stream
4. Select the "twitter-stream-1" stream
4. Next -> Next
5. Choose Amazon S3 as the Destination
6. Choose "analysis-sentiments" bucket
7. (Option) give a prefix. e.g. data/
8. Next
9. In IAM Role section, choose Create new, or Choose
10. In the new page, click Allow
11. Next -> Create delivery stream
10
5