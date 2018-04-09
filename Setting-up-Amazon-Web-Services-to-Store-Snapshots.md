WP Snapshots uses AWS to store snapshots and their metadata in the cloud.  You’ll need a [free Amazon Web Services account](https://portal.aws.amazon.com/billing/signup#/start). There are a few validation and security checks during registration, but be patient and complete them all. Once you’ve logged in for the first time, you’ll see a console that looks something like this:

![AWS Console Dashboard](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+9.23.08+PM.png)

The first thing you’ll want to do is set up an Identity Access Management (IAM) user for WP Snapshots.  IAM will allow you to setup advanced permission rules in the future.  For now, type IAM into the AWS services search bar, and head over to the IAM dashboard.

![AWS Console IAM Dashboard](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.30.21+PM.png)

Now, we’ll need to create a Group, User and Policy. In the sidebar, click on Groups, then Create New Group.

![AWS Console IAM - Create New Group](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.31.42+PM.png)

Name your group anything you like, then click on Next.

![AWS Console - IAM - Set Group Name](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.32.05+PM.png)

At this step, we need to add security policies to the group.  You can think of security policies as permissions.  A new group starts off with no permissions; let’s add a few user permissions in this group.  In the policy filter, search for “Dynamo”.  Click the checkbox “AmazonDynamoDBFullAccess”. 

![AWS Console - IAM - Attach Policy](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.34.34+PM.png)

Now search for “S3” and click the checkbox next to “AmazonS3FullAccess”. 

![AWS Console - IAM - Attach Policy](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.36.05+PM.png)
