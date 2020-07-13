For some layers or basemaps, attributions are required. In this guide, you will learn how to add new attributions, edit existing ones, and even how to remove them.

# Table of content

- [Adding attributions](#adding-attributions)
- [Editing attributions](#editing-attributions)
- [Removing attributions](#removing-attributions)

# Adding attributions

_All the attributions are stored in the file `components/map/constants.js`, in the variable `ATTRIBUTIONS`. It is a key-value object where the keys are IDs and the values, the actual attributions displayed in the interface._

When you add a new layer (or basemap), and if it requires attributions, you need to define an `attributions` property which lists all the IDs of the attributions it requires (see [here](https://github.com/mongabay/satellite-stamp/wiki/Layer-definition#attributions-property) for more information).

If you need to add some attributions that are not present in the `ATTRIBUTIONS` object, here's how to to it:
1. Decide of a unique ID for your attribution (for example, `'gfw'`)
2. Add that ID as a new key in the object
3. Add as value the actual attribution you want to be displayed in the interface (for example, `'Data from Global Forest Watch'`)

The value of the key must be a string, but you can use some HTML like links inside. If you add links to external pages, we recommend you add two attributes, `target="_blank"` and `rel="noopener noreferrer"`, to your `<a />` tags to force those pages to open in a new tab and prevent them from getting access to the tool's code.

Once you have done these changes, please run the server locally and test if the app behaves correctly. To do so, [follow the instructions](https://github.com/mongabay/satellite-stamp#getting-started) of the README file.

**⚠️ If a layer (or basemap) references the ID of an attribution that doesn't exist, the app may crash.** Please test your changes before deploying them.

If everything looks ok, create a new commit in the `master` branch and push it. The application will be automatically deployed. You can [follow the deployment progress](https://github.com/mongabay/satellite-stamp/actions) in the “Actions” tab on Github.

# Editing attributions

_All the attributions are stored in the file `components/map/constants.js`, in the variable `ATTRIBUTIONS`. It is a key-value object where the keys are IDs and the values, the actual attributions displayed in the interface._

The attributions are stored in the `ATTRIBUTIONS` object, apart from the layers and basemaps, so they can be re-used. This means that if two layers use the same attribution, and you edit it, then both layers will show the new text.

If that's ok for you, then:
1. Identify the ID of the attribution you want to edit (the attributions associated with a layer are listed in its `attributions` property)
2. Find the ID in the `ATTRIBUTIONS` object and edit its value

The value must be a string, but you can use some HTML like links inside. If you add links to external pages, we recommend you add two attributes, `target="_blank"` and `rel="noopener noreferrer"`, to your `<a />` tags to force those pages to open in a new tab and prevent them from getting access to the tool's code.

If several layers use the same attribution but want only some of them to display a different text, then you need to:
1. Create a new attribution ID
2. As a value, add the new text you want to use
3. For each of the layers you want to update, replace the ID of the previous attribution (in the `attributions` property) by the new one

Once you have done these changes, please run the server locally and test if the app behaves correctly. To do so, [follow the instructions](https://github.com/mongabay/satellite-stamp#getting-started) of the README file.

**⚠️ If a layer (or basemap) references the ID of an attribution that doesn't exist, the app may crash.** Please test your changes before deploying them.

If everything looks ok, create a new commit in the `master` branch and push it. The application will be automatically deployed. You can [follow the deployment progress](https://github.com/mongabay/satellite-stamp/actions) in the “Actions” tab on Github.

# Removing attributions

_All the attributions are stored in the file `components/map/constants.js`, in the variable `ATTRIBUTIONS`. It is a key-value object where the keys are IDs and the values, the actual attributions displayed in the interface._

If you want to remove attributions, you need to make sure they are not used by any layer or basemap anymore. To do so:
1. Locate the attribution in the `ATTRIBUTIONS` object
2. Search within the file if the ID is used anywhere else in the `DATA_LAYERS` or `BASEMAPS` objects
3. If it is used, remove the ID from their `attributions` property
4. Remove the key-value from `ATTRIBUTIONS`

Once you have done these changes, please run the server locally and test if the app behaves correctly. To do so, [follow the instructions](https://github.com/mongabay/satellite-stamp#getting-started) of the README file.

**⚠️ If a layer (or basemap) references the ID of an attribution that doesn't exist, the app may crash.** Please test your changes before deploying them.

If everything looks ok, create a new commit in the `master` branch and push it. The application will be automatically deployed. You can [follow the deployment progress](https://github.com/mongabay/satellite-stamp/actions) in the “Actions” tab on Github.