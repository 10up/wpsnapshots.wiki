## Setting Up Amazon Web Services for WPSnapshots

WP Snapshots uses AWS to store snapshots and their metadata in the cloud.  You’ll need a [free Amazon Web Services account](https://portal.aws.amazon.com/billing/signup#/start). There are a few validation and security checks during registration, but be patient and complete them all. Once you’ve logged in for the first time, you’ll see a console that looks something like this:

![AWS Console Dashboard](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+9.23.08+PM.png)

The first thing you’ll want to do is set up an Identity Access Management (IAM) user for WP Snapshots.  IAM will allow you to setup advanced permission rules in the future.  For now, type IAM into the AWS services search bar, and head over to the IAM dashboard. We’ll need to create a Group, User and Policy. 

![AWS Console IAM Dashboard](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.30.21+PM.png)
 
## Set Up an IAM Group For WPSnapshots

In the sidebar, click on Groups, then Create New Group.

![AWS Console IAM - Create New Group](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.31.42+PM.png)

Name your group anything you like, then click on Next.

![AWS Console - IAM - Set Group Name](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.32.05+PM.png)

At this step, we need to add security policies to the group.  You can think of security policies as permissions.  A new group starts off with no permissions; let’s add a few user permissions in this group.  In the policy filter, search for “Dynamo”.  Click the checkbox “AmazonDynamoDBFullAccess”. 

![AWS Console - IAM - Attach Policy](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.34.34+PM.png)

Now search for “S3” and click the checkbox next to “AmazonS3FullAccess”. 

![AWS Console - IAM - Attach Policy](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.36.05+PM.png)

This provides full access to both DynamoDB and S3 for this user group. Go ahead and click “Next Step” and then “Create Group”.


***

## Setup an Admin User for WPSnapshots

Next we’ll add a User to the Group we just created.  In the sidebar, click “Users”, and then “Add user”.

![AWS Console - IAM - Add New User](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.39.13+PM.png)

Create a user name for the new user and make sure Access Type is set to “Programmatic access”, as this user shouldn’t be able to sign into the AWS console.  After you’ve done this, go ahead and click “Next: Permissions”.

![AWS Console - IAM - Set User Details](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.39.39+PM.png)

On this next screen, add the user to the group we created earlier, then click “Next: Review”.

![AWS Console - IAM - Set User Group](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.40.55+PM.png)

Finally, review the user’s settings and click “Create User” to confirm. On the next page, note the users’ Access Key ID, and Secret Access Key.  You’ll want to save these to a Password Manager, or somewhere safe where you can retrieve them later.  Think of them as a password, as you’ll need them to authorize with AWS later. Click on “Close.”

![AWS Console - IAM - Confirm New User](https://s3.us-east-2.amazonaws.com/wpsnapshots-10up-docs/github-wiki/Screen+Shot+2018-03-29+at+8.45.37+PM.png)

At this point, you have everything you need to use WPSnapshots with AWS.  Use the AWS keys when using the command, `wpsnapshots configure <repository>`