<p align="center">
  <a href="https://limitlezz.tech"><img src="assets/banner.png" width="100%" alt="LIMITLEZZ. Limitless in life." /></a>
</p>

Live video software, handheld builds and a 1984 Porsche 944. From Mississauga, Ontario.

[limitlezz.tech](https://limitlezz.tech) · [Instagram](https://www.instagram.com/its_limitlezz/) · [YouTube](https://www.youtube.com/@Its_limitlezz) · [TikTok](https://www.tiktok.com/@itslimitlezz) · [Donate](https://paypal.me/CinetechDigital)

<details open>
<summary><b>Building</b></summary>
<br>

Project | What it does
--- | ---
[Relay Pro](https://github.com/ItsLimitlezz/Relay-Pro) | Stream to Twitch, YouTube, Kick and more at once, from your own server
[CTD OBS](https://github.com/ItsLimitlezz/ctd-obs) | OBS Studio fork with a vertical canvas, failover and SRT cameras built in
[PulseDeck](https://github.com/ItsLimitlezz/PulseDeck) | Club visuals for the Mac that follow whatever is playing
[T3 Code for handhelds](https://github.com/ItsLimitlezz/t3code-Game) | Run your coding agents from a ROG Ally or a Steam Deck, controller only
[LimitlezzOS](https://github.com/ItsLimitlezz/LimitlezzOS) | Pocket radio messenger: Meshtastic and MeshCore in one inbox
[944 Hub](https://github.com/ItsLimitlezz/944-Hub) | Open repair manual for the Porsche 944
</details>

<details open>
<summary><b>Fixing other people's projects</b></summary>
<br>

Project | Merged
--- | ---
[pyenv](https://github.com/pyenv/pyenv) <br> ![stars](https://img.shields.io/github/stars/pyenv/pyenv?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | New versions of every kind of Python get found, checked and proposed automatically ([#3758](https://github.com/pyenv/pyenv/pull/3758)), MicroPython ([#3754](https://github.com/pyenv/pyenv/pull/3754)) and Jython ([#3757](https://github.com/pyenv/pyenv/pull/3757)) included. Downloads work on Alpine Linux ([#3767](https://github.com/pyenv/pyenv/pull/3767)), and the one-line installer says when it couldn't download anything ([#2](https://github.com/pyenv/pyenv-run.github.io/pull/2))
[calibre](https://github.com/kovidgoyal/calibre) <br> ![stars](https://img.shields.io/github/stars/kovidgoyal/calibre?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | The e-book program. Books with very long pages keep every word when they are converted ([#3621](https://github.com/kovidgoyal/calibre/pull/3621)), and a page that is one huge table no longer stops the conversion ([#3622](https://github.com/kovidgoyal/calibre/pull/3622))
[Glances](https://github.com/nicolargo/glances) <br> ![stars](https://img.shields.io/github/stars/nicolargo/glances?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | Shows what a computer is busy with. On a Linux server with many kernel threads, reading the process list takes a third less processor time, and only a sixth when they are hidden ([#4014](https://github.com/nicolargo/glances/pull/4014)). On every Linux computer it takes about a sixth less again ([#4028](https://github.com/nicolargo/glances/pull/4028)). One changed line turned the checks of the whole project green again ([#4027](https://github.com/nicolargo/glances/pull/4027))
[pipenv](https://github.com/pypa/pipenv) <br> ![stars](https://img.shields.io/github/stars/pypa/pipenv?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | Commands like `pipenv run` start in about a fifth less time ([#7034](https://github.com/pypa/pipenv/pull/7034)). With `PIPENV_PYTHON` set, they no longer delete your environment and everything installed in it ([#7043](https://github.com/pypa/pipenv/pull/7043)), and neither does `--python python3` ([#7056](https://github.com/pypa/pipenv/pull/7056)). `pipenv audit` no longer crashes on build servers, where nobody can answer its question ([#7039](https://github.com/pypa/pipenv/pull/7039)), and the help texts no longer leave out words in square brackets ([#7038](https://github.com/pypa/pipenv/pull/7038)). `WORKON_HOME` can contain variables like `$HOME` again ([#7033](https://github.com/pypa/pipenv/pull/7033)), and the cache folder can be a path like `~/cache` ([#7040](https://github.com/pypa/pipenv/pull/7040)). If an old environment can't be deleted, pipenv says so once instead of trying it almost 1,000 times ([#7052](https://github.com/pypa/pipenv/pull/7052)), and scripts notice when `pipenv remove` fails ([#7054](https://github.com/pypa/pipenv/pull/7054)). On Windows, `pipenv install` no longer fails when the folder or your user name has letters like Ł or 日, and VS Code can tell which project the environment belongs to ([#7030](https://github.com/pypa/pipenv/pull/7030))
[Kivy](https://github.com/kivy/kivy) <br> ![stars](https://img.shields.io/github/stars/kivy/kivy?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | Apps for phones and computers in Python. Every app reads layout files when it starts, and that takes 40% less time now, for long ones half ([#9717](https://github.com/kivy/kivy/pull/9717)). When an animated WebP picture stands still, the log says why and how to make it play ([#9716](https://github.com/kivy/kivy/pull/9716)). When the graphics have to start over, as can happen on phones, animated pictures come back with all their frames, and no longer stop the app ([#9723](https://github.com/kivy/kivy/pull/9723))
[NiceGUI](https://github.com/zauberzeug/nicegui) <br> ![stars](https://img.shields.io/github/stars/zauberzeug/nicegui?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | Web apps in pure Python: what a visitor typed no longer jumps back when someone else opens the page, and linking 2,000 labels to one switch takes 0.16 s instead of 4.5 s ([#6687](https://github.com/zauberzeug/nicegui/pull/6687)). Changing 4,000 saved entries takes 0.06 s instead of 12 s ([#6695](https://github.com/zauberzeug/nicegui/pull/6695))
[fpdf2](https://github.com/py-pdf/fpdf2) <br> ![stars](https://img.shields.io/github/stars/py-pdf/fpdf2?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | PDF files from Python. Turning a long web page into a PDF no longer gets slower with every paragraph: 4,000 of them take 2.2 s instead of 32 s ([#2338](https://github.com/py-pdf/fpdf2/pull/2338))
[MVT](https://github.com/mvt-project/mvt) <br> ![stars](https://img.shields.io/github/stars/mvt-project/mvt?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | Amnesty's tool for finding spyware on phones: an abandoned library replaced with its maintained successor ([#1037](https://github.com/mvt-project/mvt/pull/1037)). On Windows it reads every list of spyware traces you give it ([#1059](https://github.com/mvt-project/mvt/pull/1059)) and no longer misses names in other alphabets ([#1061](https://github.com/mvt-project/mvt/pull/1061))
[KivyMD](https://github.com/kivymd/KivyMD) <br> ![stars](https://img.shields.io/github/stars/kivymd/KivyMD?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | Buttons and lists build about a third faster and need far less memory ([#1933](https://github.com/kivymd/KivyMD/pull/1933)), mouse moves over long lists cost a fifth ([#1934](https://github.com/kivymd/KivyMD/pull/1934)). Rich tooltips ([#1937](https://github.com/kivymd/KivyMD/pull/1937)), pull to refresh ([#1940](https://github.com/kivymd/KivyMD/pull/1940)), iOS tab bars ([#1938](https://github.com/kivymd/KivyMD/pull/1938)) and wide action buttons with their own colour ([#1947](https://github.com/kivymd/KivyMD/pull/1947)) no longer stop the app, apps packed with PyInstaller start again ([#1931](https://github.com/kivymd/KivyMD/pull/1931)), and apps can have their own `BaseScreen` ([#1941](https://github.com/kivymd/KivyMD/pull/1941)). Sliders end where the finger is lifted ([#1936](https://github.com/kivymd/KivyMD/pull/1936)), can have many steps ([#1950](https://github.com/kivymd/KivyMD/pull/1950)), and their handle is active only while the mouse is on it ([#1957](https://github.com/kivymd/KivyMD/pull/1957)). Tooltips no longer get stuck, with a mouse ([#1939](https://github.com/kivymd/KivyMD/pull/1939)) or on a phone ([#1949](https://github.com/kivymd/KivyMD/pull/1949)), and stay when the mouse comes back ([#1955](https://github.com/kivymd/KivyMD/pull/1955)), wide action buttons keep up with quick taps ([#1948](https://github.com/kivymd/KivyMD/pull/1948)), and shadows follow round corners ([#1943](https://github.com/kivymd/KivyMD/pull/1943)). Active tabs ([#1952](https://github.com/kivymd/KivyMD/pull/1952)), disabled widgets ([#1953](https://github.com/kivymd/KivyMD/pull/1953)), app bars over a picture ([#1954](https://github.com/kivymd/KivyMD/pull/1954)) and navigation rails ([#1956](https://github.com/kivymd/KivyMD/pull/1956)) get the right colours when an app switches to the dark theme, and badges stay round ([#1951](https://github.com/kivymd/KivyMD/pull/1951)). A navigation rail shows its active item from the start ([#1958](https://github.com/kivymd/KivyMD/pull/1958)) and keeps it when you tap it again ([#1960](https://github.com/kivymd/KivyMD/pull/1960)), and its items no longer end up above the window or on top of its button ([#1959](https://github.com/kivymd/KivyMD/pull/1959)). Works without the Cairo graphics library ([#1929](https://github.com/kivymd/KivyMD/pull/1929)), `uv` installs all of its files ([#1932](https://github.com/kivymd/KivyMD/pull/1932)), repairs in tables ([#1926](https://github.com/kivymd/KivyMD/pull/1926)), the file manager ([#1927](https://github.com/kivymd/KivyMD/pull/1927)), the time picker ([#1928](https://github.com/kivymd/KivyMD/pull/1928)), expansion panels ([#1935](https://github.com/kivymd/KivyMD/pull/1935)) and picture shapes ([#1925](https://github.com/kivymd/KivyMD/pull/1925)). 49 examples in its documentation that stopped with an error now start ([#1945](https://github.com/kivymd/KivyMD/pull/1945)). Its tests pass on Linux and Mac again ([#1924](https://github.com/kivymd/KivyMD/pull/1924), [#1946](https://github.com/kivymd/KivyMD/pull/1946)), and the ones that silently checked nothing do their job now ([#1944](https://github.com/kivymd/KivyMD/pull/1944))
[Pygments](https://github.com/pygments/pygments) <br> ![stars](https://img.shields.io/github/stars/pygments/pygments?style=flat-square&label=stars&color=39E7FF&labelColor=0B0C0E) | Code highlighting for Sphinx, Jupyter and pip: four slowdowns caught and fixed before they shipped: in every start ([#3730](https://github.com/pygments/pygments/pull/3730)), in coloured terminal text ([#3732](https://github.com/pygments/pygments/pull/3732)), in highlighters that others build on top, like IPython's ([#3735](https://github.com/pygments/pygments/pull/3735)), and in the new rules for JavaScript, Rust, Kotlin and VB.net ([#3754](https://github.com/pygments/pygments/pull/3754)). TypeScript is ready in a quarter less time, Julia seven times as fast ([#3736](https://github.com/pygments/pygments/pull/3736)), and 22 more no longer get stuck on long runs of the same character ([#3808](https://github.com/pygments/pygments/commit/20e21e72a7e6abf811b8ddeeb15e3130ef7bdc6d)). In 34,000 real Ruby files, 105,000 more words get the right colour ([#3792](https://github.com/pygments/pygments/pull/3792), [#3797](https://github.com/pygments/pygments/pull/3797))
[findpython](https://github.com/frostming/findpython) <br> [pythonfinder](https://github.com/sarugaku/pythonfinder) | They find your Pythons for PDM and Poetry, and for pipenv. On Windows they no longer hang when several programs search at the same time ([#48](https://github.com/frostming/findpython/pull/48), [#170](https://github.com/sarugaku/pythonfinder/pull/170)), and findpython no longer crashes on a file it can't read ([#49](https://github.com/frostming/findpython/pull/49))
[materialshapes-python](https://github.com/T-Dynamos/materialshapes-python) | Two new ways to draw the shapes, picked automatically ([#2](https://github.com/T-Dynamos/materialshapes-python/pull/2), [#3](https://github.com/T-Dynamos/materialshapes-python/pull/3)). Animations draw up to 4 times faster and no longer jump back to an old shape ([#4](https://github.com/T-Dynamos/materialshapes-python/pull/4)), shapes are built only when they're used ([#5](https://github.com/T-Dynamos/materialshapes-python/pull/5)) and prepared twice as fast ([#6](https://github.com/T-Dynamos/materialshapes-python/pull/6))
[materialyoucolor-python](https://github.com/T-Dynamos/materialyoucolor-python) | Themes build up to 17 times faster ([#34](https://github.com/T-Dynamos/materialyoucolor-python/pull/34)), switching them 2 to 3 times faster again ([#35](https://github.com/T-Dynamos/materialyoucolor-python/pull/35)), packages for Android and ARM Linux ([#33](https://github.com/T-Dynamos/materialyoucolor-python/pull/33)), colours match Google's ([#32](https://github.com/T-Dynamos/materialyoucolor-python/pull/32))
</details>

<details open>
<summary><b>Donate</b></summary>
<br>

If something here helped you, you can send a donation:

[![Donate with PayPal](https://img.shields.io/badge/PayPal-Donate-39E7FF?style=for-the-badge&labelColor=0B0C0E&logo=paypal&logoColor=white)](https://paypal.me/CinetechDigital)

From Canada, an e-Transfer to `info@cinetech.digital` works too. Both go to CineTech Digital, my software brand.
</details>

<details open>
<summary><b>My setup</b></summary>
<br>

<img src="assets/setup.jpg" width="100%" alt="Two rack servers stacked on a cyan stand with an open MacBook Pro on top, and a white ROG Ally next to them" />

**IBM System x3650 M4** <br> `2× Xeon E5-2690 (16C/32T)` · `2U`

**Dell PowerEdge R730xd** <br> `the new one` · `24× 2.5" bays` · `2U`

**MacBook Pro** <br> `M2 Pro`

**ROG Ally** <br> `Ryzen Z1 Extreme` · `16 GB RAM` · `512 GB` · `7" 1080p 120 Hz`

<sub>The picture is a 3D render. The screens are real: PulseDeck on the Mac, T3 Code on the Ally.</sub>
</details>
