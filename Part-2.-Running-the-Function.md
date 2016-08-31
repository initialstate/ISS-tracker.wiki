If you just logged in with your new Lambda user (and if you didn't go [here](https://us-west-2.console.aws.amazon.com/console/home?region=us-west-2#), click the orange cube in the top left corner to be taken to the AWS Management Console home. Select "Lambda" from the "Services" dropdown in the top menu.

If you've never created a Lambda function before, you'll see a popup with a "Get Started Now" button. Press the button. If you've done this before, just click "Create a Lambda function".

You'll be prompted to select a blueprint - skip this step. Proceed through the next step _without_ selecting a trigger. Now you get to configure your function.

<img src="https://cloud.githubusercontent.com/assets/10930201/18143272/fac349ec-6f86-11e6-9d32-3df9077a2b7e.png">

I named mine "ISS-Location". Select Node.js 4.3 as your runtime. If you scroll down, you'll see an area where you can enter text. This is where we'll put the code from [ISS.js](https://github.com/initialstate/ISS-tracker/blob/master/ISS.js):

```javascript
'use strict';
let https = require('https'),
  http = require('http');

// Your bucket key
const ISBucketKey = 'isslambda', 
    issFeed = 'iss-now',
    issCrew = 'astros';

// Your access key
const ISAccessKey = 'Your_Access_Key';

// Lambda function initialization
exports.handler = (event, context, callback) => {
  // Fetch and stream the ISS position data
  getLocationData(issFeed, (error, data) =>
  {
    if (error) {
      context.fail();
    } else {
      let isRequestBody = [
        {
          "key": ":globe_with_meridians:Current Location",
          "value": combineCoord(data.iss_position.latitude,data.iss_position.longitude)
        }
      ];  
      sendToInitialState(ISAccessKey, isRequestBody, callback);
    }
  });
  // Fetch and stream the current number of people on the ISS
  getAstronautData(issCrew, (error, data) =>
  {
    if (error) {
      context.fail();
    } else {
      let isRequestBody = [
        {
          "key": ":alien:How many people are in space?",
          "value": data.number
        }
      ];
      
      sendToInitialState(ISAccessKey, isRequestBody, callback);
    }
  });
};

// Combine the latitude and longitude into coordinates
// Initial State can read
function combineCoord(lat,lon) {
  var combined = String(lat) + "," + String(lon);

  return combined;
}

// Fetch JSON data from the ISS location URL
function getLocationData(feed, callback) {
  const req = http.request({
    hostname: 'api.open-notify.org',
    port: '80',
    path: '/'+feed+'.json',
    method: 'GET'
  }, (res) => {
    let body = '';
    console.log('Status:', res.statusCode);
    console.log('Headers:', JSON.stringify(res.headers));
    res.setEncoding('utf8');
    res.on('data', (chunk) => body += chunk);
    res.on('end', () => {
      console.log('Successfully finished processing HTTP response');
      body = JSON.parse(body);
      callback(null, body);
    });
  });
  req.on('error', callback);
  req.end();
}

// Fetch JSON data from the ISS people URL
function getAstronautData(feed, callback) {
  const req = http.request({
    hostname: 'api.open-notify.org',
    port: '80',
    path: '/'+feed+'.json',
    method: 'GET'
  }, (res) => {
    let body = '';
    console.log('Status:', res.statusCode);
    console.log('Headers:', JSON.stringify(res.headers));
    res.setEncoding('utf8');
    res.on('data', (chunk) => body += chunk);
    res.on('end', () => {
      console.log('Successfully finished processing HTTP response');
      body = JSON.parse(body);
      callback(null, body);
    });
  });
  req.on('error', callback);
  req.end();
}

// Send data to Initial State
function sendToInitialState(accessKey, data, callback) {
  const req = https.request({
    hostname: 'groker.initialstate.com',
    port: '443',
    path: '/api/events',
    method: 'POST',
    headers: {
      'X-IS-AccessKey': accessKey,
      'X-IS-BucketKey': ISBucketKey,
      'Content-Type': 'application/json',
      'Accept-Version': '~0'
    }
  }, (res) => {
    let body = '';
    console.log('Status:', res.statusCode);
    console.log('Headers:', JSON.stringify(res.headers));
    res.setEncoding('utf8');
    res.on('data', (chunk) => body += chunk);
    res.on('end', () => {
      console.log('Successfully processed HTTPS response');
      // If we know it's JSON, parse it
      if (res.headers['content-type'] === 'application/json') {
        body = JSON.parse(body);
      }
      callback(null, body);
    });
  });
  req.on('error', callback);
  req.end(JSON.stringify(data));
}
```

The only thing you need to edit is the ISAccessKey - your Initial State Access Key is a long series of letters and numbers unique to your account. If you go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find that access key at the bottom of the page under “Streaming Access Keys”. This access key was also a part of the URL you used to stream to Initial State earlier.

Once you've pasted and edited the code, scroll down to choose a "Role" (don't mess with the Handler). Pick "Create new role from template(s)" - this will allow us to skip picking a role since we don't need special permissions to run our function. _You do have to enter a Role name, however._

Skip over everything else and press the "Next" button. You will be taken to a review page. Click "Create function".

You will be taken to the console view of your function. In order to test our new function, we press the "Test" button at the top of the console. You will be prompted for "events" to test your function with. Our function doesn't do anything with these events, so they don't matter, but for simplicity's sake you can select the "Hello-World" example events.

Once the "Test" button has returned to it's blue color, you'll know that the function has finished running. Scroll down to below the code preview (in the Code tab) and you should see something like this:

<img src="https://cloud.githubusercontent.com/assets/10930201/18143828/6364615a-6f89-11e6-8f32-c16ceab1c243.png">

That means our test worked! Now we just have to check Initial State. Head over to the Initial State app and [create a bucket](http://support.initialstate.com/knowledgebase/articles/842136-creating-a-data-bucket) like you did earlier - only this time **_change your bucket key to match the one in our script by checking the "Configure Endpoint Keys" box_**. If you didn't change the script, it should be "isslambda". I also named my bucket "🛰ISS Lambda" because the satellite emoji is cool.

After a few seconds you should see two tiles pop up in your new bucket - ":globe_with_meridians:Current Location" and ":alien:How many people are in space?".

So that's great, but we really want this to run regularly so that we can track the ISS and it orbits the earth. In order to do that, head back on over to your Lambda function and click on the "Triggers" tab. Select "Add trigger" and then click on the box. Select "CloudWatch Events - Schedule". Give your "Rule" a name (doesn't matter what) and change the "Schedule expression" to "rate(5 minutes)" (or however often you want to run the function). Make sure the "Enable trigger" box is checked and click Submit.

Congrats! Your function should now run every 5 minutes. Which means that all we have left to go over is our cool data!

[<< Part 2: Setting up Lambda](Part-2.-Setting-up-Lambda) - [Part 3: Customize your Dashboard >>](Part-3.-Customize-your-Dashboard)