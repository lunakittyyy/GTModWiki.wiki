As of the Launch Sale Flashback, input is handled differently depending on platform. SteamVR uses native SteamVR input while Oculus uses XRNodes.

# ControllerInputPoller
If you **don't** need to use either the left stick entirely or the clicking on the right stick, you can just use ``ControllerInputPoller`` which should use the correct input system for you. Below are the input fields you can use from ``ControllerInputPoller``:

![image](https://github.com/lunakittyyy/GTModWiki/assets/17483712/14dbd912-7c82-4f38-a2a5-31a83424c359)

Here is an example on how to use this:

```
if (ControllerInputPoller.instance.rightControllerPrimaryButton)
{
    Debug.Log("Right controller primary button pressed");
}
```
# Extended Input
This is only needed if you have to use the left stick or the clicking on the right stick.
Because input is now different across platforms, you'll need to detect if you're using Steam in some way & adapt to it in your mod.

Here is a basic example on how to do that:

```
bool rightStickClick;
bool IsSteamVR = Traverse.Create(PlayFabAuthenticator.instance).Field("platform").GetValue().ToString().ToLower() == "steam";

if (IsSteamVR) { rightStickClick = SteamVR_Actions.gorillaTag_RightJoystickClick.GetState(SteamVR_Input_Sources.RightHand); }
else { ControllerInputPoller.instance.rightControllerDevice.TryGetFeatureValue(CommonUsages.primary2DAxisClick, out rightStickClick); }
```
Note that you have to define ``IsSteamVR`` at an appropriate time, i.e. with Utilla's initialization event. If you attempt to do this too early, the PlayFabAuthenticator instance will be null and it will not work.