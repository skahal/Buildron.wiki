# Mods

## ModSdk

The ModSdk is the development kit that allow developers build mods to Buildron.

### Download
You can download the latest ModSdk from our [releases page](https://github.com/skahal/buildron/releases).

### IMod
This is the interface that every mod should implements.

### Tags
There two special tags used on Buildron and mods: "Build" and "User". If you use them on your mod you should define the both as the first tags on your tag manager. The first should be "Build" and the second should be "User". This is necessary because Unity use the tags index on tag manager to search the game objects.


### Preferences
If you want expose some preferences to let Buildron's user select about your mod, you can use ModContext.Preferences property.
You can register a preferences with the RegisterPreferences methods. It's recommended that you register your mod preferences as first things on Initialize method.

You can read your preferences usen ReadValue method on same ModContext.Preferences property. In most of case you should only read preferences after the CIServerConnected event be raised.

