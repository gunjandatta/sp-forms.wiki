### [[Previous Step|Step 6]]

## New Form

The new form will display the available day/time slots for a selected session. The "Sessions" list will be read to determine the available sessions slots.

### Design

We will use [bootstrap components](https://getbootstrap.com/docs/4.3/components) for this solution.

* [Jumbotron](https://getbootstrap.com/docs/4.3/components/jumbotron/) - Displays information about the form
* [Alert](https://getbootstrap.com/docs/4.3/components/alerts/) - Hidden by default, for any issues
* [Form](https://getbootstrap.com/docs/4.3/components/forms/) - Displays the sessions and available slots, when selected
* [Button Group](https://getbootstrap.com/docs/4.3/components/button-group/) - Save and Cancel buttons

### Code Overview

#### onSave method

* If form is valid, then add a new item
* On success, redirect to the display form
* On error, display the alert

#### Initialize the Form

Call the initialization common method, and link the cancel button to the custom "Cancel" button in the button group

#### Form Object

We are creating two rows containing dropdowns. The first will be linked to the available sessions, which controls the child dropdown displaying the day/time slots.

##### Sessions Control

* Utilize the onValidate event to ensure a session is selected
* Utilize the onChange event to update the sessions child dropdown
* Utilize the onControlRendering to dynamically set the "sessions" dropdown items

##### Available Sessions Control

* Utilize the onValidate event to ensure a slot is selected
* Utilize the onControlRendered to save a reference to the dropdown component

#### Button Group

* Cancel button should click the default "cancel" button, retrieved from the common init method
* Save button is linked to the onSave method

### [newForm.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/forms/newForm.ts)

```ts
import { Components, Helper, List } from "gd-sprest-bs";
import { ListName } from "../cfg";
import { ISessionInfo } from "./index.d";
import * as Common from "./common";

/**
 * New Form
 */
export const NewForm = (el: HTMLElement) => {
    let _ddlSession: Components.IDropdown;
    let _btnCancel: HTMLElement;
    let _sessionInfo: { [key: string]: Array<ISessionInfo> } = {}

    // Define the click event for the form
    let onSave = () => {
        // Ensure the form is valid
        if (form.isValid()) {
            // Display the saving dialog
            Helper.SP.ModalDialog.showWaitScreenWithNoClose("Saving the Registration", "This will close automatically");

            // Get the values
            let values = form.getValues();

            // Add a new item
            List(ListName).Items().add({
                Title: "View Registration",
                SessionsLUId: values["SelectedSession"].value
            }).execute(
                // Success
                item => {
                    // Close the dialog
                    Helper.SP.ModalDialog.commonModalDialogClose();

                    // Show the display form
                    document.location.href = "DispForm.aspx?ID=" + item.Id;
                },
                // Error
                () => {
                    // Close the dialog
                    Helper.SP.ModalDialog.commonModalDialogClose();

                    // Display the alert
                    errorMessage.el.classList.remove("d-none");
                }
            );
        }
    }

    // Initialize the form
    _btnCancel = Common.initForm(onSave);

    // Render a jumbotron
    Components.Jumbotron({
        el,
        title: "New Registration",
        content: "Please select a session and time slot."
    });

    // Error message for new form
    let errorMessage = Components.Alert({
        el,
        className: "d-none",
        type: Components.AlertTypes.Danger,
        header: "Error Registering Session",
        content: "There was an error saving your registration. Please try again."
    });

    // Generate the form
    let form = Components.Form({
        el,
        rows: [
            {
                control: {
                    name: "Session",
                    label: "Select a Session",
                    type: Components.FormControlTypes.Dropdown,
                    required: true,
                    loadingMessage: "Loading the Session Information",
                    onValidate: (control, item: Components.IDropdownItem) => {
                        return {
                            isValid: item && item.value.length > 0 ? true : false,
                            invalidMessage: "Please select a session."
                        };
                    },
                    onChange: (item: Components.IDropdownItem) => {
                        // Update the sessions
                        Common.updateSessions(_ddlSession, item ? item.data : null);
                    },
                    onControlRendering: (props: Components.IFormControlPropsDropdown) => {
                        // Return a promise, while we load the session information
                        return new Promise((resolve, reject) => {
                            // Query the session list
                            List("Sessions").Items().query({
                                OrderBy: ["Title", "SessionDay", "SessionTime"],
                                Select: ["Id", "Title", "SessionDay", "SessionTime"]
                            }).execute(items => {
                                // Set the default item
                                props.items = [{
                                    text: "Select a Session",
                                    value: ""
                                }];

                                // Parse the items
                                for (let i = 0; i < items.results.length; i++) {
                                    let item = items.results[i];

                                    // Get the session name
                                    let session = item["Title"];

                                    // Ensure the key exists
                                    if (_sessionInfo[session] == null) {
                                        // Create an array for this session
                                        _sessionInfo[session] = [];

                                        // Create a dropdown option for this session
                                        props.items.push({
                                            data: _sessionInfo[session],
                                            text: session,
                                            value: session
                                        });
                                    }

                                    // Append the day and time
                                    _sessionInfo[session].push({
                                        itemId: item.Id,
                                        day: item["SessionDay"],
                                        time: item["SessionTime"]
                                    });
                                }

                                // Resolve the promise
                                resolve(props);
                            });
                        });
                    }
                } as Components.IFormControlPropsDropdown
            },
            {
                control: {
                    name: "SelectedSession",
                    label: "Available Sessions",
                    type: Components.FormControlTypes.Dropdown,
                    onValidate: (control, item: Components.IDropdownItem) => {
                        // Ensure a value exists
                        return {
                            isValid: item != null,
                            invalidMessage: "Please select an available slot."
                        };
                    },
                    onControlRendered: control => {
                        // Save a reference to this control
                        _ddlSession = control.get() as any;
                    }
                } as Components.IFormControlPropsDropdown
            }
        ]
    });

    // Render the form buttons
    Components.ButtonGroup({
        el,
        buttons: [
            {
                className: "mr-2",
                text: "Cancel",
                type: Components.ButtonTypes.Danger,
                onClick: () => {
                    // Cancel the request
                    _btnCancel.click();
                }
            },
            {
                text: "Create Registration",
                type: Components.ButtonTypes.Primary,
                onClick: onSave
            }
        ]
    });
}
```

### [[Next Step|Step 8]]