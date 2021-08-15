# C# member forwarding

This library simplifies complex reflection lines for when the coder can't reference a member of a type (or even the type itself).

This library requires [Harmony](https://github.com/pardeike/Harmony/releases) to work.

.NET version: 3.5

## Usage

To forward members, add the `MemberForward` attribute to either a method or a property.

Then at runtime, call either `MemberForwardControls.ForwardAll(string HarmonyID)` or `MemberForwardControls.ForwardTypes(string HarmonyID, params Type[] types)`

