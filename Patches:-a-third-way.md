_Original text by ziproot_

There has been some discussion about pull requests vs plugins. However, there is still an issue that neither one addresses: What if you want to make changes to the game that aren't possible with a plugin and aren't supported by the developers? Well, there is a solution: patches.

Patch features and restrictions that are more like a plugin, based on ["Should I make a plug-in or a Pull Request?"](https://github.com/TheGiraffe3/Endless-Sky-Creators-Handbook/wiki/Should-I-make-a-plug%E2%80%90in-or-a-Pull-Request%3F) by Zitchas:
* Patches are not added to the game by default.
* You do not have to worry about existing lore or game balance.
* You do not have to convince others that your changes are good to use them.
* You can include NSFW content.
* Anyone can merge your patch to their local copy of the game as soon as they want, without having to wait for a release.
* You are free to distribute the patch through whatever medium you prefer, including GitHub, Discord, and email.

Other patch features and restrictions that are more like a plugin:
* You are responsible for managing your patch.

Patch features and restrictions that are more like a pull request:
* There are no technical limitations of patches like there are with plugins: patches can change any and all parts of the game.
* Patches are always licensed under the GNU General Public License (GPL) v3 or later for code and text, and may need to be be licensed as a specific version of CC BY-SA for remixed images and sounds, if the base images or sounds are licensed as such. Other images and sounds can be remixed and relicensed, for instance, images marked "public domain" or "CC0," and some can be relicensed but you must give credit to the original creator, e.g. those licensed "CC-BY."
* Due to this, you must be legally allowed to license all text and code content as GPL v3 or later, and applicable remixed images and sounds as the specific version of CC BY-SA used by the base images or sounds.
* There are no race conditions if two patches conflict. This is because conflicts must be addressed, and must be addressed manually. There will also much more often be conflicts with upstream, unlike with plugins, and you will have to continuously resolve patches. If you stop resolving merge conflicts, someone else will have to take over your patch, or your patch will lose compatibility with the latest version of the game.
* On the other hand, if there are conflicts with the base game, you are more likely to know. Patches can still "silently fail" if a function you reference is renamed or changes, for instance, but not as much.
* There is no way to tell what patches have been included in the game. Even if you include a "signature," that can still be removed with another patch.

You may notice that these features and restrictions are very similar to how "mods" or "plugins" work in most other video games. However, patches are even less restrictive than that, as they directly modify the code of the game. There is no "API" that the game looks at to e.g. resolve dependencies. This gives you a lot more freedom to change whatever you want, but also makes it much harder to keep your patch working and up to date. So, if you want to make changes to the game that developers are unlikely to approve for whatever reason, but you can't do so with a plugin, or doing so would be very tedious, make a patch.

To make a patch, clone the repository to your computer. Checkout a new branch, then make and commit the changes as your normally would. Then, instead of pushing to a GitHub fork and creating a pull request, use a git command to create a patch file of your branch, then distribute that as you would a plugin. The receiver, instead of copying it to their plugins folder, would merge it to a local copy of the game, then build the game from source and run that instead. More information on patches can be found at https://www.git-tower.com/help/guides/working-copy/patches/windows.

IMPORTANT: Patches can make any change to the code. This includes malicious changes. There are no checks to make sure that changes are safe. It is possible to read patch files to see what changes are made, but if you cannot or do not want to do so, make sure the person sending you the patch is trusted.