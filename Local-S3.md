Static Void Games uses an Amazon Web Service called S3 ([Simple Storage Service](https://aws.amazon.com/s3/)) to store every uploaded files such as games and images.

**If you don't want to mess with uploading at all, then you can skip this step.**

But if you do want to mess with uploading, then you're going to need your own S3 account. Go [here](https://aws.amazon.com/s3/) to signup for an account. It's pretty cheap, probably not more than a couple dollars a month.

Once you have an account, you need to copy Static Void Game's S3 content to your own S3 bucket.

Versions of the S3 content can be downloaded from here: http://s3.staticvoidgames.com/local/index.html

**Step 1:** Download the newest S3 zip file (it's at the top). That zip file contains everything uploaded to Static Void Games. It's pretty big, about 5 GB, so it might take a while to download.

**Step 2:** Unzip that to a directory.

**Step 3:** Go to your [S3 Console](https://console.aws.amazon.com/s3/) and upload the unzipped contents in that directory. This'll take a while.

**Step 4:** Edit the local.properties file in your Static Void Games source code so these 4 properties match your S3 account:

    s3.bucket=your.bucket.name
    s3.endpoint=http://your.s3.url
    aws.secretKey=YOUR_SECRET_KEY
    aws.accessKey=YOUR_ACCESS_KEY

**Step 5:** Now you can run uploading code, and anything you upload will go to your S3 account.