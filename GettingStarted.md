# Getting Started

So you have [Ic9 installed](https://github.com/ic9/ic9/wiki/Installation) now. This article will go through some a few key points of Ic9 and some examples to get you on your feet.

## What Objects and Functions Are Available?

You can always refer to the [API Documentation](http://rsv-code.github.io/ic9/js/index.html). If you are interested in developing Java code using Ic9 you can reference the [Ic9 Javadoc](http://rsv-code.github.io/ic9/java/index.html).


## The Interactive shell

The quickest way to try out Ic9 is to bring up the interactive shell. Simply type ic9 from the command line and it will open the shell.

![Screen shot starting interactive shell.](https://github.com/ic9/ic9/wiki/img/GettingStarted/StartingInteractiveShell.png)

When you start Ic9 shell a few objects are loaded automatically for you. One such
object is the 'sys' object. Run the following code to show all system information. Have a look at the [API docs for sys](http://rsv-code.github.io/ic9/js/sys.html) for all available functions.

```
IC9> sys.getSysInfo();
```

![Screen shot get system information.](https://github.com/ic9/ic9/wiki/img/GettingStarted/InteractiveGetSysInfo.png)
