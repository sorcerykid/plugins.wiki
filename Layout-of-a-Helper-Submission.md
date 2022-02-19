A helper submission is a plain-text file describing the proposed helper. It is the precursor to a helper definition which is the Lua snippet that the Pluggable Helpers mod downloads and installs from the remote repository.

A valid helper submission consists of 5 fields and an anonymous function at the end of the file.

* Author - This is author's registered username on the Content DB
* License - This is a valid FOSS license as listed on the Content DB
* Version - This is the SemVer tag corresponding to the current release
* Depends - This is an optional list of helper functions or helper classes that must be installed prior to this helper being required or included
* Imports - This is an optional hash of helper functions that are to be imported into the helper's environment when it is required or included. The key is an alias by which to reference the associated helper function.
* Prototype - This is a special sixth field that is needed only in the case of helper modules. It allows for specifying a base class to be extended. It may be left blank, if no base class is necessary for the constructor.

This is an example skeleton of a helper submission:

```
License:
MIT

Version:
1.0

Depends:

Imports:

function ( )
end
```