## Typescript, Livescript, the Popup.html window, the onboarding window

## How to add more onboarding screens

## How to add more panels to the popup window
Files: popup.html, popup.ls

The popup window opens when the user clicks on the extension icon. Each page of the popup window is called a panel in popup.ls

To add another panel: In popup.html, add a <template> with a variable that is true whenever the panel should show. Inside the <template> add a <paper-card> object and customize.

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
1. In popup.ls, make sure this.name_of_panel is set to true and all other names are set to false whenever panel should appear (e.g. this.stress_intervention_loading = true)
2. Make sure that the "current_panel" variable in localstorage is the name of the panel (e.g. "stress_intervention_loading") for data recording purposes.
3. Reset panel timer for data recording purposes (e.g.: localstorage_setstring("panel_timer", (new Date()).getTime()) )


## How does the nudge icon work

## How does the survey button work
