Modern skin is a completely new type of skin introduced in Digital Clock Next (and this is the main feature of the new core).

Why is it called "modern"? There is no strict reason for this. This is mostly inspirited by Winamp skin naming, it also has "classic" and "modern" skins. And these "modern" skins were introduced only in some later version and were completely different. The situation in my clock is the same: there is skin format used in previous clock version (i.e. "classic" skin), and completely new and different one introduced with new major version (i.e. "modern").

This skin format is very flexible and provides tons of options for clock customization. But the price of that flexibility is the fixed layout/structure (everything is defined in skin config file, rather than a set of runtime options), even any used colors and so on are explicitly defined in the skin (some possibilities to change such options as colors will be provided in further clock versions).

Even taking into account the fact that this document is pretty big and may look scary or make you think that the new format is too complex, it is actually not. Format is simple, just provides a lot of customization options, so many things must be described, so thats why the document is so big. But no special skills (e.g. knowledge of some programming language or specific tool) or tools are required - all you need is just a simple text editor and (optionally) graphics editor of your choice (if you plan to create or modify images).

## About this document

This document describes general skin structure and, the most important, all possible config keys (and values in some cases, when they are determined). It should not be considered as complete reference neither some kind of guide, this is something in between, it mixes the "boring" reference-style description of all possible options/parameters/values with some advices and useful practical notes. But in general, it is close to the reference rather than some guide.

For the completeness (and maybe easier "quick start"), some complete examples are also provided at the end of this document, one of them is very simple and ready-to-use.

## How to read this document

It is not strictly required to read the whole this document in sequential order. You can start with "[General structure](#general-structure)" and "[Configuration file](#configuration-file)" sections, than jump to any of other sections you are interested in or even directly to "[Examples](#examples)" section and then go back to any other section for more details.

Information in each section describes only some specific topic, so sections are mostly not related, but in some cases they refer to each other, so you will know where to look for more information if you need it.

## General structure

As in an older format, skin in this new format also represented as just a folder with a set of files inside. The main file is skin configuration file, it has fixed name - `skin.json` (all lowercase, and this is important). The rest of files are resources that are referenced in this config file. Resources can be placed into subfolders, it is up to you how to organize files, the structure is not fixed. Also resources are completely optional, it is possible to create fully functional and nice looking skin by providing just a config file with only few keys specified.

As before, folder name is not considered as skin name, and as general recommendation, it is better to use only latin characters and no spaces in its name (even clock has no such problems or limitations related to this).

## Configuration file

Configuration file uses JSON syntax. It was selected just because it is very widespread across different domains, it has simple syntax, and it allows to describe complex hierarchical structures in simple and clear way. Also as "bonus points" for it was the presence of pretty convenient parser in the library (Qt) I'm using for clock implementation. Even if you are not familiar with it, it is not a problem at all - its syntax is very simple and you will see all necessary expressions through the document, just continue reading.

The structure is not fixed, there are only few top-level mandatory keys, the rest is completely flexible (but some keys are also required, but their presence depends on the described items).

