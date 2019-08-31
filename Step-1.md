# Create Project

We will be using [Node Package Manage](https://www.npmjs.com/) to manage our libraries.

### Create the project

Create the project folder, and navigate to it in your console. Below is the command to create the project. We will use "--y" to auto-select the default options.

```
npm init --y
```

#### Example

[[https://github.com/gunjandatta/sp-forms/blob/master/images/init-create-project.png|alt=create project]]

### Download Libraries

Open the project in VS Code. Press ctrl+` to display the terminal, which will be used to install the libraries using npm.

#### Required for Solution

We will be using the core [gd-sprest](https://gunjandatta.github.io) library for this solution.

##### SharePoint REST Bootstrap Framework

The [gd-sprest-bs](https://gunjandatta.github.io) library is used to interact with the SharePoint REST API. It also contains a "Components" class which render [Bootstrap](https://gunjandatta.github.io/extras/bs/) components.

```
npm i --save gd-sprest-bs
```
_The 'i' is for "install"_
_The '--save' will update the package.json file's "dependencies" property._

[[https://github.com/gunjandatta/sp-forms/blob/master/images/init-install-dependencies.png|alt=install dependencies]]

#### Required for Packaging Solution

We will be using [webpack](https://webpack.js.org/) and [babel](https://babeljs.io/) to compile and bundle the solution.

##### Babel

Babel is used to compile the code into javascript. We will utilize the environment preset to ensure the solution will work in the current browser standards.

```
npm i --save-dev @babel/core @babel/preset-env
```
_The '--save-dev' will update the package.json file's "devDependencies" property._

##### Webpack

Webpack is used to bundle the assets into a single file. We will use plugins to pass the files to babel through the webpack configuration file, created in the next step.

```
npm i --save-dev webpack webpack-cli ts-loader babel-loader
```

##### SASS

We will be using SASS for custom styling. These plugins will be referenced in the webpack configuration file, created in the next step.

```
npm i --save-dev style-loader css-loader sass-loader node-sass
```

##### Dev Components

```
npm i --save-dev @babel/core @babel/preset-env webpack webpack-cli ts-loader babel-loader style-loader css-loader sass-loader node-sass
```

[[https://github.com/gunjandatta/sp-forms/blob/master/images/init-install-dev-dep.png|alt=install dev components]]

### [[Next Step|Step 2]]