### [[Previous Step|Step 6]]

## Display Form

The display form will display the selected session information.

### Design

* [Jumbotron](https://getbootstrap.com/docs/4.3/components/jumbotron/) - Displays information about the form
* [Form](https://getbootstrap.com/docs/4.3/components/forms/) - Displays the session information
* [Button Group](https://getbootstrap.com/docs/4.3/components/button-group/) - Save and Cancel buttons

### Code Overview

Display the built-in SharePoint Modal Dialog library to display a loading dialog. Once we have loaded the list item information, we will render the form and close the dialog.

#### Load Selected Session Information

We will utilize the REST API's [OData](https://gunjandatta.github.io/dev/odata) query to get the selected session information. By default it will only return the "ID", which isn't helpful. We will need to expand the field and select the lookup fields we want.

#### Form

Since we are only displaying the information, we will use the "isReadOnly" property to ensure it's not editable. We will use the calculated field to get the day and time information, since choice fields cannot be queried with lookup fields.

#### Button Group

* Cancel button should go back to the default list view
* Edit button should go to the edit form

### [displayForm.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/forms/displayForm.ts)

```ts
import { Components, Helper, List } from "gd-sprest-bs";
import { ListName } from "../cfg";
import * as Common from "./common"

/**
 * Display Form
 */
export const DisplayForm = (el: HTMLElement) => {
    // Display a loading message
    Helper.SP.ModalDialog.showWaitScreenWithNoClose("Loading the Registration").then(dlg => {
        // Get the list form webpart element
        let elWebpart = document.querySelector(".ms-webpart-zone > div[id^='MSOZoneCell']") as HTMLElement;
        if (elWebpart) {
            // Hide the default list form
            elWebpart.style.display = "none";
        }

        // Render a jumbotron
        Components.Jumbotron({
            el,
            title: "Session Information"
        });

        // Get the list item information
        // We are expanding the lookup field to include the "calculated" information field
        // You cannot expand "choice" fields, which is why a "calculated" field was created
        List(ListName).Items(Common.getItemID()).query({
            Expand: ["SessionsLU"],
            Select: ["Id", "Title", "SessionsLU/Title", "SessionsLU/SessionInfo"]
        }).execute(item => {
            // Get the session day/time information
            let day, time = null;
            let luItem = item["SessionsLU"] || null;
            if (luItem) {
                let sessionInfo = (luItem["SessionInfo"] || "").split(" - ");
                day = sessionInfo[0];
                time = sessionInfo[1];
            }

            // Render the form
            Components.Form({
                el,
                value: {
                    Session: luItem ? luItem["Title"] : "",
                    SessionDay: day || "",
                    SessionTime: time || ""
                },
                rows: [
                    {
                        control: {
                            name: "Session",
                            label: "Registered Session:",
                            type: Components.FormControlTypes.TextField,
                            isReadonly: true
                        }
                    },
                    {
                        control: {
                            name: "SessionDay",
                            label: "Session Day:",
                            type: Components.FormControlTypes.TextField,
                            isReadonly: true
                        }
                    },
                    {
                        control: {
                            name: "SessionTime",
                            label: "Session Time:",
                            type: Components.FormControlTypes.TextField,
                            isReadonly: true
                        }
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

            // Close the dialog
            dlg.close();
        });
    });
}
```

### [[Next Step|Step 8]]