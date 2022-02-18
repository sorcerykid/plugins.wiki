All helpers must adhere to the SemVer standard, with the first numeral designating a major release and the second numeral, a minor release. This makes it possible to automatically distinguish between version changes.

To require or include a specific version of a helper, simply suffix the ID with a slash and the version tag. For example if only version 1.0 of "math.square" is installed in the local repository and your mod requires version 1.1, then the latest version will be downloaded and installed from the remote repository. For this reason, helpers must always be backward compatible to avoid breakage, as only a single helper can be installed at one time.

For convenience, both of the API functions above allow for splitting the ID and version into a two element array. So all three of these examples are acceptable:

```
plugins.require( "math.square/1.1" )
plugins.require "math.square/1.1"
plugins.require { "math.square", "1.1" }
plugins.require( { "math.square", "1.1" } )
```