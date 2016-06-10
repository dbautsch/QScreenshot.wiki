# Introduction #

During my work i faced a problem: i needed a tool, that would allow me to easily create screen capture and save it to file.
On my development machine, I had Linux Mint 17.3 with KDE preinstalled. It has KSnapshot utility program. It can create a screen capture (entire screen, active window and so on). It can save the capture to file. Plus it can upload it to the web.
Unluckily the last function has been not very well tested, and it is quite buggy. So in order to create screen capture and send it to my friend i had to do number of steps, which is unnecessary.

So i decided to create such program, that could create screenshot and save it to file plus it can upload the result to image hosting service like imageshack.us or postimg.org

![main-window](http://s33.postimg.org/yy21sy0wf/QScreen_Shoot_main_window.png)

This is the main window of the application.

![settings-window](http://s33.postimg.org/c9kwjqapr/QScreen_Shoot_settings_window.png)

It has already a simple settings dialog.

# Functionality #

My main goal for this project is to get a simple but powerful utility.
It would be nice to have:

* uploading images to popular hosting services like imageshack.us, postimg.org, tinypic.pl
* access to restricted area of the hosting services using login and password (http request)
* user friendly interface for saving the part of the screen to file (or web)
* multilingual interface
* binary builds for a range of popular operating systems (Windows Vista and newer, Ubuntu, BSD, maybe Mac)
* prepackaged installer for Microsoft Windows
* maybe in a future RPM and DEB packages

# Technology #

This program has been written using Qt from digia (https://www.qt.io/) and of course C++ language. I made a decision to choose it, because of it's flexibility and cross-platform ability.

# License #

This program is open source and it is released using MIT License (https://opensource.org/licenses/MIT). You are free to edit and recompile source code.