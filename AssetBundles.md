As of the Launch Sale Flashback update, Gorilla Tag now runs on Unity 2022.3.2f1 using the Universal Render Pipeline.
This means that any custom asset made for any update before this will not work right.

# Making a compatible project
You'll need to have an XR compatible URP project for your assets to look correct ingame.

Make a URP project for 2022.3.2f1 (which you can do with the template).

![image](https://github.com/lunakittyyy/GTModWiki/assets/17483712/55653c15-8c7a-4fae-a303-ac1b4ee01650)

After this, go to the Project Settings and install XR Plugin Management.

Select OpenXR in Plugin Providers and in Interaction Profiles add Oculus Touch and Valve Index.

Any assets you make should look correct ingame.

# Ripping AssetBundles for porting
Many times, we don't have the source Unity project or models for our AssetBundles so we can't just copy-paste our assets in. We can get at least somewhere with [AssetRipper](https://github.com/AssetRipper/AssetRipper)!

Open AssetRipper, click File, and Open.

![image](https://github.com/lunakittyyy/GTModWiki/assets/17483712/a81e6c8c-c6d2-4ca9-9012-82100140376f)

Find the bundle you wish to rip and Open it.

Now, click Export and Export All.

![image](https://github.com/lunakittyyy/GTModWiki/assets/17483712/f8beca70-c29d-412c-ba33-6bd5a6decdb3)

Select a folder you want to export the assets to and click Select Folder.

After a small wait, you will now have all the assets within that bundle on your computer that you can move into a URP + XR compatible, Unity 2022 project as described in "Make a compatible project".

![image](https://github.com/lunakittyyy/GTModWiki/assets/17483712/abe9c87e-ab6d-4aab-a72d-81a9f7478200)

Note that ripping will not be 1:1 from the source Unity project. You may have to fix stuff manually. 
