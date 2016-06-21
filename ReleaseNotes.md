# Release Notes

### 0.8.2
* Renamed loadJar and loadJarsInPath to includeJar and includeJarsInPath for consistency.
* In file object added support for mkdirs() and getParent().
* Bug fixes in Ldap and jStringify (jstr).
* Updated Ipm to support install files in package.

### 0.8.1
* The default object.toString() method has been replaced with object.jstr() to avoid
conflicts with the default Javascript toString() functions.
