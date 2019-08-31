### [[Previous Step|Step 2]]

# Code Solution

Now that we have created and configured the project, it's time for the fun stuff...the code.

## Code Example

This code example will create a custom form for storing session information. The form should display a simple parent-child dropdown list for selecting a session.

### Source Code

- [[src/cfg.ts|Step 4]] - Define the SharePoint assets.
- [[src/forms/common.ts|Step 5]] - Copy the common methods for the forms components.
- [[src/forms/(index files)|Step 6]] - Define the custom intellisense for the form.
- [[src/forms/new.ts|Step 7]] - Create the new form, displaying a parent/child dropdown example.
- [[src/forms/display.ts|Step 8]] - Create the display form.
- [[src/forms/edit.ts|Step 9]] - Create the edit form.
- [[src/index.ts|Step 10]] - This is the main entry point for the source code. It will generate the global variables and initialize the solution.

### Next Steps

This is just a code example, so I kept a lot of code within the various form code files. I encourage you to update this solution and further customize it for your client requirements. Below are some examples of what I recommend you do first.

#### Custom Styling

Add custom css/sass styling to the solution.

#### Data Source

Create a data source file, and move all of the code related to getting the list data here. Create various common methods for getting list data and update the forms to use these methods.

#### Capacity

Update the solution to count the number of registrations that already exist, and use the "disable" property for the dropdown list item to ensure it can't be selected.

### [[Next Step|Step 4]]