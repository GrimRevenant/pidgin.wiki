_Documenting what I had to do to recompile for future reference._

As mentioned by [Pidgin FAQ](https://developer.pidgin.im/wiki/Scripting%20and%20Plugins#HowdoIcompileapluginUNIX-likeplatforms):
> * Some third-party plugins rely on our build infrastructure, and will compile using the same instructions as our non-default plugins. Plugin authors should provide this information, if applicable to their plugin(s), on their site. 

Required steps:
1. Download & extract Pidgin source
2. Install minimum build dependencies
> For Debian, this consists of: `pidgin-dev libpurple-dev libxml2-dev libxss-dev`
3. Copy `sluggish.c` into `pidgin/plugins` in the Pidgin source tree
4. From the root of the Pidgin source tree, run `./configure --disable-missing-dependencies`
5. From `pidgin/plugins`, run `make sluggish.so`
6. Copy `sluggish.so` into `~/.purple/plugins` (or wherever)