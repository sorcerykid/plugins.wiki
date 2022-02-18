Prior to submitting any helper for review, it is important to unit-test it first. This can be accomplished by creating a helper definition and manually installing it into the local repository. The "source" subdirectory within the plugins mod directory is the default location for the local repository, but this may be changed to a symbolic link if needed.

A helper definition must be a plain-text file with read and write permissions by the Minetest process. It is named exactly as the helper ID and consists of a Lua snippet in the following format:

```
author = "testuser"
version = "1.2"
license = "GPLv3"
depends = { "math.min", "math.max" }
imports = { min = "math.min", max = "math.max" }

return function ( v, v_min, v_max )
	return min( v_max, max( v_min, v ) )
end
```

Once this helper is ready for unit-testing, it can be saved into Development Test at `./devtest/mods/plugins/source/math.clamp` or, in the case of older Minetest versions, to `./minimal/mods/plugins/source/math.clamp`.

_Important: Be certain to require or include any test helpers in at least one mod (or else list them as dependencies) before launching Minetest, otherwise they will deleted from "source" subdirectory during startup._