# Getting Started

* [Referencing API Docs](#referencing-api-docs)
* [The Interactive Shell](#the-interactive-shell)
* [Creating and Running Scripts](#creating-and-running-scripts)
* [Including Files](#including-files)
* [Helper Functions](#helper-functions)
* [Object Properties](#object-properties)

So you have [Ic9 installed](https://github.com/ic9/ic9/wiki/Installation) now. This article will go through some a few key points of Ic9 and some examples to get you on your feet.

### Referencing API Docs

You can always refer to the [API Documentation](http://rsv-code.github.io/ic9/js/index.html). If you are interested in developing Java code using Ic9 you can reference the [Ic9 Javadoc](http://rsv-code.github.io/ic9/java/index.html).


### The Interactive Shell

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

### Creating and Running Scripts

To create a new Ic9 script just use your favorite text editor. By convention Javascript files end in .js but this isn't required.

hello.js:
```
console.log('Hello Ic9!');
```

Running the script:
```
$ ic9 hello.js
Hello Ic9
```

If you're using *nix platform and created the symlink for ic9 in /usr/bin you can use the shebang (#!) line inside the script and given you have execute permissions on the file can run it like other programs/scripts.

hello.js:
```
#!/usr/bin/ic9
console.log('Hello Ic9!');
```

You can then run the script like this.
```
$ ./hello.js
Hello Ic9
```


### Including Files

Within Nashorn there exists a function called 'load' that can be used to load other Javascript files. This function is available in Ic9 like all Nashorn functionality. Ic9 defines another function to load scripts 'include'. Include works a little differently as it searches a few locations for the file. Here's an example.

```
include('io/file.js');
```

Assuming we are currently in the /home/myname/scripts directory, Ic9 will search the following directories in this order for the script.

1. /home/myname/scripts/io/file.js
2. /home/myname/scripts/.ipm/&lt;pkg-name&gt;/io/file.js
3. /&lt;IC9_HOME&gt;/stdjslib/io/file.js

First it simply looks in the current directory. Next it reads the installed.json file in the .ipm directory if it exists and looks in each package directory for the file. IPM is the Ic9 package manager and it installs packages within the .ipm directory. Lastly it searches the Ic9 install directory within the stdjslib directory. This is the standard library Javascript directory.

Finally if the file can't be found in any of those places an exception is thrown.


### Helper Functions

Ic9 comes with a small number of helper functions to make life easier. Use them if you like. They are defined in [jsenv.js](http://rsv-code.github.io/ic9/js/jsenv.js.html) file which is automatically included when Ic9 starts up. Here's an overview of some of them.

* isDef(): Checks to see if a variable is defined. Returns true for defined and false for not.
* setDef(): Checks to see if the provided variable is defined, if not it uses the second argument to define it.
* isObj(): Checks to see if the variable is an object.
* isArr(): Checks to see if the variable is an array.
* isFunct(): Checks to see if the variable is a function.
* isString(): Checks to see if the variable is a string.
* isNumber(): Checks to see if the variable is a number.
* isBool(): Checks to see if the variable is a boolean.
* startsWith(): Checks to see if a string starts with another string.
* contains(): Checks to see if a string contains another string.


### Object Properties

Ic9 defines a few properties that most objects should have.

* jstr(): Creates a JSON string representation of the object. This method by default uses pretty print for the result JSON string but can be set to false.
* contains(): Returns true if the object contains the provided property name.
* mixin(): Mixes in the provided object into the current object.
* length(): Returns an integer with the number of properties in the object.

```
IC9> var obj = { name: 'austin' };
// Converting the object to JSON with jstr().
IC9> console.log(obj.jstr());
{
	"name":"austin"
}
// Converting the object to JSON without pretty print with jstr(false).
IC9> console.log(obj.jstr(false));
{"name":"austin"}
```
