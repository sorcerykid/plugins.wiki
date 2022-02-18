The following API functions should only ever be called at startup, otherwise they will raise an exception. Hence, they are best placed at the head of your script.

**plugins.include( id )**  
Returns a reference to the helper module or helper class with the given ID. If the module or class is not found within the local repository, then it will be asynchronously downloaded and installed via HTTPS.

Note that helper modules and helper classes are purposefully not added to the global environment. You should therefore store the result into a local variable. There is no penalty for including the same helper module or helper class in multiple Lua scripts. In fact, that is the correct way to use this API function.

```
-- Correct usage in init.lua:
local MyGreatClass = plugins.include( "MyGreatClass" )

-- Incorrect usage in init.lua:
MyGreatClass = plugins.include( "MyGreatClass" )
```

**plugins.require( id )**  
Returns a reference to the helper function or helper class with the given ID. If the function or class is not found within the local repository, then it will be asynchronously downloaded and installed via HTTPS.

As mentioned earlier, helper functions extend the builtin global libraries. Therefore, it is entirely acceptable to ignore the return value of this API function and reference the function globally. Both of the following examples produce the same result, yet the latter takes advantage of the localized reference for efficiency.

```
plugins.include( "math.square" )
print( math.square( 2 ) )

local square = plugins.include( "math.square" )
print( square( 2 ) )
```