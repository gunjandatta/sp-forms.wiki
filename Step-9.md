### [[Previous Step|Step 8]]

## Main Source File

### Code Overview

#### Global Variable

The global variable will be created for the script editor webparts that are on the list form pages. We will be utilizing the SharePoint script-on-demand (SOD) library to notify the scripts that the library has been loaded. This will notify the script editor webpart that the library has been loaded, and to call the new/edit/display form render methods.

### [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/index.ts)

```ts
import { Helper } from "gd-sprest-bs";
import { Configuration } from "./cfg";
import * as Forms from "./forms";

/**
 * Global Variable
 */
window["FormsDemo"] = {
    Configuration,
    DisplayForm: Forms.DisplayForm,
    EditForm: Forms.EditForm,
    NewForm: Forms.EditForm
}

// Notify SharePoint that this library is loaded
Helper.SP.SOD.notifyScriptLoadedAndExecuteWaitingJobs("forms-demo");
```

### [[Next Step|Step 10]]