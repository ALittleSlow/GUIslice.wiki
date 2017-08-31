Welcome to my GUIslice wiki!

You should visit [ImpulseAdventure's Wiki](https://github.com/ImpulseAdventure/GUIslice) first. These are just notes in addition to what's on there. I'm developing for Arduino on an Adafruit TFT display. 

# User Guide
By user, I mean someone using GUIslice in their software.

## Screenshots
Yeah, screenshots of the different elements would be nice.
## Pages
There are a number of steps required in a sketch to create a page.
+ add the page to your enumerated list of pages
+ adjust MAX_PAGE
+ instantiate the page's Elem and ElemRef collections in the global scope
+ call gslc_PageAdd() in setup()
+ create the elements on the page

## Button callbacks
Not sure yet whether it's better to do actions within the callback, or to set a flag in the global workspace and check the flag in loop().

## Interrupting the flow of glow
Default glow behavior of a button is to glow it on TOUCH_DOWN and unglow it on TOUCH_OUT_UP. I would like to manually unglow it in my program. I.e. I would like to toggle the glow myself. How do I do it? 

Option 1. Call gslc_ElemSetGlow() in your TOUCH_OUT_UP callback function. This won't work because the GUI calls gslc_ElemSetGlow(bGlowing = false) immediately after your callback returns.

Option 2. Set a flag in the callback, and then in the main loop call ElemSetGlow() based on that flag before calling gslc_Update(). 

## Debugging
Rule #1: Set DEBUG_ERR to 1 and check your serial output. A lot of common errors will get logged there. And as I make catchable mistakes that aren't logged there, I'm adding checks and logs.

In GUIslice_Config.h, what is the difference between DEBUG_ERR and the DBG_* definitions? DEBUG_ERR determines how the debug functions are defined. The DBG_* definitions determine what is logged.
# Developer Guide
Here, developer means someone modifying the GUIslice library. 

## Debugging
If you add debug messages to the lib, surround them with an #ifdef DBG_\*\/#endif so users only get them if they want them. If you don't know which DBG_* to use, use DBG_LOG.
