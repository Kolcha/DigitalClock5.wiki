- **"stay on top" doesn't work**

  This is "eternal problem" since ~2015, and this is not the problem only of my clock. This is what you have to live with as is. I already imported all hacks around it from the previous version and don't plan to invent/search the new ones, as this is not a way that should be, and it will not solve the problem in any case, just "hides" it.

  The reason behind in short - some other app in the system aggressively sets "window on top" flag, hence other apps lose it. As previous investigation (~2017) shown, most likely these "aggressive apps" are some modern JS-based monster apps (they often keep full screen invisible windows with "stay on top" flag enabled). But this is not the only source of the issue, as even without such apps it still may "drop down", but this is what happens for other apps too (try Winamp, for example), unfortunately...

  see https://github.com/Kolcha/DigitalClock5/issues/6#issuecomment-2369003050 for more details.
  
  Any issues regarding this will be closed as "won't fix". All the apps suffer from this.
