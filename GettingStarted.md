# Getting Started

**Contents**
* [Referencing API Docs](##Referencing API Docs)
* [The Interactive shell](##The Interactive shell)
* [Creating and Running Scripts](##Creating and Running Scripts)

So you have [Ic9 installed](https://github.com/ic9/ic9/wiki/Installation) now. This article will go through some a few key points of Ic9 and some examples to get you on your feet.

## Referencing API Docs

You can always refer to the [API Documentation](http://rsv-code.github.io/ic9/js/index.html). If you are interested in developing Java code using Ic9 you can reference the [Ic9 Javadoc](http://rsv-code.github.io/ic9/java/index.html).


## The Interactive shell

The quickest way to try out Ic9 is to bring up the interactive shell. Simply type ic9 from the command line and it will open the shell.

**Note:** You'll only see the IC9> banner like in the screen shot if you use a *nix environment and have banner installed.

![Screen shot starting interactive shell.](https://github.com/ic9/ic9/wiki/img/GettingStarted/StartingInteractiveShell.png)

When you start Ic9 shell a few objects are loaded automatically for you. One such
object is the 'sys' object. Run the following code to show all system information. Have a look at the [API docs for sys](http://rsv-code.github.io/ic9/js/sys.html) for all available functions.

```
IC9> sys.getSysInfo();
```

![Screen shot get system information.](https://github.com/ic9/ic9/wiki/img/GettingStarted/InteractiveGetSysInfo.png)


The shell environmental variables are available within Ic9 as well. To view them in the shell simply type $ENV. All environmental variables are available as part of the $ENV objects and can be accessed like any other object.

![Screen shot View Environmental Variables](https://github.com/ic9/ic9/wiki/img/GettingStarted/EnvPrint.png)

```
// Get PATH
console.log('Path: ' + $ENV.PATH);
```

Printing to standard output can be achieved using print() or println() functions, or by using the console object.

```
IC9> print('test');
testIC9>
IC9> println('test');
test
IC9> console.log('test');
test
IC9> console.info('test');
[info] test
IC9> console.warn('test');
[warn] test
IC9> console.error('test');
[error] test
```

When running in shell mode, values returned from function calls or by simply evaluating a variable are printed to the console in a JSON string format. There is one caviat. If the object has functions defined the functions won't be part of the object itself but still printed below.

![Screen shot print sys object](https://github.com/ic9/ic9/wiki/img/GettingStarted/PrintSysObject.png)



Including Javascript files. The include function takes a string as the only argument with the relative path for the Javascript file to include. Below we load a standard library file uuid.js and after that we can use the object to generate IDs.

```
IC9> include ('common/uuid.js');
IC9> uuid.get();
ed1ed815-313c-4efb-a0e7-67b809d75bad
IC9>
```

If you're done and want to exit the shell simply run the exit() function or use the 'exit' shortcut command. Note, the 'exit' shortcut command is only available in the interactive shell.

```
IC9> exit();
// or
IC9> exit
```

## Creating and Running Scripts
