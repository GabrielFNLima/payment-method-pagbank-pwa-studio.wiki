# Common Errors

### Error: `ModuleTransformConfig: Invalid fileToTransform...`

If you encounter the error message:

![Error Screenshot](https://github.com/user-attachments/assets/2b2da556-a7f7-4d0e-b2f7-fbed9ddc594a)

This error typically occurs when PWA Studio doesn’t recognize the `@devgfnl` module as a trusted vendor. To fix this, add **@devgfnl** to the **trusted-vendors** list in your `package.json` file.

#### Solution

1. Open your project’s `package.json` file in the root directory.
2. Under the `pwa-studio` configuration, make sure the `trusted-vendors` array includes `@devgfnl`. If the array isn’t present, add it as shown below.

Your updated configuration should look like this:

```json
{
  "pwa-studio": {
    ...
    "trusted-vendors": [
      "@devgfnl"
    ]
  }
}
```

Adding `@devgfnl` to the `trusted-vendors` list allows PWA Studio to properly handle transformations for files provided by this module, resolving the error.