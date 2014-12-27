**PROJECT IS CURRENTLY UNDER HEAVY DEVELOPMENT, EXPECT LARGE STRUCTURAL CHANGES TO HAPPEN, USE AT YOUR OWN RISK**

Media App is designed to be placed as a subpackage in your Application's source directory. You can then use the exposed methods and classes to initialize the core, add windows, add widgets, etc.



**There are 3 levels of custom parameters:**

**AppAttributes.py** = Values common across all applications, loaded on a per project basis, curXpos, curYpos, root settings (see nuke) etc. Generally the should not need to be changed for a custom application, but nobody's going to stop you.

**AppSettings.py** = Settings that change on per application basis, graph functions, widgets, font availability, preferences window etc

**AppPrefs.py** = Settings that change on a per user basis, colors, fonts, line widths, etc. These settings will generally be exposed to the end user in your preferences window.



**Quick Start:**

To get started quickly, simply download the MediaApp Package folder into your application directory. Then copy the following files into your application directory:

    AppPrefs.py
    AppSettings.py
    ExampleScript.py
    MainWindow_defaultLayouts.ini
    MediaApp.ico
    run.py

Then run:

    python ExampleScript.py

See how it looks, and start editing the files you copied.



