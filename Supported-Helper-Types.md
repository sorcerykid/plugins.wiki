There are three types of helpers available: functions, classes, and modules. Each is intended for a specific purpose:

**Helper Functions**

A helper function extends one of the builtin global libraries (or in certain cases, a non-standard library), whether it be "minetest", "string", "math", "table", etc. The earlier example of "math.square" would be considered a helper function since it extends the global "math" library. Once a helper function is required within any mod, then it will become available to all other mods that make use of that same library.

A helper function must be named in snake_case notation. Only lowercase letters, numerals, and underscores are permitted.

**Helper Classes**

A helper class is a class constructor that returns a new instance of an object with its own methods and properties. It is usually stateful in nature, and may even be derived from a base class. Helper classes are only made available to those mods that expressly include them.

A helper class must be named in CamelCase notation. Only letters and numerals are permitted.

This is an example of a helper class definition called "StaticSet", for easily working with immutable membership sets.

```
author = "sorcerykid"
version = "1.0"
license = "MIT"
depends = { }
imports = { }

return function ( list )
        local data = { }
        local self = { length = 0 }

        for i, v in ipairs( list ) do
                data[ v ] = true
        end

        self.length = #list
        self.exists = function ( elem )
                return data[ elem ] ~= nil
        end

        return self
end
```

Placing this code into a mod and running Minetest will print "Found basic_privs privilege!" to the console:

```
local StaticSet = plugins.include( "StaticSet" )

local privs = StaticSet { "shout", "interact", "basic_privs" }

if privs.exists( "kick" ) then
        print( "Found kick privilege!" )
elseif privs.exists( "basic_privs" ) then
        print( "Found basic_privs privilege!" )
end

```

**Helper Modules**

A helper module is a persistent class that is instantiated only once at server startup. It can serve a dual purpose of either being a barebones library for consolidating related functions or else a fully-fledged module that encapsulates its own public and private methods and properties. Helper modules are only made available to those mods that expressly include them.

A helper module must be named in snake_case notation, similar to that of Minetest mods. Only lowercase letters, numerals, and underscores are permitted.

Here is an example helper module called "debug_log" that provides several methods for posting messages to the Minetest debug log, including statistics of how many warnings and actions were posted.

```
author = "sorcerykid"
version = "1.0"
license = "MIT"
depends = { }
imports = { }
prototype = ""

return function ( this )
	local warning_count = 0
	local action_count = 0

	this.post_warning = function ( message )
		minetest.log( "warning", message )
		warning_count = warning_count + 1
	end
	this.post_action = function ( message )
		minetest.log( "action", message )
		action_count = action_count + 1
	end
	this.get_statistics = function ( )
		return { warning_count = warning_count, action_count = action_count }
	end
end
```

Placing this code into a mod and running Minetest will print "Total warnings: 2" to the console:

```
local logger = plugins.include( "debug_log" )

logger.post_warning( "You made a boo boo!" )
logger.post_action( "We're doing something now" ) 
logger.post_warning( "Oops, I did it again!" )

print( "Total warnings: " .. logger.get_statistics( ).warning_count )
```

In all three cases above, if the helper definition is not found within the local repository, then it will be downloaded and installed to the local repository on-the-fly. However, if it is no longer required nor included by any mod or listed within the dependency tree of another helper definition, then it will be uninstalled from the local repository automatically during server startup. No modification to depends.txt or mod.conf is necessary.