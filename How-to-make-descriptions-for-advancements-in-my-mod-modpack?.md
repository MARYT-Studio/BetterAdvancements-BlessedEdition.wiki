# Make descriptions for advancements of any mod

**⚠️CAUTION**: Currently this mod is 1.12.2 only. So any contents below are based on the same Minecraft version.

## Steps

Only two:

1. Make dictionary JSON.
2. Localization.

## Make dictionary JSON

Simply use this tool script: https://github.com/MARYT-Studio/AdvancementExport

This script needs Python to run. [Get it from here](https://www.python.org/downloads/)

Then, get your `advancement` folder. If you are modding, it is located in your `src/main/resources/assets/<modid>` directory.

If you have the mod's JAR file, just extract it and get this from `assets` folder.

Put the tool script near the folder; now the directory should have the structure below:

```plain
-------- Some folder
   |
   |---- AdvancementExport.py
   |
   |---- advancements
```

Then run the script. It will propmt you to input this mod's `modid`. After that, you will see a JSON file, named after the `modid` you gave just now, is generated.

We call this JSON file the "dictionary JSON" for it keeps the mapping from advancements and criteria to their description texts as a dictionary.

It must be put into `assets\betteradvancements\dictionaries` directory or it will not be loaded.

### For mod dev

If you are modding, simply make this directory in your `src/main/resources/assets/`.

### For modpack dev

If you are making modpack, it is highly recommended to use [ResourceLoader](https://www.curseforge.com/minecraft/mc-mods/resource-loader).

It will load resources from `\resources` in your Minecraft instance folder. So all you need to have for loading BetterAdvancement description texts are:

```plain
-------- resources
   |
   |---- betteradvancements
      |
      |---- dictionaries
         |
         |---- <modid_1>.json
         |
         |---- <modid_2>.json
         |
         |---- <other_modid.json ...>
   |
   |---- <another folders ...>
```

## Localization

Before doing localization, let's see the dictionary JSON.

Every advancement with its every criterion is listed here. If anyone get lost, please open an issue and let me know.

Advancements with their criteria are arranged in a map. Things you need to localize is only in the *value* of this map.

These values may be in two possible formats:

- `<PartA>;<PartB>`: this is a text with template. `PartA` that before the semicolon is the template text. When you localize it, you should make it contain a `%s` placeholder, and it will eventually be replaced by `PartB`.

    For example, if you have these lines in your `.lang` file:

    ```lang
    mymod.template.inv_change.text=Get the %s to complete this
    mymod.final_item.name=Final Item!!!
    ```

    the criterion that has `mymod.template.inv_change.text;mymod.final_item.name` value in dictionary JSON will be displayed as `Get the Final Item!!! to complete this`
- `<any text without semicolon>`: this will be treated as translation key directly. Just localize it.

Definitely, you can freely customize the value as you like. If you dislike templates, simply replace the value as any other string without semicolon. Or, if you like your own template, put it into your JSON as `PartA`. 

*It's totally up to you.*

Besides, `.lang` files are not required to locate in `betteradvancements` directory. You may just put translations in the file you like (your own mod's lang file for example). *It's totally up to you, too.*

After these are done, you'll have a well-displayed advancement set for your players.
