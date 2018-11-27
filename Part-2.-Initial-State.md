We want to stream the International Space Station's location to a cloud service and have that service turn our data into a nice dashboard that we can access from our laptop or mobile device.

### Step 1: Register for Initial State Account
Go to [https://api.init.st/auth/#/register/](https://api.init.st/auth/#/register/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20ISS%20Tracker%20-%20%5BSU%5D%20-%20sign%20up) and create a new account.

### Step 2: Create a Bucket
The Bucket Shelf is where you can select grouped event data. Each bucket represents an uploaded file, shared bucket, or unique bucket_key. Click on the gray lines in the top left corner of the Initial State home page to open the Bucket Shelf. We are going to create a bucket and test sending data to it.

![newbucket](https://initialstate.uservoice.com/assets/96615096/TriggerSetup1.png)

At the top of your bucket shelf, click the +cloud icon to create a new streaming bucket.

Name the new bucket (e.g. Trigger Test).  You can optionally configure the bucket key and access key used by clicking on the "Configure Endpoint Keys" checkbox.  

![newbucketshelf](https://initialstate.uservoice.com/assets/96401883/Screen%20Shot%202016-02-17%20at%2010.01.09%20AM.png)

Click the "Create" button at the bottom and the new bucket should be listed at the top of your shelf.

### Step 3: Stream to your new Bucket
You can stream to your new bucket using simple URL parameters.

![urlstream](https://initialstate.uservoice.com/assets/96615150/TriggerSetup3.png)

Click on the "settings" link under your new bucket in the bucket shelf.  This will bring up the screen above.  Copy the text in the API Endpoint section and paste it in your favorite text editor.  We will use this to build a URL that we can use to send data into our bucket.

In my example bucket, the text that I copied looks like:
```
https://groker.initialstate.com/api/events?accessKey=YOURACCESSKEY&bucketKey=YOURBUCKETKEY
```

Your URL will have your accessKey and bucketKey. We need to add a stream name and value to the URL parameters to complete the URL. Add "&MyStream=off" to your URL (don't copy mine):
```
https://groker.initialstate.com/api/events?accessKey=YOURACCESSKEY&bucketKey=YOURBUCKETKEY&MyStream=off
```

Paste your complete URL to the address bar of your browser and hit enter to send the event, "off", to the stream, "MyStream", in your new bucket.

### Step 4: Profit

Go back to your Initial State account in your web browser. Click on the bucket you created and then click on the Tiles icon to view the test data in dashboard form.

![dashboard](https://initialstate.uservoice.com/assets/96402621/Screen%20Shot%202016-02-17%20at%2010.06.58%20AM.png)

Now you're ready to start streaming real data!

[<< Part 2: JavaScript and AWS Lambda](Part-2.-JavaScript-and-AWS-Lambda) - [Part 2: Setting up Lambda >>](Part-2.-Setting-up-Lambda)

