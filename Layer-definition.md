If you want to add, edit or remove data layers from the app, you need to understand their structure and how each of their properties shapes them.

This page contains everything you need to make conscious changes. If you're looking for a step-by-step guide on how to add, edit or remove layers, check this [page](https://github.com/mongabay/satellite-stamp/wiki/Add,-edit-or-remove-layers).

# Table of content

- [Overview](#overview)
- [General definition of the data layers](#general-definition-of-the-data-layers)
  - [`attributions` property](#attributions-property)
  - [`config` property](#config-property)
  - [`legend` property](#legend-property)
  - [`init` property (optional)](#init-property-optional)
  - [`params` property (optional)](#params-property-optional)
- [Specifics of `'raster'` layers](#specifics-of-raster-layers)
  - [`decodeParams` and `decodeFunction` properties (optional)](#decodeparams-and-decodefunction-properties-optional)
- [Specifics of `'vector'` layers](#specifics-of-vector-layers)
  - [`config.render` property](#configrender-property)
  - [`interactiveLayerIds` and `interactiveFeatureFormat` properties (optional)](#interactivelayerids-and-interactivefeatureformat-properties-optional)

# Overview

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

# General definition of the data layers

The data layers are defined by the `DATA_LAYERS` object.

For each tuple key-value, the key represents the ID of a layer, and the value, its definition. Each key _must_ be unique and is usually a [slug](https://en.wikipedia.org/wiki/Clean_URL#Slug) of the layer's name.

The actual definition is also an object, which follows a very strict standard. Any deviation from this standard will most likely provoke a crash as the layers are not validated.

Here's a breakdown of the top-level _mandatory_ properties:
- `label`: name of the layer, as shown in the UI (ex: `Forest canopy height`)
- `attributions`: the layer's attributions
- `config`: configuration of the layer for the [Mapbox GL](https://docs.mapbox.com/mapbox-gl-js/overview/) library (custom definition based on Mapbox')
- `legend`: how the legend is displayed

## `attributions` property

Some layers require attributions to be shown when displayed on the screen. This property let you define which ones are.

The property is an array of strings. If a layer doesn't have attributions, then its value _must_ be an empty array `[]`. If it does have some, then the property should list the IDs of the attributions.

For example, if the value is `['rw', 'planet']`, the layer will show the attributions for which the ID is `'rw'` or `'planet'`. The attributions IDs, like the layers IDs, are unique and slugs.

When setting a layer's attributions, you need to make sure they exist in the `ATTRIBUTIONS` object. If they don't, the app will most likely crash.

## `config` property

The `config` property is a mandatory object which tells [Mapbox GL](https://docs.mapbox.com/mapbox-gl-js/) how to render the layer on the map. Its definition varies quite consequently depending on the type of layer so this section only covers the common properties. The specifics of each layer type are defined in their own section below, outside of “General definition of the data layers”.

`config` has two common mandatory properties:
- `type`: the type of layer (either `'raster'` or `'vector'`)
- `source`: a specific object or a function returning it

The `source` object also depends on the `type`:

<details>
  <summary><code>source</code> for <code>'raster'</code> layers</summary>

  `'raster'` layers must define the `source` object (or function that returns that object) with the following properties:
  - `tiles`: array of the URLs of the tiles
  - `minzoom`: minimum value of the zoom at which the layer can be seen
  - `maxzoom`: maximum value of the zoom at which the layer can be seen

  `minzoom` and `maxzoom` must be a number between 0 and 22 (included).

  As an example, here is the entire `config` definition of the “Cattle density (cattle/km²)” layer:
  ```js
  {
    type: 'raster',
    source: {
      tiles: [
        'https://api.resourcewatch.org/v1/layer/10587041-b4c5-493d-ac9e-cf75bc2d58b7/tile/gee/{z}/{x}/{y}',
      ],
      minzoom: 2,
      maxzoom: 12,
    },
  }
  ```

  <hr />
</details>

<details>
  <summary><code>source</code> for <code>'vector'</code> layers</summary>

  The `source` property of `'vector'` layers can be defined in 3 ways. In any case, it must contain the `minzoom` and `maxzoom` properties:
  - `minzoom`: minimum value of the zoom at which the layer can be seen
  - `maxzoom`: maximum value of the zoom at which the layer can be seen

  `minzoom` and `maxzoom` must be a number between 0 and 22 (included).

  If you have the URL(s) of the vector tiles, then add a `tiles` property, and assign it an array of URLs (strings). For example, here's the `source` object of the “Indigenous and Community Lands” layer:
  ```js
  {
    tiles: [
      'https://tiles.globalforestwatch.org/landmark_land_rights/v20191111/default/{z}/{x}/{y}.pbf',
    ],
    minzoom: 0,
    maxzoom: 9,
  }
  ```

  If the layer is defined by a unique URL, like a Tileset ID or a TileJSON resource, then add a `url` property and assign it the URL. Here's the “Tree plantations” example:
  ```js
  {
    url: 'mapbox://resourcewatch.14e4gdsu',
    minzoom: 2,
    maxzoom: 12,
  }
  ```

  If the layer is the result of a query to [Carto](https://carto.com/), you need to define a `provider` object, with the following mandatory properties:
  - `type`: the type of provider, here `'carto'`
  - `account`: the name of the Carto account (string)
  - `layers`: array of layers, each layer is assigned an SQL query

  Each object of the array `layers` must have these properties:
  - `type`: set to `'cartodb'`
  - `options`: an object containing the `sql` property (which is the actual SQL query)

  For example, here's how the `source` object of the “Protected areas” layer is defined:
  ```js
  {
    minzoom: 0,
    maxzoom: 18,
    provider: {
      type: 'carto',
      account: 'rw-nrt',
      layers: [
        {
          options: {
            sql: 'SELECT * FROM bio_007_world_database_on_protected_areas',
          },
          type: 'cartodb',
        },
      ],
    }
  }
  ```

  <hr />
</details>

If you define `source` as a function, it must return the object described above. The function will receive 2 parameters:
- the date the user selected on the timeline (if any)
- an object that contains the values of the end-user settings (see the `params` property)

For example, the `config` object of the “Population (grid, 250 m)” layer is defined as follows:
```js
{
  type: 'raster',
  source: (year = 2015) => {
    // Depending on the year selected by the user on the timeline, we load the tiles from one URL or another
    const yearToTiles = {
      1975: 'https://api.resourcewatch.org/v1/layer/94946f97-a7b6-4ded-be7b-7bae63e3b892/tile/gee/{z}/{x}/{y}',
      1990: 'https://api.resourcewatch.org/v1/layer/24a8a270-bd69-4c99-bfdc-84c59ccbfaf9/tile/gee/{z}/{x}/{y}',
      2000: 'https://api.resourcewatch.org/v1/layer/3e3534ae-6052-4dd8-9fe9-19066aa18826/tile/gee/{z}/{x}/{y}',
      2015: 'https://api.resourcewatch.org/v1/layer/2b44782c-1f20-4868-9400-c3819f49ccc8/tile/gee/{z}/{x}/{y}',
    };

    return {
      tiles: [yearToTiles[year]],
      minzoom: 2,
      maxzoom: 12,
    };
  },
}
```

For each type of layer, `config` may have additional (sometimes required) properties. Please refer to their own section.

## `legend` property

The legend property is mandatory and is an object. They are 4 different types of legend: `'basic'`, `'gradient'`, `'choropleth'` and `'group'`. Depending on the type of legend, its definition changes, though the top level properties stay the same.

The top level properties of the object are:
- `type`: one of the 4 types defined previously
- `items`: an array of legend items
- `alignment` (optional): layout of the items, only available for the `'basic'` legend
  - `'vertical'` (default): the items are displayed vertically (on top of each other)
  - `'horizontal'`: the items are displayed horizontally (all on the same line)
  - `'columns'`: the items are split between two columns

Below are the specifics of each legend type:
<details>
  <summary><code>'basic'</code> legend</summary>

  A `'basic'` legend is a legend where each of the elements of the layer are coded by one color only. This is the case of the “Primary forests” layer, for example.

  For this legend, `type` must be set to `'basic'`, and `items` must be an array of objects (or a function returning an array of objects) with the following two properties: `color`, the hexadecimal color of the item, and `value`, the name of the category it represents. If `items` is defined as a function, it will receive the date the user selected on the timeline as unique parameter.

  There is another optional property, `alignment`, that can be defined to modify the appearance of the items. Its values can be `'vertical'` (default), `'horizontal'`, or `'columns'`. This last value is used for the layer “Tree cover loss (cumulative)”.

  As an example, here is the legend's definition of the “Primary forests” layer:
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

  <hr />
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

  <hr />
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

  <hr />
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

  <hr />
</details>

Finally, some layers also display a timeline in the legend. The timeline configuration is part of the legend's definition and is represented by the property `timeline`.

While the timeline is defined as part of the legend, in order for it to interact with the layer, the top-level `config` property of the layer or its optional top-level `decodeParams` and `decodeFunction` properties (if raster) must also be configured in sync (see the definition of those objects).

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


## `init` property (optional)

The `init` property is optional. Its value must be function that receives the entire layer as parameter. When preset, the function will be executed when the app is initialised.

The role of this function is to make modifications to the layer right before it is used by the application. For example, the `init` function of the “Deforestation alerts (GLAD)” layer fetches the date of last data and updates the configuration of the timeline accordingly.

If the function needs to perform asynchronous tasks, it must return a promise or be defined as an `async` function.

## `params` property (optional)

The `params` optional property represents the layer's end-user settings. For example, the layer “Deforestation alerts (GLAD)” lets the user choose if they only want to display confirmed alerts with a checkbox. This checkbox is configured via the `params` property.

The `params` property is an object whose keys are the IDs of the settings (slugs, usually written with [camelCase](https://en.wikipedia.org/wiki/Camel_case)) and the values are their configuration.

Their configuration is an object and its definition changes according to the type of input that is displayed in the interface. One constant remains: it must have a `label` property which is the name of the setting, as displayed in the UI.

<details>
  <summary>Checkbox setting</summary>

  If the setting must be represented by a checkbox, then in addition to the `label`, the `default` property, which is the default state of the checkbox, must be set to either `true` or `false`.
</details>

<details>
  <summary>Dropdown setting</summary>

  If the setting must be displayed as a dropdown (`<select>` HTML tag), then you need to define the following properties:
  - `values`: an array of options, which can be numbers or strings
  - `default`: the default value of the dropdown (number or string, depending on the type of the options)
</details>

<details>
  <summary>Free input setting</summary>

  If the setting should accept free text, then, in addition to `label`, you only need to define a `default` property with the default string value of the input. If you don't want to set a default value, then set `default` to an empty string `''`.
</details>

Once you have defined the settings, the layer needs to be able to interpret them. There are two options: either you define the `source` property of layer's top-level `config` property as a function, or you define the `decodeParams` and `decodeFunction` top-level optional properties (rasters only, and only supports “checkbox” settings).

If you opt for the first option, the second argument of the `source` function will be an object where the keys are the IDs of the settings and where the values are their current values. For example, the “Tree cover” layer defines a setting called `canopyDensity` and based on it determines the URL of the tiles. It's `config` function is the following:
```js
{
  // The first argument, year, comes from the timeline definition
  source: (year = 2010, { canopyDensity = 30 }) => {
    const yearToTiles = {
      2000: `https://earthengine.google.org/static/hansen_2014/gfw_loss_tree_year_${canopyDensity}_2014/{z}/{x}/{y}.png`,
      2010: `https://storage.googleapis.com/wri-public/treecover/2010/${canopyDensity}/{z}/{x}/{y}.png`,
    };

    return {
      tiles: [yearToTiles[year]],
      minzoom: 2,
      maxzoom: 12,
    };
  },
}
```

If you choose to use the `decodeParams`/`decodeFunction` method, then `decodeFunction` will have access to the settings via variables of the same name. Note that only settings of type boolean can be accepted (checkbox). The value of the variables will be a number: `0` for `false`, and `1` for `true`.

You must also define the settings in the `decodeParams` object: for each setting, add a key-value item where the key is the ID of the setting and the value is its default value. The default value in `decodeParams` must be a number (`0` or `1`).

The “Deforestation alerts (GLAD)” layer uses this method, it handles the `confirmedOnly` setting as follows:
```js
{
  params: {
    confirmedOnly: {
      label: 'Confirmed alerts only',
      default: false,
    },
  },
  decodeParams: {
    confirmedOnly: 0,
  },
  decodeFunction: `
    // This function has been shortened for the example
    float confidenceValue = 0.;

    // Note we can access the confirmedOnly setting here
    if (confirmedOnly > 0.) {
      confidenceValue = 200.;
    }
  `,
}
```

# Specifics of `'raster'` layers

## `decodeParams` and `decodeFunction` properties (optional)

Most of the `'raster'` layers don't need to define the `decodeParams` and `decodeFunction` optional properties. There are some particular cases though where they are needed:
- The layer encodes data for multiple years, within a unique tiles set (e.g. “Tree cover loss”)
- The layer encodes the raw data within the tiles set (e.g. “Forest canopy height”)

In the first case, layers such as “Tree cover loss” provide data for multiple dates (they have a timeline) but only have one tiles URL. This is acheived by storing data within the 3 RGB bands of the pixels, instead of their final color. In this particular example, the R band (red) of the pixels indicates _when_ the area represented by the pixel has suffered deforestation.

In the second case, layers might have been built to store raw data instead of the final colors too. For example, the “Forest canopy height” layer stores the height of the trees (in the area represented by the pixel) in all the 3 RGB bands. This means that if a pixel has the RGB color (80, 80, 80), the trees in the area have a height of 80₁₆ = 128₁₀ m.

The goal of the `decodeFunction` property is then to convert the incoming pixels so that their RGB values now means something visually. For the “Tree cover loss” layer, we would make the pixel transparent if there's not been any deforestation in the area, or give it a pink shade otherwise. For the “Forest canopy height” layer, we would give each pixel a green shade. The higher the trees are in the area, the darker the pixel would be.

In practice, `decodeFunction` is a shader written in [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language). It takes as input the 4 bands of a pixel (R, G, B and alpha) and modifies them according to what wants to be acheived. Here's how to access each of the variables:
- R: `color.r`
- G: `color.g`
- B: `color.b`
- alpha: `alpha`

The values of `color.r`, `color.g`, `color.b` and `alpha` are initially a number between 0 and 1 and must stay that way (continuous scale).

In addition, the function will receive as parameter all the variables defined in `decodeParams`. The `decodeParams` object is mandatory if you set up a `decodeFunction`. If you don't need access to separate variables, you can simply give it the value of an empty object: `{}`. Otherwise, the object must be defined as follows: the keys will be the name of the variables, and the values, their values. Only numbers are accepted as values.

Here's for example, the `decodeParams` object of the “Tree cover loss” layer:
```js
{
  startYear: 2001,
  endYear: 2018,
}
```

Finally, other variables are also available in `decodeFunction`:
- `startYear`: year of the start date
- `startMonth`: month of the start date, from 0 to 11
- `startDay`: day of the start date, from 1 to 366
- `endYear`: year of the end date
- `endMonth`: month of the end date, from 0 to 11
- `endDay`: day of the end date, from 1 to 366
- `numberOfDays`: number of days between the maximum selectable date and the minimum one
- `startDayIndex`: day index of the start date relative to the minimum selectable date
- `endDayIndex`: day index of the end date relative to the minimum selectable date

These variables all represent the date(s) selected by the user in the timeline, if any.

The use of `decodeFunction` and `decodeParams` is for advanced users only as it requires deep knowledge about programming, and the architecture of the app and the underlying [layer-manager](https://github.com/Vizzuality/layer-manager/) library.

# Specifics of `'vector'` layers

## `config.render` property

`render` is a mandatory property of the top-level `config` object of the `'vector'` layers. It must contain one property, `layers`, which is an array of layers, as defined by [Mapbox' style specification](https://docs.mapbox.com/mapbox-gl-js/style-spec/layers/).

It's important to note that each layer must specify the `source-layer` property. For layers coming from [Carto](https://carto.com/), `source-layer` must be set to `'layer0'`.

## `interactiveLayerIds` and `interactiveFeatureFormat` properties (optional)

If you want your layer to be interactive, i.e. to let the user click on the geometries to get information about them, then you need to define the `interactiveLayerIds` property.

`interactiveLayerIds` is an array of layer IDs and it lets the map knows which layers from `config.render.layers` can be interacted with.

For example, the layer “Indigenous and Community Lands” defines the following list of interactive layers:
```js
[
  'indigenous-community-lands-1',
  'indigenous-community-lands-2',
  'indigenous-community-lands-3',
  'indigenous-community-lands-4',
  'indigenous-community-lands-5',
]
```

If you look at the layer's `config.render.layers` layers, you'll see that each ID is used by one of them.

In addition, you can customize how the information is displayed in the tooltip using the `interactiveFeatureFormat` property. It is a function that will receive the properties of the clicked geometry and that returns an object where the keys are the names of the properties (as displayed in the UI) and the values are the actual values of the properties.

If we look at the same example from before, the layer defines `interactiveFeatureFormat` like this:
```js
properties => ({
  Country: properties.country,
  Identity: properties.identity,
  'Recognition status': properties.form_rec,
  'Documentation status': properties.doc_status,
  Name: properties.name,
  'Data contributor': properties.data_ctrb,
  'Data source': properties.data_src,
})
```

You can see that for some properties, only the case changes (“country” for example), and that for others they are given a completely different name (“form_rec” for example).

Using `interactiveFeatureFormat`, you can also change the value of the geometry properties or, add or remove properties.

If you decide not to provide the `interactiveFeatureFormat` property, then the raw names of the all properties will be displayed in the tooltip.