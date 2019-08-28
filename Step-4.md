### [[Previous Step|Step 5]]

# [cfg.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/cfg.ts)

The [gd-sprest](https://gunjandatta.github.io/topics/automation) library has Helper components to make SharePoint development easier.

## Import the Components

```
import { Helper } from "gd-sprest";
```

## Create the Configuration

Utilize the intellisense to help build the configuration. The configuration has the ability to create custom actions against the site collection and/or web. We will create a custom action that will be deployed against the web for this demo.

```
/**
 * Configuration
 */
export const Configuration = Helper.SPConfig({
    // Custom Action Configuration
    CustomActionCfg: {
        // Target the Web
        Web: [
            {
                Location: "ScriptLink",
                Name: "Menu",
                Title: "Menu",
                Description: "Displays a 'Menu' in the top ribbon row.",
                ScriptSrc: "~site/siteassets/demoRibbonMenu.js"
            }
        ]
    }
});
```

### [[Next Step|Step 7]]