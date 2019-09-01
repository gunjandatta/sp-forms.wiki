### [[Previous Step|Step 10]]

## Demo

### Configuration

#### Build the solution

Run ```npm run build``` to create the ```dist/sp-forms.js``` bundled JavaScript file.

#### Upload SharePoint Assets

Access your SharePoint site and upload the ```dist/sp-forms.js``` file to the ```Site Assets``` library root folder.

#### Install the Solution

Ensure you are view a "Classic Page". There is a link in the bottom left which will allow you to view the page in classic mode. Press (F-12 or Ctrl+Shift+I) to access the developer tools. Type in the following to load the library, to make the ```FormsDemo``` global variable available.

```js
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/sp-forms.js"; document.head.appendChild(s);
```

#### Create the SharePoint Lists

```js
FormsDemo.Configuration.install()
```

![Install Solution](https://github.com/gunjandatta/sp-forms/blob/master/images/demo-install.png)

#### Add Sample Data

```js
FormsDemo.Configuration.createSampleData()
```

![Add Sample Data](https://github.com/gunjandatta/sp-forms/blob/master/images/demo-sample-data.png)

#### Update the List Forms

```js
FormsDemo.Configuration.updateListForms()
```

![Update List Forms](https://github.com/gunjandatta/sp-forms/blob/master/images/demo-update-list-forms.png)

### Test

Make sure you are viewing the "Classic Page". There is a link in the bottom left to revert to it. In a real-world solution, you will need to set the list settings to ensure the "Classic Experience" is selected.

#### Create New Item

Access the custom forms demo list and add a new item.

![Update List Forms](https://github.com/gunjandatta/sp-forms/blob/master/images/demo-create-session.png)

#### View Session Information

After adding the item, it will redirect you to the display form.

![View Session Information](https://github.com/gunjandatta/sp-forms/blob/master/images/demo-view-session.png)

#### Edit Session Information

From the display form, click on the "Edit" button and proceed to make an update. Validate the change after updating the form.

![Update Session Information](https://github.com/gunjandatta/sp-forms/blob/master/images/demo-update-session.png)

#### Uninstall Solution

Ensure you are view a "Classic Page". There is a link in the bottom left which will allow you to view the page in classic mode. Press (F-12 or Ctrl+Shift+I) to access the developer tools. Type in the following to load the library, to make the ```FormsDemo``` global variable available. Run the uninstall command to remove the solution.

```js
var s = document.createElement("script"); s.src = "/sites/demo/siteassets/sp-forms.js"; document.head.appendChild(s);
FormsDemo.Configuration.uninstall()
```