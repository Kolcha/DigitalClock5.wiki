### Windows

<details>
  <summary>"stay on top" doesn't work (Windows-only)</summary>

  This is "eternal problem" since ~2015, and this is not the problem only of my clock. This is what you have to live with as is. I already imported all hacks around it from the previous version and don't plan to invent/search the new ones, as this is not the way that it should be, and it will not solve the problem in any case, just "hide" it (or slightly mitigate).

  The reason behind in short - some other app in the system aggressively sets "window on top" flag, hence other apps lose it.

  see [link 1](https://github.com/Kolcha/DigitalClock5/issues/6#issuecomment-2369003050), [link 2](https://github.com/Kolcha/DigitalClock5/issues/6#issuecomment-2406947554), and [link 3](https://github.com/Kolcha/DigitalClock5/issues/7#issuecomment-2369017999) for more details.

  Any issues regarding this will be closed as "won't fix". All the apps suffer from this.
</details>

<details>
  <summary>unable to run the app, some DLLs are missing</summary>

  You need to install ["Microsoft Visual C++ Redistributable"](https://aka.ms/vs/17/release/VC_redist.x64.exe). I have no plans to embed this common runtime installer into my installer, or even worse to do "silent download/install" of it.

  see [this comment](https://github.com/Kolcha/DigitalClock5/issues/22#issuecomment-2571534802) for more details.
</details>
