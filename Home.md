Welcome to the GTModWiki! Look on the right for the instructions. Currently it is focused on migrating to Unity 2022.

# What is different?

* Gorilla Tag is now on Unity 2022.
  * You can now use shader graphs for your custom assets
  * AssetBundles built for Unity 2019 will no longer function correctly. This includes custom cosmetics that are not necessarily part of their original mods
* The Rendering Pipeline is now URP instead of the built-in RP
* Input is now dependent on platform
  * You may need to adapt to platform when getting input in some circumstances
  * The Trigger and Grip always invoke a haptic on Steam. This is likely unfixable as it is a part of the SteamVR input system
  * Oculus uses XRNodes
## What does that mean for players?
* Old mods with custom assets or custom cosmetics will only display in a single eye
* Inputs on mods may be broken on Steam depending on implementation 