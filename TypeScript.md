Create a [tsconfig.json](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) inside your [cypress](https://docs.cypress.io/app/core-concepts/writing-and-organizing-tests#Folder-structure) folder:

```sh
touch cypress/tsconfig.json
```

Add the configuration:

```json
{
  "compilerOptions": {
    "target": "es2021",
    "types": ["cypress", "cy-ai"]
  },
  "include": ["../node_modules/cypress", "../node_modules/cy-ai", "./**/*.ts"],
  "exclude": ["node_modules"]
}
```
