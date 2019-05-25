The following steps can be followed for slack app setup:

1. Visit https://api.slack.com/apps after signing into slack account in browser.
2. Select "Create New App".

![](https://user-images.githubusercontent.com/8539492/58374583-cbfaed00-7f0e-11e9-9679-944181a268d1.png)

3. Fill in "App Name" and select work-space.

![](https://user-images.githubusercontent.com/8539492/58374584-cbfaed00-7f0e-11e9-932c-3fdcc8560805.png)

4. Grab the Verification Token from the App Credentials Section and input into the appsettings.json for the project.

![](https://user-images.githubusercontent.com/8539492/58374585-cc938380-7f0e-11e9-996d-8c974ddce716.png)

5. Update Display Information to include an icon and short description.

![](https://user-images.githubusercontent.com/8539492/58374586-cc938380-7f0e-11e9-9d2f-344e4cfd11c1.png)

6. Select the "Event Subscriptions" on the left hand side.

![](https://user-images.githubusercontent.com/8539492/58374587-cd2c1a00-7f0e-11e9-9707-286b8f709bb5.png)

7. Enabled the "Enable Events" slider and added the endpoint URL to the Request URL slot. 
8. Under the "Subscribe to Bot Events" heading, add a bot user (add a display name that matches the app name) and subscribe to the "message.im" event.

![](https://user-images.githubusercontent.com/8539492/58374589-cd2c1a00-7f0e-11e9-83b2-6cc01c77facd.png)

9. Select the "Interactive Components" on the left hand side.

![](https://user-images.githubusercontent.com/8539492/58374590-cd2c1a00-7f0e-11e9-8408-a98de81a60c8.png)

10. Enter the action endpoint into the "Request URL" box.
11. Select the "Install App" on the left hand side.

![](https://user-images.githubusercontent.com/8539492/58374591-cdc4b080-7f0e-11e9-9d02-4af5fd10244c.png)

12. Grab the Bot User OAuth token and input into the appsettings.json for the project.

![](https://user-images.githubusercontent.com/8539492/58374592-cdc4b080-7f0e-11e9-8357-395f7d3e2c5d.png)

13. Install the app into the workspace. 

***  You will need to provide the .net core app with the url to an elasticearch instance. URL can be placed in the ElasticsearchEndpoint parameter within the appsettings.json file within the project. ***