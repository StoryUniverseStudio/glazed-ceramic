# Glazed ceramic: notes for AI agents

Shiny glazed ceramic for Blender and Cycles, for mugs, bowls and tiles. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Glazed ceramic.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['White glazed ceramic', 'Cream glazed ceramic', 'Navy glazed ceramic', 'Red glazed ceramic', 'Green glazed ceramic', 'Black glazed ceramic', 'Unglazed ceramic']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **White glazed ceramic**, **Cream glazed ceramic**, **Navy glazed ceramic**, **Red glazed ceramic**, **Green glazed ceramic**, **Black glazed ceramic**, **Unglazed ceramic**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `wear`, `grime`.

## Change it

The script is `glazed-ceramic/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
