# What is Autoquit.Core
Autoquit.Core is the main User Interface of Autoquit. Autoquit.Core provide the ability to load alib module and all localization files.

Autoquit.Core should also provide a set of class, which stand for UI component to let module developer write their own module by using those pre-defined UI set

## Pre-defined UI Set

Autoquit.Core pre-defined UI is the AutoquitControl class, this includes:

Index: Index of appearance on the UI

Name: Parameter Key Name (will explain later)

Autoquit Control Type: The appearance type of the control

![](https://i.imgur.com/TsRABzf.png)

## AutoquitFunction
AutoquitFunction is the core of an automation task. This interface stand for an individual task, for example: Left Click, Right Click, Keyboard Enter

AutoquitFunction should have a list of Pre-defined controls, which are mentioned above, to teach how Autoquit.Core should display it on the UI.
and the Execute() method, which will be invoked by autoquit when the task is executed

![For example: This function has 2 controls when it renders on the User Interface](https://i.imgur.com/mnMnUA4.png)

_For example: This function has 2 controls when it renders on the User Interface_

Execute will receive a mapset of user message, which follows this format: Paramater Key Name: Value of it

For example, if the Autoquit Function has a UI component as a checkbox, the name is "should-ignore". Then when the task is executed, the Execute() should receive a parameter like this:
{
    "should-ignore": true/false
}


In the mapset, it should also include other information, and is hard-coded in follow key name

"_hWnd": Contains the Id of target Window

"_wndRect": Contains the location and size of the target window.

To understand more, please see Autoquit.Foundation.

![This is how the Execute() function is handled](https://i.imgur.com/OZYR1eB.png)

_This is how the Execute() function is handled_