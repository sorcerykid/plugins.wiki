One of the primary reasons that I developed Pluggable Helpers was to resolve the very obvious potential for code duplication whenever the Minetest API is expanded. A good example of this situation was the introduction of `vector.dot` and `vector.cross` in Minetest 5.0.

Up until recently, any mods that needed these helper functions had no choice but to define them manually. Of course they are now both redundant. Thankfully, Pluggable Helpers provides for conflict resolution in this situation.

At startup, each required helper ID is checked against the global environment. If the method or class is already defined by the builtin Lua or Minetest API, then that function will be used. Otherwise, the corresponding helper definition will be downloaded from the remote repository. This provides a seamless means to backport newer API functions for legacy versions of Minetest.

Let's say that I wrote a fancy new mod that depends on `minetest.encode_base64`, yet I just realized that Minetest 0.4.14 does not support that API function even though that's among my target userbase. I could simply write a [Lua variant of the Base64 encoder](http://lua-users.org/wiki/BaseSixtyFour) and submit it as a helper method. Now it takes just one line of code to ensure my script will run properly regardless of the Minetest version.

```
plugins.require( "minetest.encode_base64' )

print( minetest.encode_base64( "Wow! This will even work in Minetest 0.4.14!" ) )
```