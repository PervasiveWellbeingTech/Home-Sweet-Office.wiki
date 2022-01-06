## How does the onboarding process work
Files: onboarding-view.html, onboarding-view.ls, background.ls

When HSO is installed, the code under `## Open the options page on first run` in background.ls executes and a new tab is opened on the onboarding process: `chrome.tabs.create {url: 'options.html#onboarding'}`

Once the user completes the questions, which are being stored and updated in localstorage, the information is sent to the HSO server in MongoDB to be stored as a user profile. See `onboarding-view.ls` for more details.


## How to add more onboarding screens
Files: onboarding-view.html, onboarding-view.ls

To add an onboarding screen, first create a new `<div>` object in onboarding-view.html and name it. Inside this div you can customize your new page or import an object from another file. 

Then, in the properties section of onboarding-view.ls,  update the `output` variable of `slide_idx` to match the total number of slides. Next, also update the `output` variable under `last_slide_idx`. This will allow the screen buttons to work for the correct number of skips.

Here is an example of an onboarding screen. `<onboarding-bandit-hso>` was created and imported as another file.
``` 
    <div id="screen6" slide-name="bandit_slide" class="slide" style="width: 100vw; height: 100vh; overflow: auto; background-color:rgb(81, 167,249)">
        <div style="margin-bottom: 200px">
            <div class="slide_num"> 4/14 </div>
            <onboarding-bandit-hso is_onboarding="true" id="onboarding-bandit" />
        </div>
    </div>
```

## How does the popup window work
Files: popup.html, popup.ls

The popup window opens and the code in popup.ls runs whenever the user clicks on the extension icon.

Popup.ls checks the localstorage browser variables to see which panel to display. Localstorage is also used to store other data regarding the popup window (e.g. current panel), any server calls results (e.g. a stress intervention), general browser data (e.g. click and scroll data). The localstorage browser variables are reset every time a browser (not just a tab) is opened. If you want to have some variables created once a new browser session is open, set them in background.ls.

The popup window opens on the "home" panel. This includes the Stress Management, Productivity, and Most visited sites cards. 

## How does a stress intervention work
Files: popup.html, popup.ls, background.ls

The stress intervention process starts when the user clicks the "begin" button under the Stress Management section in the home panel.

Here are all the panels the user goes through when completing the stress intervention process. The user can exit at any stage of the process. If the user exits the popup window, their stage and process data will be saved until an internal timer reaches a threshold. See `# Reset stress intervention if timer reaches threshold` in background.ls:

```home -> stress_before -> intervention_loading -> intervention_display -> ask_intervention_done (or intervention_end if skipped) -> stress_after -> intervention_end```

- home: Initial panel that shows once icon is clicked. Includes the Stress Management, Productivity, and Most visited sites cards. 
- stress_before: 10-point scale that asks user "How stressed are you feeling right now?"
- intervention_loading: Loading screen that appears while extension requests intervention and is waiting for server to respond
- intervention_display: Details of stress intervention. Includes name, type, icon and two buttons to either Do or Skip intervention. 
- ask_intervention_done: Panel with 2 buttons to log whether intervention was completed or not.
- stress_after: 5-point scale that asks user "How did you feel after completing intervention?" from Much Better to Much Worse
- intervention_end: Last panel with optional input window for feedback. Process is not done until user clicks Done button.

