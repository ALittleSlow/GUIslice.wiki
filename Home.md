Welcome to my GUIslice wiki!

You should visit [ImpulseAdventure's Wiki](https://github.com/ImpulseAdventure/GUIslice) first. These are just notes in addition to what's on there. I'm developing for Arduino on an Adafruit TFT display. 

# User Guide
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

## Debugging
Rule #1: Set DEBUG_ERR to 1 and check your serial output. A lot of common errors will get logged there. And as I make catchable mistakes that aren't logged there, I'm adding checks and logs.

In GUIslice_Config.h, what is the difference between DEBUG_ERR and the DBG_* definitions? DEBUG_ERR determines how the debug functions are defined. The DBG_* definitions determine what is logged.
### Development
If you add debug messages to the lib, surround them with an #ifdef DBG_\*\/#endif so users only get them if they want them. If you don't know which DBG_* to use, use DBG_LOG.
