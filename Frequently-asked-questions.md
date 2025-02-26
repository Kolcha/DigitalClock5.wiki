- **"stay on top" doesn't work**

  This is "eternal problem" since ~2015, and this is not the problem only of my clock. This is what you have to live with as is. I already imported all hacks around it from the previous version and don't plan to invent/search the new ones, as this is not a way that should be, and it will not solve the problem in any case, just "hides" it.

  The reason behind in short - some other app in the system aggressively sets "window on top" flag, hence other apps lose it. As previous investigation (~2017) shown, most likely these "aggressive apps" are some modern JS-based monster apps (they often keep full screen invisible windows with "stay on top" flag enabled). But this is not the only source of the issue, as even without such apps it still may "drop down", but this is what happens for other apps too (try Winamp, for example), unfortunately...

  see https://github.com/Kolcha/DigitalClock5/issues/6#issuecomment-2369003050 for more details.
  
  Any issues regarding this will be closed as "won't fix". All the apps suffer from this.

- **unable to run the app, some DLLs are missing**

  You need to install ["Microsoft Visual C++ Redistributable"](https://aka.ms/vs/17/release/VC_redist.x64.exe). I have no plans to embed this common runtime installer into my installer, or even worse to do "silent download/install" of it.

  As many "oldschool" software, mine is written in C++ and built with standard Microsoft tools for that (Microsoft Visual Studio). Any software built with these tools will require common dependency from it (so-called "Microsoft Visual C++ Redistributable"). Required "Redistributable" version depends on Visual Studio version used for building the software (but nowadays only one "Redistributable" package exists, and it covers everything starting from Visual Studio 2015). Technically this "Redistributable" is just a set of .dll files with C and C++ runtime implementation, nothing more. My DigitalClock5 was built using Visual Studio 2022, so it requires corresponding runtime (set of .dll files) to run, it can be downloaded from official [MS website](https://visualstudio.microsoft.com/downloads/) under section "Other Tools, Frameworks, and Redistributables", or using [this direct link](https://aka.ms/vs/17/release/VC_redist.x64.exe) to required file from that website. These .dll files can be used by many applications, so this is a thing you should have installed in your system. Many applications (Firefox for example) package these .dll files together with application-specific files, what is wrong, but still works. Some other tricks to "remove" this common (and obvious) dependency also exist, but they are even worse.
