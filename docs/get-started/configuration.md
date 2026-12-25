# Configuration

You can customise Element Index Defaults’ settings using a PHP configuration file. This is optional: each setting has a default, so you only need to include the values you want to change.

To override a setting, create `element-index-defaults.php` in your Craft project’s `/config` directory and return an array of setting names and values. For example, the following will set the initial entry-index columns to title, post date and expiry date:

```php
<?php

return [
    'elementDefaults' => [
        \craft\elements\Entry::class => ['title', 'postDate', 'expiryDate'],
    ],
];
```

All other settings keep their defaults. Add any further settings you want to change to the same array. The options below explain the available settings and their defaults. You can also manage these settings in the control panel under **Settings → Element Index Defaults**.

## Configuration Options
::: reference
### `elementDefaults`

**Type:** `array` · **Default:** `[]`

A collection of attributes for elements that are defaults. The key for the array should be the element class, and the value being an array of element attributes that are enabled to be used as table columns in the element index.

The plugin supplies its own columns for three element types, which replace Craft's default columns even when this array is empty:

| Element type | Columns |
| --- | --- |
| Entries | `title`, `postDate`, `expiryDate`, `authors`, `link` |
| Categories | `title`, `link` |
| Assets | `title`, `filename`, `size`, `dateModified` |

Add a class key to change the columns for one of these, or to set them for another element type. Your list replaces the whole list for that element type, so include every column you want to show, and use attributes available on that element type.

To check the change from the example above, open the Entries index in a browser with no saved column choices, on a source that has no columns set in Craft's **Customize sources** window. The columns should be Title, Post Date and Expiry Date, in that order.

When an existing index looks unchanged, one of two things is taking precedence. An editor's own column choices are saved for each source in their browser, so select **Use defaults** in the index's **View** menu, or test in a private window or another browser. Signing in as a different user in the same browser keeps the same choices. Columns saved for a source in **Customize sources** apply to everyone, and the plugin's defaults aren't used for that source.
:::
