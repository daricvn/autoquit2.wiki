This document will describe how Autoquit 2 development process should follow

# What is Autoquit?
Autoquit is an automation tool that supports user doing their automation works on the computer. Autoquit support recording user behaviour and then playback.

# Structures
## Module
Autoquit features are added by a set of modules, each module should contain its own logic to do the automation job. Basically, Autoquit will invoke module code and provide them with all needed input from the user. (See Autoquit.Standard)

Built module (as a dll set, including main dll and its references) should be compressed in a format called Alib (using Alib.Packaging tool, provided in the source code) to load in Autoquit (See ModuleManager)

# Git Branching
- Main Branch: master
- To work on: dev
- Sprint branch: canary

Whenever you implement a new branch, follow this naming rule: `<ticket number>-<branch description>`

Always leave a meaningful commit message, a summary of things you did in the commit

## Coding Principles
- Do follow SOLID principles
- Do add compiler rules on working on multi-platform code
- Do wrapping code consistently when using if-else clauses. I.E. 

```
if (condition) doSomething() else doNothing();
```

or 

```
if (condition)
{
   doSomething();
}
else
{
   doNothing();
}
```
- Do NOT use `public static fields`, use `public static Property` instead.

## Naming Rule
- Constant Variable: `ALL_CAPS`
- Private Fields: `_privateFields`
- Private Static Fields: `m_privateStaticFields`
- Public Fields: `camelCase`
- Classes/Methods/Functions/Properties: `PascalCase`
- Interface name: `INameOfInterface`
