# Outer Relics API Documentation

## void RegisterMod(ModBehaviour modClass)
Registers your placement files and hints placed in the mod's specific PlacementInfo and Hints folder in your mod's root directory. If registering your mod's files in this way, you should run this in Start().

* modClass: Your mod's ModBehaviour

```cs
OuterRelicsAPI orAPI;

private void Start()
{
  orAPI = new();
  orAPI.RegisterMod(this);
}
```

## void UnregisterMod(ModBehaviour modClass)
Removes all your placement files and hints.

* modClass: Your mod's ModBehaviour

```cs
public void RemoveMyPlacements()
{
  // Only use "this" keyword if you are running this code within your main mod class
  orAPI.UnregisterMod(this);
}
```

## void RegisterBody(string internalName, string properName
Give a body a name. Use this if the internal name of your body (i.e. "WyrmsAmazingPlanet_Body") is different from the display name of the body. Note that body names are automatically separated into multiple words, and the "_Body" suffix is removed, so you generally only need to do this if you want to add special characters to the name, or if the display name is very different from the internal name.

* internalName: The internal name of the body you made (i.e. "CaveTwin_Body")
* properName: The proper name of the body you want to appear in hints

```cs
private void Start()
{
  // After registering your mod files...
  orAPI.RegisterBody("WyrmsAmazingPlanet_Body", "Wyrm's Amazing Planet");
}
```

## bool TryRegisterFile(ModBehaviour modClass, string fileName, bool isHint = false)
Registers a specific file. Must be placed within the PlacementInfo or Hints folder in your mod's root directory.

* modClass: Your mod's ModBehaviour
* fileName: Name of the file. You do not need to inclue the .json extension.
* isHint: If true, the file being registered is a hint file. If false, it is a placement info file.
* Returns: True if the file was successfully registered, false otherwise

```cs
public void RegisterMyFile(string file)
{
  bool success = TryRegisterFile(this, file, false);
  if (success) ModHelper.Console.Log("Successfully registered " + file);
}
```

## bool TryUnregisterFile(ModBehaviour modClass, string fileName, bool isHint = false)
Removes a specific placement or hint file from the registry.

* modClass: Your mod's ModBehaviour
* fileName: Name of the file. You do not need to include the .json extension.
* isHint: If true, the file being removed is a hint file
* Returns: True if the file was successfully unregistered, false otherwise

```cs
public void UnregisterMyFile
{
  bool success = TryUnregisterFile(this, file, true);
  if (success) ModHelper.Console.Log("Successfully unregistered " + file);
}
```

## bool TryRegisterFiles(ModBehaviour modClass, List<string> fileNames, bool isHint = false)

Registers a list of files. Must be placed within the PlacementInfo or Hints folder in your mod's root directory. To use `List`, you must import `System.Collections.Generic`.

* modClass: Your mod's ModBehaviour
* fileNames: Names of the files. You do not need to include the .json extension.
* isHint: If true, the files being registered are hints. If false, they are placement info files.
* Returns: True if the files were successfully registered, false otherwise

```cs
public void RegisterMyListOfFiles()
{
  List<string> myList = new List<string>
  {
    "WyrmsCoolPlanet_Body",
    "OtherCoolPlanet_Body"
  };
  TryRegisterFiles(this, myList);
}
```

## bool TryRegisterFiles(ModBehaviour modClass, string[] fileNames, bool isHint = false)

Registers an array of files. Must be placed within the PlacementInfo or Hints folder in your mod's root directory

* modClass: Your mod's ModBehaviour
* fileNames: Names of the files. You do not need to include the .json extension.
* isHint: If true, the files being registered are hints. If false, they are placement info files.
* Returns: True if the files were successfully registered, false otherwise

```cs
public void RegisterMyArrayOfFiles()
{
  string[] myList = new string
  {
    "WyrmsCoolPlanet_Body",
    "OtherCoolPlanet_Body"
  };
  TryRegisterFiles(this, myList);
}
```

## bool TryUnregisterFiles(ModBehaviour modClass, List<string> fileNames, bool isHint = false)

Unregisters a list of files. Must be placed within the PlacementInfo or Hints folder in your mod's root directory. To use `List`, you must import `System.Collections.Generic`.

* modClass: Your mod's ModBehaviour
* fileNames: Names of the files. You do not need to include the .json extension.
* isHint: If true, the files being unregistered are hints. If false, they are placement info files.
* Returns: True if the files were successfully unregistered, false otherwise

```cs
public void UnregisterMyListOfFiles()
{
  List<string> myList = new List<string>
  {
    "WyrmsCoolPlanet_Body",
    "OtherCoolPlanet_Body"
  };
  TryUnregisterFiles(this, myList);
}
```

## bool TryUnregisterFiles(ModBehaviour modClass, string[] fileNames, bool isHint = false)

Unregisters an array of files. Must be placed within the PlacementInfo or Hints folder in your mod's root directory

* modClass: Your mod's ModBehaviour
* fileNames: Names of the files. You do not need to include the .json extension.
* isHint: If true, the files being unregistered are hints. If false, they are placement info files.
* Returns: True if the files were successfully unregistered, false otherwise

```cs
public void UnregisterMyArrayOfFiles()
{
  string[] myList = new string
  {
    "WyrmsCoolPlanet_Body",
    "OtherCoolPlanet_Body"
  };
  TryUnregisterFiles(this, myList);
}
```

## UnityEvent PreRandomizeFilesEvent()

Called right before running randomization. This is your last chance to register files.

```cs
private void Start()
{
  // After doing all registration...
  orAPI.PreRandomizeFilesEvent().AddListener(MyCoolCallback);
}

private void MyCoolCallback()
{
  // Do something
}
```

## UnityEvent PostRandomizeFilesEvent()

Called right after running randomization. You could use this to check if randomization successfully occurred.

```cs
private void Start()
{
  // After doing all registration...
  orAPI.PostRandomizeFilesEvent().AddListener(MyOtherCoolCallback);
}

private void MyOtherCoolCallback()
{
  // Do something
}
```

# Placement File Format

The placement files (used for both item and hint placements) have no schema, so if you want to understand what each entry does, check it out here.

## modName
The unique name of the mod that this file is for.

## orVersion
The version of Outer Relics that the file was created in.

## modVersion
The version of the mod that this file is for.

## spawnLocations
A list of areas that spawn points can appear in

### system
The name of the system that this location is in. This is used for New Horizons to spawn items in custom systems.

### body
The internal name of the planet or celestial object that this location is on. Should be in the format of "MyPlanet_Body".

### LocationName
The name of the location. You need to type this in exactly when adding more spawn points to the location. Appears in hints.

### spawnPoints
A list of specific spawn points that items or hints can appear.

#### spawnPointName
The name of the spawn point. Appears in hints.

#### parent
The path from the body to the specific GameObject the item is connected to.

#### position
A simplified Vector3 struct, containing x, y, and z vectors. This is the local position of the item when it spawns, relative to its parent.

#### rotation
A simplified Vector3 struct, containing x, y, and z vectors. This is the local Euler angles of the item when it spawns, relative to its parent.

#### Logic
All of the conditions within the Logic must be true for an item to spawn in this location. At the moment, logic is only used to determine which planets an item can spawn based on the user's config. However, in the future more useful options will be added. Unless your addon is for vanilla planets, you should leave the logic blank.