For now only the legacy skin format is supported, so [the old guide](https://sourceforge.net/p/digitalclock4/wiki/How%20to%20create%20skin/) can be used "as quick start guide" to create compatible skin. But this legacy format was significantly extended with new features, full description can be found [here](https://github.com/Kolcha/DigitalClockNext/blob/master/doc/extended_legacy_skin_format.md). Any recommendations given in the old guide are still relevant and can be applied to newer skins.

I would only add few general recommendations, and especially regarding "relaxed restrictions" usage:

- prefer SVG to PNG, use PNG only if your image contains too much small details which leads to heavy (in terms of file size or time of parsing/CPU load) SVG file or parsed improperly compared to your editor (many complex SVG files exported from Adobe Illustrator are known to be parsed improperly)
- prefer simple SVG, e.g. avoid transform and so on, and especially CSS and other "cool features", just a set of paths. they are parsed quickly and almost never incorrectly. references to other elements seems to be also lightweight
- prefer to avoid usage of mixed image types in one skin, regardless of it is fully supported, use only one type of images instead. this may cause some visual inconsistency as SVG images can be scaled "infinitely" without any distortion compared to PNG
- consider adding _'skin.ini'_ with `[info]` section containing only `name` key even it is not strictly required. here you can specify anything you want as skin name using whatever characters. skin folder better to name only with latin characters and without spaces
- use only lowercase characters in filenames (and extension), this may be vital in case-sensitive environments such as Linux
