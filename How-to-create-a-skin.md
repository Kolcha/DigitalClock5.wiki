There are 2 different types of skins exist: classic and modern. The classic one is slightly extended (so compatible) very simple format used in the previous clock version, the modern one is more complex but yet more flexible completely new skin format.

## Classic skin

The legacy skin format is fully supported, so [the old guide](https://sourceforge.net/p/digitalclock4/wiki/How%20to%20create%20skin/) can be used "as quick start guide" to create compatible skin. But this legacy format was significantly extended with new features, full description can be found [here](https://github.com/Kolcha/DigitalClockNext/wiki/Extended-legacy-skin-format). Any recommendations given in the old guide are still relevant and can be applied to newer skins.

I would only add few recommendations regarding "relaxed restrictions" usage:

- prefer to avoid usage of mixed image types in one skin, regardless of it is fully supported, use only one type of images instead. this may cause some visual inconsistency as SVG images can be scaled "infinitely" without any distortion compared to PNG
- consider adding _'skin.ini'_ with `[info]` section containing only `name` key even it is not strictly required. here you can specify anything you want as skin name using whatever characters. skin folder better to name only with latin characters and without spaces

## Modern skin

There is no such step-by-step guide for modern skin creation as it was for classic skin, and it is too problematic to create something like that just because of fully flexible skin structure. Refer to [this document](https://github.com/Kolcha/DigitalClockNext/wiki/Modern-skin) to find the information about the all possible options and some practical recommendations.

## General recommendations

As final words, I would like to add few general recommendations (relevant for both skin types):

- prefer SVG to PNG, use PNG only if your image contains too much small details which leads to heavy (in terms of file size or time of parsing/CPU load) SVG file or parsed improperly compared to your editor (many complex SVG files exported from Adobe Illustrator are known to be parsed improperly)
- prefer simple SVG, e.g. avoid transform and so on, and especially CSS and other "cool features", just a set of paths. they are parsed quickly and almost never incorrectly. references to other elements seems to be also lightweight
- use only lowercase characters in filenames (and extension), this may be vital in case-sensitive environments such as Linux
