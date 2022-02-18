One of the central tenets of Pluggable Helpers, is to streamline the review process so that additional functionality can be made available to games and mods within a reasonable timeframe. Obviously, I want to provide developers the greatest degree of creative freedom, but without unduly sacrificing the security and integrity of games and mods that rely on this shared code-base.

All helper functions, classes, and modules will therefore be vetted for compliance with several core guidelines prior to being published. The goal is to limit any chance of an untrusted helper going rogue.

* **Helpers must be useful**  
A helper function must have some degree of utility, whether that be to complete a common task, to perform a difficult calculation, or to interface with the engine. And it must do exactly as the name suggests, without unanticipated side-effects. For example, a function called "math.subtract" that prints a random number will be rejected.

* **Helpers must be generic**  
Generally speaking, a helper function or class should be as generic as possible, such that it can adapted for many different purposes. For example, a function called "math.square" that squares a given number may be generic enough for inclusion. But, a function called "math.multiply" that returns the product of 5 x 4 would be rejected.

* **Helpers must be secure**  
It should go without saying that all helpers must respect the security and integrity of the target installation environment. Any attempt to defeat the Pluggable Helpers sandbox or to override the builtin security model of the Minetest engine (client or server) or to abuse the Pluggable Helpers infrastructure will be grounds for rejection.

* **Helpers must be open-source**  
In order to build an effective community-focused API for Minetest, it is essential that every helper be objectively compatible with the principles of FOSS. Any attempt to obfuscate or encrypt or copy-protect source code or to impose a copyright clause that otherwise inhibits free distribution and adaptation will be grounds for rejection.

* **Helpers must be concise**  
The goal of a helper function or class is to perform a small task and to do it in the most efficient and effective way possible. Embedding an entire game into a single function is obviously impractical. Note that this limitation does not apply to helper modules, which may be as sophisticated as the target application demands (see above).

There are obviously exceptions to every rule, and each helper will be considered on a case by case basis. More often than not, as long as there is a reasonable effort to adhere to the core guidelines outlined above, then approval is assured.

Also keep in mind that no single coding style is imposed on submissions (other than the aforementioned naming conventions). But, please try to ensure that your source code is easily readable so that it can be jointly maintained by the community.

The [Lua Code Guidelines](https://dev.minetest.net/Lua_code_style_guidelines) for Minetest are a good starting point. While not enforced in this project, they are strongly encouraged.