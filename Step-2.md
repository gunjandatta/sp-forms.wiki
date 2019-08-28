### [[Previous Step|Step 1]]

# Configure Project

We will go over the configuration files, which will be used to compile and bundle our solution into a single javascript file.

## Update the Project Configuration

We will update the project's configuration (package.json) file, which was created in the previous step. Find the "scripts" property and define the build and prod commands, to execute webpack to bundle the solution. The build command will bundle the raw JS, so we can debug the code. The prod command will minify the output.

```
"scripts": {
  "build": "webpack --mode=development",
  "prod": "webpack --mode=production"
}
```

## Create the Configuration Files

### TypeScript

Refer to [typescript's documentation](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) for an overview of the configuration file. In VS Code, create a file called ```tsconfig.json``` in the root folder.

```
{
    "compilerOptions": {
        "target": "es5",
        "lib": [
            "dom",
            "es2015"
        ]
    },
    "include": [
        "src/**/*"
    ]
}
```

### Webpack

Refer to [webpack's documentation](https://webpack.js.org/configuration/) for an overview of the configuration file. In VS Code, create a file called ```webpack.config.js``` in the root folder.


```
var path = require("path");

// Export the configuration
module.exports = (env, argv) => {
    var isDev = argv.mode === "development";

    // Return the configuration
    return {
        // Main project files
        entry: [
            "./node_modules/gd-sprest-bs/dist/gd-sprest-bs.min.js",
            "./src/index.ts"
        ],

        // Output information
        output: {
            path: path.resolve(__dirname, "dist"),
            filename: "sp-forms" + (isDev ? "" : ".min") + ".js"
        },

        // External Libs
        // Since we are including the library as part of the entry point, we don't
        // want webpack to bundle the library twice.
        externals: {
            "gd-sprest": "$REST",
            "gd-sprest-bs": "$REST"
        },

        // Resolve the file names
        resolve: {
            extensions: [".js", ".ts"]
        },

        // Compiler Information
        module: {
            rules: [
                // Handle SASS Files
                {
                    test: /\.s?css$/,
                    use: [
                        // Create the style nodes from the CommonJS code
                        { loader: "style-loader" },
                        // Translate css to CommonJS
                        { loader: "css-loader" },
                        // Compile sass to css
                        { loader: "sass-loader" }
                    ]
                },
                // Handle TypeScript Files
                {
                    test: /\.tsx?$/,
                    exclude: /node_modules/,
                    use: [
                        // Step 2 - Compile JavaScript ES6 to JavaScript Current Standards
                        {
                            loader: "babel-loader",
                            options: {
                                presets: ["@babel/preset-env"]
                            }
                        },
                        // Step 1 - Compile TypeScript to JavaScript ES6
                        {
                            loader: "ts-loader"
                        }
                    ]
                }
            ]
        }
    };
}
```

### [[Next Step|Step 3]]