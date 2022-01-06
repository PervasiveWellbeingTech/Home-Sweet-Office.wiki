This is the main page of the wiki for the Home Sweet Office project. This wiki was written to help researchers understand HSO.

In this page, you will find links to the information on most aspects of HSO. 

# Project Details
HSO is a project from the Stanford University Pervasive Wellbeing Technology Lab. 
The extension lets users 1) track and increase their productivity online, and 2) request stress interventions.

HSO was further developed from Habitlab. You can find the [code for Habitlab here](https://github.com/habitlab/habitlab).

# Developer Information
Below is the most relevant information for how to make changes to HSO.

## [Frontend](https://github.com/PervasiveWellbeingTech/Home-Sweet-Office/wiki/Frontend)
* How to add more onboarding screens
* How does the popup window work
* How does a stress intervention work
* How to add more panels to the popup window
* How does the nudge icon work
* Nudge
* Notif
* How does the survey button work

## [Backend](https://github.com/PervasiveWellbeingTech/Home-Sweet-Office/wiki/Backend)
* Popup backend, onboarding backend, background file
* What happens in the background
* How does HSO log data
* How does getting a stress intervention work
* How does a stress intervention get logged
* How does the survey button work in the backend

## [Data](https://github.com/PervasiveWellbeingTech/Home-Sweet-Office/wiki/Data)
* What data gets logged
* How is the data in MongoDB organized
* When is the data logged
## [Testing](https://github.com/PervasiveWellbeingTech/Home-Sweet-Office/wiki/Testing)
* How to test extension in browser before deploying
## [Publishing](https://github.com/PervasiveWellbeingTech/Home-Sweet-Office/wiki/Publishing)
* How to publish extension in Google Chrome Store

## [External](https://github.com/PervasiveWellbeingTech/Home-Sweet-Office/wiki/External)
### ML
A multiarmed bandit ML server is deployed and managed in Google Cloud. See someone from lab for access.

### Google Cloud
The backend of HSO is managed in Google Cloud. The saved [code for the servers is here](https://github.com/PervasiveWellbeingTech/HSO-Server). The repository is not linked to the actual deployed server code. See someone from lab for access.

### MongoDB
HSO data (not habitlab) is logged into a MongoDB database. See someone from lab for access.

### Qualtrics Surveys
The surveys sent to users are managed through the MongoDB database. The actual lab surveys are made in Qualtrics. See someone from lab for access.

