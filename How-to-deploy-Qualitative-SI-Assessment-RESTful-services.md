## How to deploy

Prerequisites: 
* A web server, e.g. Tomcat
* Oracle Java JRE
* A SI Assessment Model (BN) in .dne format, with its factors' and SI's IDs and categories equal as the ones configured in the running Q-Rapids environment

Deployment steps:
1. Deploy qrapids-si_assessment-rest-X.Y.X.war in your Web Server (https://github.com/q-rapids/qrapids-si_assessment-rest)
2. Create the SI through the dashboard, following these [instructions](https://github.com/q-rapids/qrapids-dashboard/wiki/How-to-manage-Strategic-Indicators), and uploading the BN in the "Assessment Model" field.