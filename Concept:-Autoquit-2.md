This document will describe how Autoquit 2 development process should follow

# What is Autoquit?
Autoquit is an automation tool that supports user doing their automation works on the computer. Autoquit support recording user behaviour and then playback.

# Structures
## Module
Autoquit features are added by a set of modules, each module should contain its own logic to do the automation job. Basically, Autoquit will invoke module code and provide them with all needed input from the user. (See Autoquit.Standard)

Built module (as a dll set, including main dll and its references) should be compressed in a format called Alib (using Alib.Packaging tool, provided in the source code) to load in Autoquit (See ModuleManager)

