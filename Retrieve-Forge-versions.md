### Retrieve all available Forge versions for a specific Minecraft version

To do this, you have just to call the function `GetAvailableVersions()` in the `McForge` class.
This function takes one parameter : the Minecraft version targetted.

#### Code sample
```CSharp
List<String> versions = McForge.GetAvailableVersions("1.18.2");
```

This can throw two exceptions :
- When no available versions have been found : `VersionNotFoundException`
- When remote informations can't be gathered : `Exception`

### Retrieve latest available Forge versions for a specific Minecraft version

To do this, you have just to call the function `GetLatestVersion()` in the `McForge` class.
This function takes one parameter : the Minecraft version targetted.

#### Code sample
```CSharp
String latestVersion = McForge.GetAvailableVersions("1.16.2");
```

This can throw two exceptions :
- When no latest version has been found : `VersionNotFoundException`
- When remote informations can't be gathered : `Exception`