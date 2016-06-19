# File Operations

Many of the common file and path operations are defined in the 'io/file.js' file. Include it like this.

```
include('io/file.js');
```

## Reading and Writing

The more common cases have to do with reading and writing files. Currently Ic9 provides 2 sets of read and write functions. One set is for reading and writing text files and the other is for reading and writing binary files.

```
// Read the contents of file myTextFile.txt into contents variable.
var contents = file.read('myTextFile.txt');

// Write the string in contents variable into file newTextFile.txt.
file.write('newTextFile.txt', contents);

// You can add the optional append flag as well to append to a file.
file.write('newTextFile.txt', contents, true);
```

The read and write binary functions use a java byte array as opposed to a string. That's the only major difference.

```
// Read the contents of myBinaryFile.bin into a byte array.
var buff = file.readBinary('myBinaryFile.bin');

// Write the contents of a byte array to newBinFile.bin.
file.writeBinary('newBinFile.bin', buff);

// Like write we can also append with the optional append argument.
file.writeBinary('newBinFile.bin', buff, true);
```

One thing to note about these functions. Read calls read the full file contents into memory. This is fine for most files but for VERY large files this may not be desired.


## Existence

```
if (file.exists('myFile')) {
  // Do something
}

if (file.exists('myFile') && file.isFile('myFile')) {
  // Exists and is a file.
}

if (file.exists('myDir') && file.isDir('myDir')) {
  // Exists and is a directory.
}
```

## Others

There are a number of other functions including cp, mkdir, unlink, mv, listDir, and rmdir. Check out the [API document here](http://rsv-code.github.io/ic9/js/file.html).


## Store/Retrieve Objects (Pickle)

Are you familiar with Pickle in Python? If not, no worries. Pickle just means serializing and deserializing objects. In Ic9 Javascript objects come with the jstr() method so any object can be converted to/from a JSON string. This functionality along with file.read() and file.write() make up the Picke functionality.

```
var myObj = { firstName: 'Tyler', lastName: 'Durden' };

// Store object.
file.write('myObj.json', myObj.jstr());

// Retrieve object. (Using standard JSON.parse() Javascript function.)
var myObj = JSON.parse(file.read('myObj.json'));
```
