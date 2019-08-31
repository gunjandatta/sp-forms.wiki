### [[Previous Step|Step 7]]

## Edit Form

The edit form will display mirror the new form. We will need to enhance it to default the values of the dropdown, and update the existing list item instead of adding.

### Design

We will use [bootstrap components](https://getbootstrap.com/docs/4.3/components) for this solution.

* [Jumbotron](https://getbootstrap.com/docs/4.3/components/jumbotron/) - Displays information about the form
* [Alert](https://getbootstrap.com/docs/4.3/components/alerts/) - Hidden by default, for any issues
* [Form](https://getbootstrap.com/docs/4.3/components/forms/) - Displays the sessions and available slots, when selected
* [Button Group](https://getbootstrap.com/docs/4.3/components/button-group/) - Update and Cancel buttons

### Code Overview

#### onSave Updates

The onSave method will need to be updated to "Update" instead of "Add"

#### Form

The selected session list item will need to be queried, along with the sessions. We will update the onControlRendering method utilize the "web" [request execution](https://gunjandatta.github.io/dev/request-execution) _wait flag_ to ensure the requests are executed in order. This will be needed to ensure the selected session is selected, when creating the dropdown items. The update sessions common method will need to be updated to include the selected session item id.

### [editForm.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/forms/editForm.ts)

```ts
import { Components, Helper, Web } from "gd-sprest-bs";
import { ListName } from "../cfg";
import { ISessionInfo } from "./index.d";
import * as Common from "./common";

/**
 * Edit Form
 */
export const EditForm = (el: HTMLElement) => {
    let _ddlSession: Components.IDropdown;
    let _itemId = Common.getItemID();
    let _sessionInfo: { [key: string]: Array<ISessionInfo> } = {}

    // Define the click event for the form
    let onSave = () => {
        // Ensure the form is valid
        if (form.isValid()) {
            // Display the saving dialog
            Helper.SP.ModalDialog.showWaitScreenWithNoClose("Saving the Registration", "This will close automatically");

            // Get the values
            let values = form.getValues();

            // Update the item
            Web().Lists(ListName).Items(_itemId).update({
                SessionsLUId: values["SelectedSession"].value
            }).execute(
                // Success
                () => {
                    // Close the dialog
                    Helper.SP.ModalDialog.commonModalDialogClose();

                    // Show the display form
                    document.location.href = "DispForm.aspx?ID=" + _itemId;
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
    Common.initForm(onSave);

    // Render a jumbotron
    Components.Jumbotron({
        el,
        title: "Update Registration",
        content: "Please select a session and time slot."
    });

    // Error message for new form
    let errorMessage = Components.Alert({
        el,
        className: "d-none",
        type: Components.AlertTypes.Danger,
        header: "Error Registering Session",
        content: "There was an error updating your registration. Please try again."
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
                            let web = Web();
                            let selectedItem = null;
                            let selectedSession = null;

                            // Get the current list item
                            web.Lists(ListName).Items(_itemId).query({
                                Expand: ["SessionsLU"],
                                Select: ["Title", "SessionsLUId", "SessionsLU/Title", "SessionsLU/SessionInfo"]
                            }).execute(item => {
                                // Save the selected session
                                selectedItem = item;
                                selectedSession = item["SessionsLU"]["Title"];
                            });

                            // Query the session list
                            web.Lists("Sessions").Items().query({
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
                                            isSelected: session == selectedSession,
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

                                // Update the sessions
                                Common.updateSessions(_ddlSession, _sessionInfo[selectedSession], selectedItem.Id)
                            }, true); // Setting true will wait for the previous request to complete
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
                    // Redirect to the edit form
                    document.location.href = "DispForm.aspx?ID=" + _itemId;
                }
            },
            {
                text: "Update Registration",
                type: Components.ButtonTypes.Primary,
                onClick: onSave
            }
        ]
    });
}
```

### [[Next Step|Step 10]]