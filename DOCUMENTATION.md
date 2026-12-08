## Documentation

You can see below the API reference of this module.

### `init(ext)` <sup><small><kbd>function</kbd></small></sup>

Inits the GitHub extensions/colors.

#### Params
- **Boolean** `ext`: If `true`, the extensions will be initialized.

#### Return
- **Object** The `extensions` or `colors` object.

### `get(lang, handleOthers)` <sup><small><kbd>function</kbd></small></sup>

Gets the color object for the provided language.

#### Params
- **String** `lang`: The language to get the color for (case insensitive).
- **Boolean** `handleOthers`: If `false` and the color is not found `undefined` will be returned. Otherwise a gray color will be returned.

#### Return
- **Object|undefined** The color that was found.

### `ext(ext, handleOthers)` <sup><small><kbd>function</kbd></small></sup>

Get the color object for the provided extension.

#### Params
- **String** `ext`: The extension to get the color for.
- **Boolean** `handleOthers`: If `false` and the color is not found `undefined` will be returned. Otherwise a gray color will be returned.

#### Return
- **Object|undefined** The color that was found.

