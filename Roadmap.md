Critical Capabilities:
1. Permissions
Implementation done:
* API implementation
* Logic to map server permission to app permission (Tested with 60k permissions)
* Implemented logic to get permissions from the server
* Storing permission in the state, and rehydrating.
* Disallow navigation to pages without permission.


Pending:
* Defining rules [We could define 2-3 rules in Job Manager, once API is rolled out to all instances add app specific]
* Disallow user to log in if no permission

Plan: 2 applications (namely Job Manager and Threshold Management) - Done by January end.

2. Timezone

We use the moment js library for handling timezone for date time values. Luxon is the successor to the moment library from its community, and sometimes back we migrated to Luxon. One of the cases for handling UTC date failed and we have reverted the changes. We need to fix that and once done apply it to all.

Planned to be done by January end.

3. Logger

Review pending, there 2 POCs done for the same. Need to review them and check backend compatibility.

By January end, the 2 applications (Import app and Job Manager app) will have in-app logs through the library. 
By February end, all the apps will have in-app logs and 2 applications (the Import app and Job Manager app) will have the feature to send logs to the server. This effort will require API implementation as well.


4. OMS API

By January's end, we plan to apply the Product, User, and Stock modules to all apps.


5. Testing library
To Be planned in January, we will plan initial POCs by February-March

6. Showing app version, build information, and browser compatibility

WIP, done by January end. 


7. Native builds

Plan it for March - April


8. Push Notifications

Backend dependency

9. SSO

Backend dependency


10. Deep linking

No plans and  priorities defined yet