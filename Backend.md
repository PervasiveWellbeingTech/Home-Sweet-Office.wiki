## What happens in the background
* Once extension is installed
* Every time icon is clicked
* Every time browser is opened

## How does HSO log data

### Onboarding data

### Click data

### Scroll data

### Contextual data

### Stress intervention data


## How does the survey button work in the backend
files: background.ls, popup.html, popup.ls

The extension queries the database to see if there’s a survey available for the user once a new browser window is open, once the popup window is opened, and after x hours. See # Call database for survey and # Check for survey every x hours in background.ls and see check_for_survey in popup.ls

If any survey data is received, the data is stored as a json string in localstorage using localStorage.setItem("survey_data", "{}"). 

(Add components of survey data here)




