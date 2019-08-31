### [[Previous Step|Step 4]]

## Custom Intellisense

### Code Overview

* Session Information
     * Intellisense reference for the session information
     * This can be further customized with other information
* Main source file for the forms folder
     * Export the form components

### [index.d.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/forms/index.d.ts)

```ts
export interface ISessionInfo {
    itemId: number;
    day: string;
    time: string;
}
```

### [index.ts](https://raw.githubusercontent.com/gunjandatta/sp-forms/master/src/forms/index.ts)

```ts
export * from "./displayForm";
export * from "./editForm";
export * from "./newForm";
```

### [[Next Step|Step 6]]