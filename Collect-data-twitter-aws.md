# Workflow in AWS

## Deploy the stack
1. Login to the account
2. Navigate to Services -> CloudFormation
3. Choose Browse.. -> Select the stack ("workflow-tw-nofh.template")
4. Next
5. Input a name
6. Select a Keypair. i.e. the one you need to login to the EC2 instance
7. Next
8. Give a CloudFormation Role with Admin permission [check here how to](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-iam-servicerole.html)
9. Complete and Deploy. This should be no error if the Role has enough permissions

## The endpoint where can be used in the frontend
1. Navigate to Services -> API Gateway
2. Select get7days
3. Select Stages in the left panel
4. Select prod 
5. Copy the Invoke URL: https://xyz.com/prod
6. Try run `curl https://xyz.com/prod/7days`
7. It should work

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


## Enable stream in the Lambda
1. Navigate to Services -> Lambda
2. Find the Lambda with the name similar to "<something>-processingLambda-<1NVKBVAN21ZMY>", click on it
3. In the Add triggers panel, choose Kinesis
4. Select "twitter-stream-1"
5. Change Starting position to "Trim horizon"


## Run the twitter collector script
1. Login to the instance got created. e.g. ssh -i <key.pem> ec2-user@<hostname.com>. Make sure the Security Group is opening port 22 to you

2. Once in the instance: run `vim pull.py' or other editors, e.g. nano
3. In the script, change and fill in:
```
access_token = ""
access_token_secret = ""
consumer_key = ""
consumer_secret = ""

streamname = 'twitter-stream-1'
```

4. Save the file
5. run `python pull.py &`

## At the end

Wait for a few seconds, look into the DynamoDB table "twitter-sentiments", there should be data coming in.