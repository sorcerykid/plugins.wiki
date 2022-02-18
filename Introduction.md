Modularity is extremely important when it comes to maintaining large scale code-bases such as games and mods in Minetest. Helper functions serve this purpose. Yet so often they are re-implemented over-and-over again since nobody wants to rely on external dependencies in their mods and games. Eventually some helper functions may be integrated into the engine, but even that is often a lengthy review and approval process with its own share of obstacles and pitfalls.

This is where Pluggable Helpers comes into the picture.

> "The core philosophy of Pluggable Helpers is to empower the community to create an evolving game-development API through the use of a jointly maintained public repository of helper classes, methods, and libraries that can be downloaded and installed on-the-fly with no intervention required by the end-user."

Although the Pluggable Helpers mod has no dependencies in and of itself, it does need to perform occasional HTTPS requests. Therefore, it must be added to the list of `secure_http_mods` in minetest.conf.

_The remainder of this document pertains to mod and game developers only. End-users should never need to be concerned with these implementation details. The Pluggable Helpers mod is literally plug and play._