Each stage loads and stores some data from the user and the intervention. For more information on what happens in the background, go to [How does a stress intervention get logged](https://github.com/PervasiveWellbeingTech/Home-Sweet-Office/wiki/Backend#how-does-a-stress-intervention-get-logged) in the Backend section of the Wiki


## How to add more panels to the popup window
Files: popup.html, popup.ls

Each page of the popup window is called a panel in popup.ls

To add another panel object: In popup.html, add a `<template>` with a variable that is true whenever the panel should show. Inside the `<template>` add a `<paper-card>` object and customize.

Here is an example of a panel in popup.html

```
        <template is="dom-if" if="{{stress_intervention_loading}}">
          <paper-card class="intervention_panel">
            <div style="margin-top: 20%">

              <div style="font-size: 20px; text-align: center">Please wait while we select a sweet moment for you.<br><br></div>
              <img src="../icons/loading.gif" style="display: block; padding: 20px; width: 20%; height: 20%; margin-left: auto; margin-right: auto" alt="Loading..."/>
            </div>
          </paper-card>
        </template>
```

To make panel show up:
1.  Under `ready: ->>` and `# show appropriate panel`, add another condition for your panel
2. In popup.ls, make sure this.name_of_panel is set to true and all other names are set to false whenever panel should appear (e.g. `this.stress_intervention_loading = true`)
2. Make sure that the "current_panel" variable in localstorage is the name of the panel (e.g. "stress_intervention_loading") for data recording purposes.
3. Reset panel timer for data recording purposes by resetting the localstorage variable: 

`localstorage_setstring("panel_timer", (new Date()).getTime())`

## How does the nudge icon work
Files: background.ls

The icon has three stages: normal, nudge, and notif

### Nudge

Localstorage has a set of timers and variables that control the icon. These are set in background.ls every time a new browser is opened. The nudge time represents minutes

```
localStorage.setItem('icon_nudge_active', false)
localStorage.setItem('icon_notif_active', false)
default_nudge_time = '120'
localStorage.setItem("nudge_time", default_nudge_time)
disable_icon_changes = true # Remove habitlab icon changes
disable_icon_timer = true # Remove habitlab icon timer
# Active nudge can be of up to 3 levels
localStorage.setItem("nudge_level", "0")
# Timestamp set to when nudge was last activated
localStorage.setItem("nudge_set_time", '0')
# Diff between curr time and nudge_set_time
localStorage.setItem("nudge_time_since", '0')
```

Right afterwards, the database is queried to fill in the specific nudge time set by the user during their onboarding and stored in their user profile in MongoDB. See `# Call database for profile information`.

`localStorage.setItem("nudge_time", profile_info.nudge_time)`

The nudge is activated in three stages. See: `# Activating nudge after interval`:
>     If timer above nudge_time threshold activate nudge and change to stage 1 for 15 mins
>     After 15 mins, turn off and wait nudge_time / 2
>     After nudge_time / 2, change to stage 2 and wait for 15 mins
>     After 15 mins, turn off and wait nudge time / 4
>     After nudge_time / 4, change to stage 3 and leave until user takes intervention

Once activated, `icon_nudge_active` will be set to true and the nudge will change colors. See `### HSO nudge animation` for more details.

The nudge stays on and `icon_nudge_active` remains true until user completes an intervention. See `end_stress_intervention` in `popup.ls`

### Notif

The extension queries the database to see if there's a survey available for the user once a new browser window is open and after x hours. See `# Call database for survey` and `### Check for survey every x hours`

If, after querying the database, a survey is available for the user AND the nudge is not active, `icon_notif_active` will be set to true and the icon will display a small red dot to notify the user. The icon will return to normal when surveys are completed and no other are available. 

## How does the survey button work
files: background.ls, popup.html, popup.ls

The extension queries the database to see if there's a survey available for the user once a new browser window is open, once the popup window is opened, and after x hours. See `# Call database for survey` and `### Check for survey every x hours` in background.ls and see `check_for_survey` in popup.ls

If any survey data is received, the data is stored as a json strin in localstorage using `localStorage.setItem("survey_data", "{}")`. The icon changes to show the notification and the survey button in popup.html is enabled. See `enable_survey_button` in popup.ls.

If the survey has been completed, next time the extension checks for a survey it won't find any. The notif icon will turn off and the survey button will disappear. The notif icon and survey button might appear even after completing a survey since there might be some time between completion and the extension checking for a survey.