Configuration file must be named `skin.json` and UTF-8 (without BOM) encoded, preferably with Unix newlines (`\n`, linefeed). Windows newlines are not tested, but should work too. A lot of modern text editors have such settings as default (even in Windows environment, in Linux or macOS this is de-facto defaults). On Windows, if you are in doubt, just use [Notepad++](https://notepad-plus-plus.org/), it is small and simple, but has a lot of options (including the possibilities to change file encoding and line ending).

Configuration file parser is not so strict and doesn't do too much validation, so please be careful and attentive - with great power come great responsibility. Invalid data in config file should not cause the crash at least, but may lead to other unexpected results. Also you may notice that all examples in this document have only lowercase keys/values, and this is important - only lowercase strings are expected. Any unknown keys are ignored, improper values are also ignored in most cases and some reasonable default is taken instead.

Unfortunately, JSON doesn't provide syntax for comments, so any description is given only in text, not in any of snippets. Please look around the snippets to find any details about it.

### Top-level keys

There are only few top-level keys, and only the "name" key is strictly required. The rest are not marked as required, but without the "layout" the is completely useless, so this key is mandatory (just from the logic point of view). The last top-level key is "resources", it is completely optional.

The snippet below demonstrates bare minimum valid (but completely useless, as it is invisible) skin. Very likely some validation/enforcement will be added later, but for now it is completely valid.

```json
{
    "name": "example skin",
    "layout": [],
    "resources": {},
    "fonts": [],
    "effects": {}
}
```

The keys description follows:

- `name` - skin name, arbitrary non-empty string, this will be displayed in the list of available skins, required

  Unicode characters are supported and allowed, but not recommended.
  Also avoid long strings (let's say 20-25 characters long).
  Both recommendations are based on some UI implementation details.

- `layout` - array of layout items which defines how skin will look, see "[Layout definition](#layout-definition)" for details, mandatory

  This is the "heart" of the skin, here you describe everything from geometry to colors.
  It can contain a lot of different items connected in many ways, so thats why no UI with fixed set of options is possible.

- `resources` - "dictionary" which specifies all resources used in skin, see "[Resources definition](#resources-definition)" for details, optional

  This is used to describe almost all (there are few exception) images (at least for now) used in the skin.
  The section is completely optional and may not present in config at all or just be empty as in the example above.

- `fonts` - list of custom fonts used in the skin, see "[Custom fonts](#custom-fonts)" for more details and examples, optional

- `effects` - "dictionary" which defines commonly used effects, see "[Effects definition](#effects-definition)" for details, optional

## Resources definition

Resources definition is a "ID - resource dictionary". Any string allowed as key by JSON can be used as ID, but let's limit it to only latin characters with no spaces. You can give some meaning to these IDs, as they will be used to refer to the corresponding resource.

There are two kinds of resources are supported right now: static images (both PNG and SVG) and image-based skins (or "classic skins" as it is referenced in this document). More details about each type are provided in the sections below.

### Image resource

Image resources are supposed to be some static elements of the skin, like background for example. To define a static image resource, it is enough to assign some resource ID to file path (relative to skin root), see example below.

```json
{
    "resources": {
        "image1": "some_image_file.png",
        "bg": "static/background.png",
        "logo": "cool_logo.svg"
    }
}
```

`image1`, `bg`, and `logo` in the example above are resource IDs. They can be any valid string.

Only 2 images formats are supported (at least recognized) right now: PNG and SVG. Please use lowercase extensions, this may be important.

Files can be placed into subfolders (as "background.png" in the example), all paths must be related to "skin root" - the folder where "skin.json" exists. Example above has the following structure:

```txt
example_skin
|- static
|  +- background.png
|- cool_logo.svg
|- skin.json
+- some_image_file.png
```

And as last note about images, few words about their size: do not care too much about it, you will be able to define exact size you want and how image should be scaled (in case of PNG) later (where the image is supposed to be used). A general recommendation: use twice more size than maximum you need, this will allow your PNG images to look nice (not blurry) on HighDPI (aka Retina) displays. Resolution is not important at all for SVG images, as they support lossless scaling.

### Classic skin

It is possible to define the whole image-based (aka "classic") skin as resource. All rules and restrictions for the [legacy format][legacy-format] are also applied here. This section will not provide any details about legacy skin format, it is focused only on syntax how to describe it this new "modern" skin format.

There are to possible ways to describe the skin: simplified and full-featured.

Simplified way assumes only file names with no additional geometry information as it was in classic legacy skin format used in previous clock. To define the skin in such way, only list of files should be provided:

```json
{
    "resources": {
        "skin1": {
            "0": "nice_skin/0.svg",
            "1": "nice_skin/1.svg",
            ...
        }
    }
}
```

Full-featured way assumes additional geometry information as it is described in [extended legacy format][legacy-format]. In this case dictionary should be provided instead of file name.

```json
{
    "resources": {
        "skin1": {
            "0": {
                "file": "nice_skin/0.svg",
                "x": -2.25,
                "y": -48.7,
                "w": 20.12,
                "h": 53.16,
                "ax": 19.9,
                "ay": 49.7
            },
            ...
        }
    }
}
```

"skin1" in the examples above is just a resource ID used to refer to this skin later.

The "file" key is required, the rest of the geometry-specific keys are optional (all of them are shown only for the sake if example).

For the full list of required and optional keys/files also geometry parameters explanation please refer to [extended legacy format][legacy-format] description.

It is recommended to place all skin-specific images into subfolder, just to do not mix images used for (primarily) time representation with any other images. But it is also completely fine to keep all of them at the same level in skin root folder.

## Custom fonts

It is possible to include custom fonts in skin and then later use them (just font family name, not a filename, like any other fonts available in the system) wherever they can be used, for example in [static text item](#static-item) or [classic skin item](#classic-item).

Custom fonts are defined as a list of paths to the corresponding font files. All paths must be relative. In the example below, font files are placed just in skin's root folder, but they also can be placed in any subfolder.

Please note that fonts definition is not a part of resources definition section, this is separate top-level section.

```json
{
  "fonts": [
    "DSEG7Classic-Regular.ttf",
    "DSEG14Classic-Regular.ttf"
  ]
}
```

Complete skin that uses custom fonts (and where the example above was taken from) is one of default skins included in the sources. Its definition can be found [here](https://github.com/Kolcha/DigitalClockNext/tree/master/res/skins/dseg).

True Type (.ttf files) and Open Type (.otf files) fonts should be supported on any platform, few more font formats may be supported on specific platforms (for example, on Linux even Mac-specific or web fonts can be used, but it doesn't work on Windows). Font collections (.ttc files) also should work.

> Note: application doesn't work with font files directly, it relies on fonts support in Qt library, which in turn relies on a lot of platform-specific stuff. So, that's why it may vary.

## Layout definition

Layout defines how skin will look, i.e. where all its elements will be placed. Layout consists of the set of layout items, some of them also can be layouts, so skin is described as tree-like hierarchical structure. All layout items have a common set of options, but each item (including layout itself) may also have its own unique options. Common options affect position or geometry in most cases, when item's unique options are mostly control appearance.

Each layout item is defined as JSON object, the example below shows the part of layout definition with all possible common options:

```json
{
  "layout": [
    {
      "type": "static",
      "pos": { "x": 20, "y": 50 },
      "is_separator": true,
      "rotate": 10,
      "scaleX": 1.0,
      "scaleY": 1.0,
      "resize": false,
      "effects": [],
      ...
    }
  ]
}
```

- `type` - item type, required, there are several supported types of layout items, their description and all possible options follows

- `pos` - item's position in parent layout coordinates, defined as (x, y) pair, see example above for details

  If the item is a child item of layout, it has no effect (as layout takes care about items positioning) and can be omitted, otherwise it should be specified.

  Every top-level item should have `pos` defined. If `pos` is not defined it defaults to (0,0).

- `is_separator` - just a marker to tell that the item should be considered as separator (aka "dots"), `false` by default

  If it is set to `true`, the item will flash if the corresponding option is enabled in app settings.

- `resize` - is item resize allowed, `false` by default, makes sense only if item is a part of layout

There are also few options which allow to define some item's transformation, they take effect only if `resize` is set to `false`.

- `rotate` - item's rotation in degrees, positive value means clockwise rotation
- `scaleX` - scaling coefficient in horizontal direction
- `scaleY` - scaling coefficient in horizontal direction
- `scale` - just a convenient option to set the same scaling coefficient in both directions

  If both per-direction and this convenient options are defined, per-direction options take precedence.

- `effects` - list of visual effects that should be applied to the item, see "[Effects definition](#effects-definition)" for details and examples

  This list may contain both in-place effect definitions (i.e. JSON objects) and strings which will refer to the corresponding effects defined in the [global "effects" section](#top-level-keys).

  Effects are applied in the order they defined, the same set of effects but in the different order may produce different results, so the order is important.

### Layout item

Layout item is a container which allows to organize and position inner items automatically. Only linear layouts are supported, so items can be arranged in vertical or horizontal direction using it.

```json
{
  "layout": [
    {
      "type": "layout",
      "vertical": false,
      "spacing": 4,
      "ignore_advance": false,
      "items": []
      ...
    }
  ]
}
```

The common `type` option must be set to `layout` to define the layout type of item.

Layout item has the following unique options:

- `vertical` - boolean value, `false` by default, if set to `true` layout will be vertical (layout is horizontal by default)

- `spacing` - additional spacing between items, 0 by default

  Spacing also can be negative, this allows to place characters closer to each other or even to achieve their intersection.

- `ignore_advance` - boolean value, `false` by default, if set to `true` layout will ignore the distance between items defined by the item itself (as a part of its geometry), and will place them just one-by-one preserving the `spacing`

  This may be especially useful to set it to `true` for vertical layouts when font is used. Many fancy fonts have too much vertical spacing (just to fit all the nicely drawn characters), but due to particular use case it may not be needed and look not so nice, so ignoring this parameter will decrease the spacing significantly and will produce more visually pleasant result.

- `items` - list of layout's items (the same as top-level `layout` key), other layout can be included into this list

  At least one item must be included in this list.

Additionally, items in the layout may have unique option recognized only by layout - item's alignment:

- `halign` - horizontal alignment: `left`/`center`/`right`
- `valign` - vertical alignment: `top`/`center`/`bottom`

Alignment is applied only in the opposite direction to layout's direction, i.e. item can be vertically aligned only in horizontal layout.

If no alignment specified, items are aligned to their baseline.

Any [common options](#layout-definition) (e.g. transformation) can be applied to layout.

### Static item

Static item can be used to define some static image or text. Depending on its content its definition varies, but in both cases `type` must be set to `static`.

Static image definition is very simple:

```json
{
  "layout": [
    {
      "type": "static",
      "resource": "img0",
      ...
    }
  ]
}
```

The only option that should be defined for the static image is `resource` - it should be set to any of resource IDs for images defined in the [`resources` section](#resources-definition). No further customization is possible for now, but will appear later.

Defining static text is much more complex rather than static image, and this has a lot of appearance customization options.

```json
{
  "layout": [
    {
      "type": "static",
      "text": "any text",
      "font": {
        "family": "Verdana",
        "size": 24,
        "bold": true,
        "italic": false
      },
      "vertical": false,
      "spacing": 2,
      "ignore_ax": false,
      "ignore_ay": true,
      "background": {
        "per_element": false,
        "stretch": true,
        "color": "#f0e040",
        "gradient": {
          ...
        },
        "pattern": "sample_pattern.png"
      },
      "texture": {
        "per_element": false,
        "stretch": true,
        "color": "#8040f0",
        "gradient": {
          ...
        },
        "pattern": "sample_pattern.png"
      },
      ...
    }
  ]
}
```

There are 3 groups of options: text item specific, geometry-related, and appearance customization.

Options specific to text item are:

- `text` - the value contains desired text, Unicode is fully supported (including emoji)
- `font` - describes the font to use, all of its parameters are self-descriptive

  All font parameters and `font` key itself are optional, the corresponding values from default application font will be used instead.

Geometry-related options are:

- `vertical` - display text in vertical direction if set to `true`, `false` by default
- `spacing` - additional spacing between characters, 0 by default, can be negative
- `ignore_ax` - do not use the distance between characters in horizontal direction defined by font, just place characters one-by-one according to their width

  This is `false` by default (i.e. distance defined by font is respected), but sometimes it can be useful to enable it if font rendering doesn't produce desired result.

  Additional spacing defined by `spacing` option is used in either case.

- `ignore_ay` - similar to `ignore_ax`, but in vertical direction

  In contrast to `ignore_ax`, it is `true` by default, this allows to avoid a lot of unnecessary vertical space for many "fancy" fonts. It is may be required to set it to `false` if multiline text is used.

Appearance customization options are only `background` and `texture`. Both options are optional: if `background` is not defined - item will not have background (have transparent background), if `texture` is not defined - default text color will be used. Both these options have the same definition as described below.

- `per_element` - apply customization per character instead of to the whole item (which actually layout under the hood)

- `stretch` - stretch "customization texture" instead of tile (textures are tiled by default)

  This is only applicable to patterns, for the rest of options it makes no sense. See below for more details.

- `color` - color to use for "texturing", string in HTML color format (actually any string supported by [`QColor`](https://doc.qt.io/qt-6/qcolor.html#fromString))
- `gradient` - gradient to use for "texturing", multiple definitions are possible, details are provided below
- `pattern` - image to be used as pattern for "texturing", just a file path relative to skin root

  If the image is smaller than destination customization area, it is tiled by default to fill all the area.

`color`, `gradient`, and `pattern` options are exclusive, only one of them should be specified. In the example above they are provided altogether just for completeness.

There are 3 types of gradients ([linear](https://doc.qt.io/qt-6/qlineargradient.html#details), [radial](https://doc.qt.io/qt-6/qradialgradient.html#details), and [conical](https://doc.qt.io/qt-6/qconicalgradient.html#details)) are supported, all of them are defined in slightly different way, but following the same pattern.

Gradient can be defined following the next pattern:

```json
{
  "type": "<gradient type>",
  ...
  "stops": [
    {
      "pos": 0.0,
      "color": "<first color>"
    },
    ...
    {
      "pos": 1.0,
      "color": "<last color>"
    }
  ],
  "spread": "<spread method>"
}
```

Omitted part (...) after the `type` key is type-specific parameters. Let's start with the options common for all gradients.

- `type` - gradient type, must be one of `linear`/`radial`/`conical`, lowercase string, unrecognized string will lead to invalid gradient

- `stops` - list of stop points in very simple format: position and color

  Any number of stops can be defined, but in general it is not recommended to use more than 5-6.
  Positions below zero or greater than one are clamped to the corresponding nearest values.

- `spread` - spread method, must be one of `pad`/`reflect`/`repeat`, lowercase string, defaults to `pad` if absent or not recognized

  The spread method only has effect for linear and radial gradients. See [Qt documentation](https://doc.qt.io/qt-6/qgradient.html#details) for more details.

In most cases, gradient-specific parameters are some coordinates, they are normalized in all cases, the coordinate range is in between 0 and 1, where (0, 0) means top left corner and (1, 1) means bottom right corner of the customization area. Coordinates are defined as simple JSON objects just with "x" and "y" variables: `{ "x": 25.3, "y": 27.1 }`, for example.

Linear gradient has the following specific options:

- `start` - defines gradient start point
- `stop` - defines gradient stop point

These points define "gradients direction": the same "x" coordinates lead to vertical linear gradient, the "y" - to horizontal, any other combination - to inclined. First of described colors is used at start point.

Radial gradient has the following specific options:

- `center` - defines gradient center point
- `focal` - defines gradient focal point

Conical gradient has the following specific options:

- `center` - defines gradient center point
- `angle` - defines gradient start angle

As general note, prefer to avoid conical gradients, they may affect performance significantly (some noticeable CPU load may appear).

Besides the options above, [common layout item options](#layout-definition) (e.g. transformation) can be also applied.

### Classic item

Classic item is the item which can use classic skin to display date/time. It is technically "superset" of static text item, so the most of the options (geometry and appearance options) are the same, so refer to the previous section for more information about them. This section is focused only on options specific to classic item.

```json
{
  "layout": [
    {
      "type": "classic",
      "resource": "skin0",
      "font": { ... },
      "format": "hh:mm a",
      "separators": ".",
      "base_height": 100,
      ...
    }
  ]
}
```

For the classic items, `type` key in the common layout options must be set to `classic`. Options common with the static text item are omitted in the example above.

Options for the classic item are:

- `resource` - resource ID of the classic skin previously defined in the resources section
- `font` - font to use instead of skin, definition is the same as for static text item

`resource` and `font` options are exclusive, in the example above both are provided just for completeness. If both are specified and have valid values, `font` takes precedence.

- `format` - [date/time format string](https://github.com/Kolcha/DigitalClockNext/wiki/Supported-date-time-formats)
- `separators` - [custom separators](https://github.com/Kolcha/DigitalClockNext/wiki/Custom-separator-characters) to use instead of ':', valid only for font-based skin
- `base_height` - something like font size, but just for image-based skins (when `resource` is specified), has no effect for font-based skins

The rest of geometry (spacing, for example) and appearance (background and texture, for example) customization options are the same as for [static text item](#static-item).

Please note, there is no skin structure validation (or only very basic validation) compared to the "legacy skins", so it is complete your responsibility to provide a valid set of images and correctly describe them in the [`resources` section](#resources-definition).

Any [common layout item options](#layout-definition) (e.g. transform) can be applied to the classic item.

### Placeholder item

The last but not least of supported layout item types is placeholder item. This item is a bit special, it was primarily created for some future usage, and for now maybe not so useful, but still can find some application.

The main its feature is ability to declare some fixed-size area and then align inner item (the content) inside it. If no explicit alignment is provided, baseline alignment is used (i.e. (0,0) of inner item will be placed to (0,0) of declared area). If inner item doesn't fit the area, it will be automatically scaled down (keeping aspect ratio) to fit the desired size.

This item must have `placeholder` as the `type` value.

```json
{
  "layout": [
    {
      "type": "placeholder",
      "rect": {
        "x": -2,
        "y": -9,
        "w": 10,
        "h": 27
      },
      "ax": 8,
      "ay": 10,
      "content": { ... },
      "halign": "center",
      "valign": "center",
      ...
    }
  ]
}
```

Placeholder item has the following options:

- `rect` - desired item geometry, its bounding rectangle, required

  Please note, this rectangle is not in absolute skin coordinates (i.e. defines its position in skin), it defines only item's geometry. Position in the skin can be explicitly defined by `pos` (one of the common layout item options) or just by putting this placeholder into layout item and letting it to calculate the position.

- `ax` - the distance to the next item, optional, defaults to width
- `ay` - the distance from the previous item to this one, optional, defaults to height

- `content` - inner item to be aligned, any supported layout item, required

  Another placeholder item is also a valid content.

- `halign` - horizontal alignment, `left`/`center`/`right`, optional
- `valign` - vertical alignment, `top`/`center`/`bottom`, optional

The rest of possible options are [common layout item options](#layout-definition) (like position or transform).

## Effects definition

There are only few simple effects are supported, but thanks to the engine that implements and uses them, combinations of these simple effects are very powerful. But unfortunately, some understanding of the internal logic is required to achieve "the most creative" results. This document doesn't tend to be "perfectly complete" and cover all the possible scenarios (as "the sky is only the limit"), it rather gives some basic clues about how things work and how to describe them, the experimentation is the key to success.

The sequence in which effects are applied to the item is important, as effects are chained, i.e. the output of one effect is passed to the input of the following. Understanding what effect does exactly may be required to achieve desired result.

Effects listed in the global "effects" section are shared effects, they can be used in multiple places just by referencing their IDs (more details are below). This is convenient when the same effect should be used in multiple places in the skin, but it also has technical benefits - objects representing effects are literally shared, what reduces the amount of required resources and have some other benefits. So, definition of common stuff in the global "effects" section is highly encouraged.

Global "effects" section is barely ID-effect dictionary, where ID is any valid JSON string (but let's limit it to only latin characters and no spaces) and effect definition is the one of objects described below (effect definition). These IDs can be used later in the "effects" list in [layout item definition](#layout-definition).

### Background effect

The background effect is the simplest one. It just adds some background to its input. Background can be solid color, gradient, or pattern. If image used as pattern is too small to cover all the item's rectangle, it is tiled. There is also an option to change this behavior and stretch the pattern instead.

This effect fills the area equal item's rectangle in the rendering surface, then draws its input (the result of the previous effect or item itself if no previous effect exists) above it.

Its definition is very simple:

```json
{
  "type": "background",
  "color": ...,
  "gradient": ...,
  "pattern": ...,
  "stretch": false
}
```

- `type` - type of the effect, must be `background`, required

- `color`, `gradient`, and `pattern` options are exclusive, only one of them should be provided, required

  If more than one is specified, which one will be used is undefined. The example above includes all of them just for completeness.

  Values definition is the same as specified in the "[Static item](#static-item)" section.

- `stretch` - boolean value that enables texture stretching instead of tiling, `false` by default, optional

  This parameter has no effect for `color` and `gradient`, only for `pattern`.

### Texturing effect

The texturing effect is the another one simple effect. It applies texture to its input. More strictly speaking, texturing is applied not to the "input", but to the area occupied by the item in the target rendering surface, so anything already painted in this area is also affected. This side effect can be avoided using special "[New surface effect](#new-surface-effect)". So, consider this peculiarity when defining the effects.

The definition of the texturing effect is the same as for [background effect](#background-effect), with the only difference - `type` must be set to `texture`:

```json
{
  "type": "texture",
  ...
}
```

Refer to the "[Background effect](#background-effect)" section for all possible parameters description.

### New surface effect

The new surface effect is a special effect, it doesn't produce any visual effect, but changes effects processing pipeline instead. It was primary designed for usage in conjunction with "[Texturing effect](#texturing-effect)", but may be useful in other cases.

What this effect does, it creates additional rendering surface, paints its input on it, and then copies rendering result to the primary rendering surface (where everything is painted). Such trick allows to avoid the problem mentioned in "[Texturing effect](#texturing-effect)" description just because the input of texturing effect is painted on this newly created completely empty surface and there is nothing else here what can be affected by the texturing process.

Definition of the new surface effect is extremely simple:

```json
{
  "type": "new_surface"
}
```

The only thing that must be defined for it is `type`, it must be set to `new_surface`. This special effect doesn't have any other additional parameters.

Sharing this effect has no practical benefits, so no need to define it the global "effects" section even it is used in many places, it can be freely defined in-place in per-item "effects" section (where the sequence of effects is defined). The example of this effect usage in conjunction with texturing effect is below:

```json
{
  "effects": [
    {
      "type": "texture",
      "color": "#8040f0"
    },
    {
      "type": "new_surface"
    }
  ]
}
```

The example above shows part of the [layout item definition](#layout-definition), anything except effects list is omitted. The sequence is important, also, for example, background effect may follow.

## Examples

There are 2 completely different examples provided.

The first one is simple, complete, and ready-to-use. It demonstrates how to create the skin which displays date under the time using 2 different fonts. No any image resources are required, so the skin consists only from just a config file. Feel free to copy it and try!

```json
{
  "name": "date/time example",
  "layout": [
    {
      "type": "layout",
      "vertical": true,
      "items": [
        {
          "type": "classic",
          "font": {
            "family": "Comic Sans MS",
            "size": 72
          },
          "format": "HH:mm:ss"
        },
        {
          "type": "classic",
          "font": {
            "family": "Arial",
            "italic": true
          },
          "resize": true,
          "format": "MMMM dd, dddd"
        }
      ]
    }
  ]
}
```

Another example is completely opposite: it is very complex, contains almost all possible options and skin elements, and it can't be just used as is (as no resources are provided). It is not supposed to look nice, it was created during and for development purposes, but now can be used as some kind of reference or cheatsheet, just because it gives a comprehensive overview of possibilities and how to use them.

```json
{
  "name": "test modern skin 2",
  "layout": [
    {
      "type": "layout",
      "items": [
        {
          "type": "layout",
          "vertical": true,
          "spacing": 12,
          "items": [
            {
              "type": "classic",
              "resource": "skin0",
              "background": {
                "color": "#000000"
              },
              "texture": {
                "pattern": "sample_pattern.png"
              },
              "scaleX": 0.8,
              "rotate": 15,
              "format": "HH:mm:ss"
            },
            {
              "type": "classic",
              "font": {
                "family": "DSEG14 Classic",
                "size": 24
              },
              "background": {
                "gradient": {}
              },
              "texture": {
                "gradient": {
                  "type": "linear",
                  "start": { "x": 0, "y": 0 },
                  "stop": { "x": 0, "y": 1 },
                  "stops": [
                    { "pos": 0.00, "color": "#aa0000" },
                    { "pos": 0.20, "color": "#0055ff" },
                    { "pos": 0.45, "color": "#00aa00" },
                    { "pos": 0.65, "color": "#ffff00" },
                    { "pos": 1.00, "color": "#aa0000" }
                  ]
                },
                "per_element": true
              },
              "resize": true,
              "rotate": 15,
              "format": "MMMM dd, yyyy"
            }
          ]
        }
      ]
    },
    {
      "type": "static",
      "resource": "img0",
      "scale": 0.5,
      "pos": { "x": 15, "y": 70 }
    },
    {
      "type": "static",
      "text": "🤯R😎",
      "font": {
        "size": 36
      },
      "rotate": 180,
      "pos": { "x": 400, "y": -70 }
    },
    {
      "type": "layout",
      "items": [
        {
          "type": "placeholder",
          "rect": { "x": 0, "y": 0, "w": 50, "h": 50 },
          "ax": 30,
          "ay": 40,
          "content": {
            "type": "static",
            "resource": "svg0"
          },
          "halign": "left",
          "valign": "top"
        },
        {
          "type": "placeholder",
          "rect": { "x": 0, "y": 0, "w": 50, "h": 50 },
          "ax": 30,
          "ay": 40,
          "content": {
            "type": "static",
            "resource": "svg1"
          },
          "halign": "right",
          "valign": "bottom"
        }
      ],
      "spacing": 2,
      "pos": { "x": 120, "y": 100 }
    }
  ],
  "resources": {
    "skin0": {
      "0": {
        "file": "iskin/0.svg",
        "y": -106.23,
        "ay": 103.27
      },
      "1": {
        "file": "iskin/1.svg",
        "y": -104.20,
        "ay": 103.27
      },
      "2": {
        "file": "iskin/2.svg",
        "y": -104.05,
        "ay": 103.27
      },
      "3": {
        "file": "iskin/3.svg",
        "y": -104.25,
        "w": 75.4926,
        "h": 104.905,
        "ay": 103.27
      },
      "4": {
        "file": "iskin/4.svg",
        "y": -103.74,
        "ay": 103.27
      },
      "5": {
        "file": "iskin/5.svg",
        "y": -110.84,
        "w": 76.6605,
        "h": 110.956,
        "ay": 103.27
      },
      "6": {
        "file": "iskin/6.svg",
        "y": -108.65,
        "w": 81.4133,
        "h": 110.269,
        "ay": 103.27
      },
      "7": {
        "file": "iskin/7.svg",
        "y": -106.14,
        "ay": 103.27
      },
      "8": {
        "file": "iskin/8.svg",
        "y": -104.33,
        "w": 70.2501,
        "h": 104.894,
        "ay": 103.27
      },
      "9": {
        "file": "iskin/9.svg",
        "y": -104.98,
        "ay": 103.27
      },
      "s1": {
        "file": "iskin/s1.svg",
        "y": -103.30,
        "ay": 103.27
      },
      "s2": {
        "file": "iskin/s2.svg",
        "y": -103.30,
        "ay": 103.27
      },
      "am": {
        "file": "iskin/am.svg",
        "x": -22.403,
        "y": -105.46,
        "ay": 103.27
      },
      "pm": {
        "file": "iskin/pm.svg",
        "x": -6.4068,
        "y": -48.392,
        "ay": 103.27
      }
    },
    "img0": "omg-128.png",
    "svg0": "1372317739_bubble-24.svg",
    "svg1": "1372595733_time-24.svg"
  }
}
```

Examples will be updated with format evolution. New examples for the particular features also may be added.

## Future improvements

This section describes some missing (for now) but initially planned features which at least should appear in the nearest future.

- any item customization

  Only skin and text items can be customized as so as they use classic skin under the hood, and it allows such customization, but any other items (for example, static ones) can't be customized, even this is supposed to be so.

- possibility to use any installed classic skins

  Any classic skin used in the modern skin for time (or date) representation must be defined in modern skin. From one side this is correct - skin should be self-contained and complete, but from other side, it is too inconvenient for users - all existing skin resources should be copied and redefined if they want just to use some existing skin for time for example, and another one for date. It is planned to add the possibility just to use the name of any existing (visible in skin list) skin without such copying and redefining the resources.

- user-defined overrides for some (but not all) skin options

  Modern skins are static, their configuration is written once and don't assume any tuning on run-time. This may be inconvenient for users - someone may find the skin they like but do not like, for example the color of specific elements. Providing the possibility to easily change such options on run-time (instead of editing skin's config file) will significantly improve user experience.

These features are just highlights, actually many more options are also planned, but they are less significant than listed above and mostly "expected extensions" for the current first iteration API. No significant API or format changes are expected even technically implementation of some features requires pretty heavy changes. Stay tuned!

[legacy-format]: https://github.com/Kolcha/DigitalClockNext/wiki/Extended-legacy-skin-format
