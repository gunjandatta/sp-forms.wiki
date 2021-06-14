### [[Previous Step|Step 6]]

## Display Form

The display form will display the selected session information.

### Form Design

* [Jumbotron](https://getbootstrap.com/docs/4.3/components/jumbotron/) - Displays information about the form
* [Form](https://getbootstrap.com/docs/4.3/components/forms/) - Displays the session information
* [Button Group](https://getbootstrap.com/docs/4.3/components/button-group/) - Save and Cancel buttons

### Code Overview

* Hide the default list form
* Display the built-in SharePoint Modal Dialog library to display a loading dialog
* Load the session information
* Render the form and close the dialog, after loading the session information

### [displayForm.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/forms/displayForm.ts)

```ts
import { Components, Helper } from "gd-sprest-bs";
import * as DataSource from "./ds"

/**
 * Display Form
 */
export class DisplayForm {
    // Constructor
    constructor(el: HTMLElement) {
        // Hide the default form
        DataSource.hideDefaultForm();

        // Display a loading message
        Helper.SP.ModalDialog.showWaitScreenWithNoClose("Loading the Registration").then(dlg => {
            // Get the session information
            DataSource.getSession(DataSource.getItemID()).then(session => {
                // Render the form
                this.render(el, session);

                // Close the dialog
                dlg.close();
            });
        });
    }

    // Renders the form
    private render(el: HTMLElement, item) {
        // Render a jumbotron
        Components.Jumbotron({
            el,
            title: "Session Information"
        });

        // Set the session information
        let sessionInfo = item["SessionsLU"] || {};

        // Render the form
        Components.Form({
            el,
            rows: [
                {
                    columns: [
                        {
                            control: {
                                label: "Registered Session:",
                                type: Components.FormControlTypes.TextField,
                                isReadonly: true,
                                value: sessionInfo["Title"]
                            }
                        },
                        {
                            control: {
                                label: "Session Information:",
                                type: Components.FormControlTypes.TextField,
                                isReadonly: true,
                                value: sessionInfo["SessionInfo"]
                            }
                        }
                    ]
                }
            ]
        });

        // Render the form buttons
        Components.ButtonGroup({
            el,
            buttons: [
                {
                    className: "mr-2",
                    text: "View Registrations",
                    type: Components.ButtonTypes.Secondary,
                    onClick: () => {
                        // Redirect to the display form
                        document.location.href = document.location.origin + document.location.pathname.replace("/DispForm.aspx", "");
                    }
                },
                {
                    text: "Edit Registration",
                    type: Components.ButtonTypes.Primary,
                    onClick: () => {
                        // Redirect to the edit form
                        document.location.href = "EditForm.aspx?ID=" + item.Id;
                    }
                }
            ]
        });
    }
}
```

### [[Next Step|Step 8]]