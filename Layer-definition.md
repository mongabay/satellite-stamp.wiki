# Layer definition

---

**⚠️ This documentation is a work in progress.** Please do not use it as a reference as of now.

TODO:
- Add the URL to the link of the introduction
- Document the general top-level `config` property
- Document the specific properties of `config` for the different types of layer
- Document the `init` top-level property
- Document the `params` top-level property
- Explain how to sync the legend with the `config` function or the `decodeParams` and `decodeFunction` properties
- Add a table of content at the beginning of the page

- Document the attributions
- Document the presets
- Add the step-by-step guide on how to add and remove layers
- Add the documentation on how to upload layers to Mapbox (and link it to the step-by-step guide)
- Update the wiki homepage
- Update the README file to link to the wiki

---

If you want to add, edit or remove data layers from the app, you need to understand their structure and how each of their properties shapes them.

This page contains everything you need to make conscious changes. If you're looking for a step-by-step guide on how to add, edit or remove layers, check this [page]().

## Overview

The layers, as well as their groups and presets are all located in one place: [`components/map/constants.js`](https://github.com/mongabay/satellite-stamp/blob/master/components/map/constants.js).

In this file, you will find 5 objects:
- `ATTRIBUTIONS`
- `BASEMAPS`
- `CONTEXTUAL_LAYERS`
- `DATA_LAYERS`
- `PRESETS`

3 of those objects directly translate into the sidebar's accordions: `DATA_LAYERS`, `CONTEXTUAL_LAYERS` and `BASEMAPS`.

The contextual layers and the basemaps are shaped differently from the data layers because some of them are directly defined in the Mapbox' “PRODUCTION” style. While we won't detail their definition here, they quite resemble the definition of the data layers.

`ATTRIBUTIONS` contains the attributions shown at the bottom of the map when toggling on the layers. `PRESETS` represents the list of presets shown when clicking “Map presets” at the bottom of the sidebar.

Both of those objects reference layers, so it is important they are updated at the same time you update the rest of the file.

## General definition of the data layers

The data layers are defined by the `DATA_LAYERS` object.

For each tuple key-value, the key represents the ID of a layer, and the value, its definition. Each key _must_ be unique and is usually a [slug](https://en.wikipedia.org/wiki/Clean_URL#Slug) of the layer's name.

The actual definition is also an object, which follows a very strict standard. Any deviation from this standard will most likely provoke a crash as the layers are not validated.

Here's a breakdown of the top-level _mandatory_ properties:
- `label`: name of the layer, as shown in the UI (ex: `Forest canopy height`)
- `attributions`: the layer's attributions
- `config`: configuration of the layer for the [Mapbox GL](https://docs.mapbox.com/mapbox-gl-js/overview/) library (custom definition based on Mapbox')
- `legend`: how the legend is displayed

### `attributions` property

Some layers require attributions to be shown when displayed on the screen. This property let you define which ones are.

The property is an array of strings. If a layer doesn't have attributions, then its value _must_ be an empty array `[]`. If it does have some, then the property should list the IDs of the attributions.

For example, if the value is `['rw', 'planet']`, the layer will show the attributions for which the ID is `'rw'` or `'planet'`. The attributions IDs, like the layers IDs, are unique and slugs.

When setting a layer's attributions, you need to make sure they exist in the `ATTRIBUTIONS` object. If they don't, the app will most likely crash.

### `config` property

TODO

### `legend` property

The legend property is mandatory and is an object. They are 4 different types of legend: `'basic'`, `'gradient'`, `'choropleth'` and `'group'`. Depending on the type of legend, its definition changes, though the top level properties stay the same.

The top level properties of the object are:
- `type`: one of the 4 types defined previously
- `items`: an array of legend items

Below are the specifics of each legend type:
<details>
  <summary><code>'basic'</code> legend</summary>

  A `'basic'` legend is a legend where each of the elements of the layer are coded by one color only. This is the case of the “Primary forests” layer, for example.

  For this legend, `type` must be set to `'basic'`, and `items` must be an array of objects with the following two properties: `color`, the hexadecimal color of the item, and `value`, the name of the category it represents.

  For example, here is the legend's definition of the “Primary forests” layer:
  ```js
  {
    type: 'basic',
    items: [
      {
        color: '#658434',
        name: 'Primary forest',
      },
    ],
  }
  ```
</details>

<details>
  <summary><code>'gradient'</code> legend</summary>

  A `'gradient'` legend is used when the elements of a layer use a continuous scale between several colors. The gradient will be automatically computed between the different stop colors.

  For this legend type, the `items` property is an array of objects, with the following two properties: `color`, the hexadecimal color of the stop, and `value`, the value associated with the color (a string).
  
  Please note that the labels (represented by `value`) will be distributed equally in the legend so that the consecutive items must have `value` properties with the same difference (0, 5, and 10 all have a spacing of 5, but 0, 10 and 15 don't).

  As an example, here is the legend's definition of the “Forest canopy height” layer:
  ```js
  {
    type: 'gradient',
    items: [
      {
        color: '#ffffff',
        value: '0',
      },
      {
        color: '#559C01',
        value: '50 m',
      },
    ],
  }
  ```
</details>

<details>
  <summary><code>'choropleth'</code> legend</summary>

  A `'choropleth'` legend is quite similar to the `'basic'` one but represents a choropleth, which means that each consecutive item builds on the previous one.
  
  The `items` property is defined exactly the same as for the `'basic'` one, which means it is an array of objects that have two properties: `color`, the hexadecimal color of the item, and `name`, the label associated with it.

  Below, you can see the legend definition of the “Urban built-up Area” layer:
  ```js
  {
    type: 'choropleth',
    items: [
      {
        name: '<1975',
        color: '#ff0000',
      },
      {
        name: '1975-1990',
        color: '#ff7f00',
      },
      {
        name: '1990-2000',
        color: '#ffff00',
      },
      {
        name: '2000-2014',
        color: '#f7f7f7',
      },
    ],
  }
  ```
</details>

<details>
  <summary><code>'group'</code> legend</summary>

  A `'group'` legend is a `'basic'` one with groups. Each legend item is also defined by a color and label, but in addition, it is a dropdown that has sub-items.

  This legend type is used for layers which displays a lot of different categories that can be grouped into fewer.

  The `items` property is an array of objects containing the following properties: `color`, an hexadecimal color that represents the item, `name`, the label associated with it, and `items`, the sub-items it contains.

  Note that only two levels of nesting are supported and that each top-level item _must_ have sub-items.

  As an example, here is a simplified version of the legend's definition of the “All Crops” layer:
  ```js
  {
      type: 'group',
      items: [
        {
          color: '#0000FF',
          name: 'Pulses and legumes',
          items: [
            {
              color: '#00008B',
              name: 'Beans',
            },
          ],
        },
        {
          color: '#E6E6FA',
          name: 'Fibres',
          items: [
            {
              color: '#E6E6FA',
              name: 'Cotton',
            },
            {
              color: '#FFF0F5',
              name: 'Other fibre crops',
            },
          ],
        },
      ],
    }
  ```
</details>

Finally, some layers also display a timeline in the legend. The timeline configuration is part of the legend's definition and is represented by the property `timeline`.

While the timeline is defined as part of the legend, in order for it to interact with the layer, the top-level `config` property of the layer or its optional top-level `decodeParams` and `decodeFunction` properties (if raster) must also be configured in sync.

Here is the list of the _mandatory_ properties of the `legend` object:
- `minDate`: minimum date the user can select, in the format YYYY-MM-DD
- `maxDate`: maximum date the user can select, in the format YYYY-MM-DD
- `dateFormat`: [Moment.js format](https://momentjs.com/docs/#/displaying/format/) used to display the date in the interface
- `step`: step between two selectable dates (integer)
- `interval`: [Moment.js duration](https://momentjs.com/docs/#/manipulating/add/) that the step represents

For example, if a layer allows the user to select each 1st of a month between 2000 and 2020, and the date is displayed as a shorthand for the month and the year, here is how the timeline would be configured:
```js
{
  timeline: {
    minDate: '2000-01-01',
    maxDate: '2020-12-01',
    dateFormat: 'MMM YYYY',
    step: 1,
    interval: 'months',
    range: false, // See below the explanation of `range`
  },
}
```

There are also other optional properties that can be set:
- If the user shouldn't select a range of dates, but only one point in time, then the property `range` must be set to `false`.
- If the layer is playable, then `canPlay` must be set to `true`, and you can customize its speed by setting how much time is spent on each stop with `speed` (integer, time in milliseconds).
- If only specific dates can be chosen by the user, then set `step` to `null` and define the `marks` object so the keys are are a number of steps since `minDate` and the values are the labels associated with them.

For example, if you want a timeline where only three years can be selected, 2000, 2003, and 2011, here is how you would define it:
```js
{
  timeline: {
    minDate: '2000-01-01',
    maxDate: '2011-01-01',
    dateFormat: 'YYYY',
    step: null,
    interval: 'years',
    range: false,
    marks: {
      0: '2000',
      3: '', // You can decide not to show the label of a specific date
      11: '2011',
    }
  },
}
```

