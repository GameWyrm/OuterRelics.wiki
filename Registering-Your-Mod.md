# Registering Your Mod

Unless you register your mod, Outer Relics will have no idea that your mod exists and initialize randomization with it. This does require some coding, but don't worry, it's very simple.

First, you'll need to create a copy of the Outer Relics API into your mod. [Download it from here.](https://github.com/GameWyrm/OuterRelics/blob/master/OuterRelics/IOuterRelicsAPI.cs) Open your mod's project in your favorite IDE and add the API file to your project. Change the namespace of the API to match the namespace in your main mod file (your ModBehavior).

Once you have the API, create a reference to the API in your main mod file.

```cs
private IOuterRelicsAPI outerRelicsAPI;
// Then go down to your Start() function
private void Start()
{
  //This creates a new instance of the API
  outerRelicsAPI = new();
}
```

Now, you need to register your mod's files. Don't worry, this is really easy. Go add this to your Start() function:

```cs
private void Start()
{
  //This creates a new instance of the API
  outerRelicsAPI = new();

  //This registers all the files in your mod
  outerRelicsAPI.RegisterMod(this);
}
```

And, that's it, that's all you need to do! The `RegisterMod` function adds all the placement files in your mod, but it requires a reference to your main mod file. You can easily pass it using the `this` keyword.

However, this also give you no control over which files will be active. If you want to only enable certain files, you can split them into pools and register them manually. The documentation on the API tells you how to register specific files, and you can check the [Real Solar System Support](https://github.com/GameWyrm/RealSolarSystemOuterRelics/tree/master) for examples.

# Important Info About The Save File
The placement files used in a run are saved to the file, and will be loaded even if they aren't registered. This is so that the file does not end up needing the files to be registered before the file is loaded. However, because of this, the Placement and Hint files *must* be placed in their default locations. Do not attempt to move these files, either manually or with custom code.

Once your files are registered, your mod is ready! Go test it in game by building your mod, starting up Outer Wilds, enabling addons in the Outer Relics config, and starting a new Outer Relics run.