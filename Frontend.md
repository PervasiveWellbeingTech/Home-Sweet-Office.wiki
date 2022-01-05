## Typescript, Livescript, the Popup.html window, the onboarding window

## How to add more onboarding screens


## How does the popup window work

The popup window opens and the code in popup.ls runs whenever the user clicks on the extension icon.

Popup.ls checks the localstorage browser variables to see which panel to display. Localstorage is also used to store other data regarding the popup window (e.g. current panel), any server calls results (e.g. a stress intervention), general browser data (e.g. click and scroll data). The localstorage browser variables are reset every time a browser (not just a tab) is opened. If you want to have some variables created once a new browser session is open, set them in background.ls.

The popup window opens on the "home" panel. This includes the Stress Management, Productivity, and Most visited sites cards. 

## How does a stress intervention work

home -> stress_before -> intervention_loading -> intervention_display -> ask_intervention_done -> intervention_end or stress_after -> intervention_end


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
3. Reset panel timer for data recording purposes by resetting the localstorage variable (just add this line): 

`localstorage_setstring("panel_timer", (new Date()).getTime())`

## How does the nudge icon work
The icon has three stages: normal, nudge, and notif
Localstorage has a set of timers and variables that control the icon. These are set in background.ls every time a new browser is opened.
```
localStorage.setItem('icon_nudge_active', false)
localStorage.setItem('icon_notif_active', false)
default_nudge_time = '120'
disable_icon_changes = true # Remove habitlab icon changes
disable_icon_timer = true # Remove habitlab icon timer

```

## How does the survey button work
