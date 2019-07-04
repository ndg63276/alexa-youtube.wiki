This page was created using the guide [@tal9000v2](https://github.com/tal9000v2) put together, big thanks to him.

First, get your Google API key, following instructions [here](https://www.slickremix.com/docs/get-api-key-for-youtube/).

Then, log into the AWS Console and go into Lambda. Choose your region as one of:
- [US East (N. Virginia)](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions)
- [EU (Ireland)](https://eu-west-1.console.aws.amazon.com/lambda/home?region=eu-west-1#/functions)
- [US West (Oregon)](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions)
- [Asia Pacific (Tokyo)](https://ap-northeast-1.console.aws.amazon.com/lambda/home?region=ap-northeast-1#/functions)

Then click Create Function. Select "Author From Scratch". Give your function a name. Probably something like "YouTube". Under Runtime, choose Python 2.7.

Under Permissions, click "Choose or Create an Execution Role", then "Create a new role with basic lambda permissions".

When it has done the creation, on the new screen, under "Add Triggers", click "Alexa Skills Kit".
Down below select "Disable" on the Skill ID Verification.
![](https://user-images.githubusercontent.com/7674619/50059859-2ebab200-0141-11e9-9ecb-52524a367365.png)

Now you've got your basic Lambda Function setup. Will look like this.
![](https://user-images.githubusercontent.com/7674619/50059877-6aee1280-0141-11e9-915a-5f49c97f38d8.png)

Now lets get the Function updated with @ndg63276 goods. Go and upload the lambda_function.zip which you can download from the repo [here](https://github.com/ndg63276/alexa-youtube/blob/master/lambda_function.zip).
![](https://user-images.githubusercontent.com/7674619/50059899-b0124480-0141-11e9-9bcc-53060f92da90.png)

Download that zipfile locally. After you have it, let's upload that into your Lambda Function.
![](https://user-images.githubusercontent.com/7674619/50059890-8ce79500-0141-11e9-8f1c-f0ef8a1f9120.png)

You need to add 1 environment variable. It should be called "DEVELOPER_KEY" and value should be your Google YouTube API Key.
![](https://user-images.githubusercontent.com/7674619/50059925-14cd9f00-0142-11e9-87a9-d905fdf83f75.png)

Also, make sure you update your Memory utilization to 512MB with a timeout of 10 seconds.
![](https://user-images.githubusercontent.com/7674619/50104081-003ee480-01de-11e9-94a8-efaf86debc88.png)

Hit SAVE to update your Function.

Now up at the Top of the screen you will notice your ARN #. Copy that.
![](https://user-images.githubusercontent.com/7674619/50059945-66762980-0142-11e9-8903-01438d0c745a.png)

Log into your Developer Console and go into your Alexa Skill and update the Endpoint using YOUR arn #.
![](https://user-images.githubusercontent.com/7674619/50059974-9e7d6c80-0142-11e9-9a9f-415dd1ac07a2.png)

That should do it.

Now just give a quick test. In the Developer console, navigate to "Test" and try it out. Make sure you have the "Developer" mode enable. And test it out.
![](https://user-images.githubusercontent.com/7674619/50062157-67b35080-015a-11e9-952c-7335f626a59d.png)

NOTE: The Emulator will NOT be able to actually play the audio in your browser. That is expected. But if you get a response back from your test, then it will be good on your Alexa enabled device.

