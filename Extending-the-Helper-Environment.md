For security reasons, helper functions are always executed within a restrictive environment. The Pluggable Helpers sandbox includes the builtin Lua functions shown below in addition to all of the core Lua and Minetest libraries (such as math, string, vector, io, etc.), and any dependencies.

* next
* pairs
* ipairs
* assert
* print
* error
* dofile
* loadfile
* loadstring
* getmetatable
* setmetatable
* pcall
* rawequal
* rawget
* rawset
* select
* tonumber
* tostring
* type
* unpack
* dump

It is possible to further customize this sandbox by using the following advanced API function:

**plugins.register_class( name, ref )**  
Adds the given library or class constructor to the helper environment, so that it is accessible to all helper functions. The "ref" parameter must be a table reference in the case of libraries or a function reference in the case of class constructors. The "name" parameter is the name or an alias by which to make the library or class constructor available within the helper environment. It need not be the original name, but it must adhere to the naming conventions previously described.

You should take great care to only add what is essential, rather than polluting the helper environment.