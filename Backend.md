## What happens in the background

### Once extension is installed
* background.ls executes
* localstorage variables set to defaults
* Onboarding opens in new tab
* Once user answers onboarding questions, localstorage variables updated and user profile is created in backend

### When icon is clicked
* Popup window opens
* If no previous intervention started, popup window is home panel
* If user was in the middle of intervention and threshold timer hasn't expired, popup window will show that panel
* If user

### Every time browser is opened
* background.ls executes
* localstorage variables are first set to defaults and afterwards updated with profile data in database

## How does HSO log data

### Onboarding data
File: onboarding-view.ls

Data that is collected from onboarding.

Once user completes onboarding, data is sent as post request to database. See `send_profile_info` for more details.

### Click data

How long between click down and release for each click. 

(Description in backend)

### Scroll data

How fast a scroll up or down.

(Description in backend)

### Stress intervention data / Contextual data

Both are collected during a stress intervention process. Stress intervention data refers to data from the user's intervention experience (e.g. stress level). Contextual data is all other data (e.g. time of day, num tabs open, curr url, etc.)

## How does the survey button work in the backend
files: background.ls, popup.html, popup.ls

The extension queries the database to see if there’s a survey available for the user once a new browser window is open, once the popup window is opened, and after x hours. See # Call database for survey and # Check for survey every x hours in background.ls and see check_for_survey in popup.ls

If any survey data is received, the data is stored as a json string in localstorage using localStorage.setItem("survey_data", "{}"). 

(Add components of survey data here)




