# HOTW Character Catalog

This repository contains the downloadable characters for Hands on the Wheel (HOTW) for BeamNG.drive. Character assets are stored unpacked so you can inspect the files that the catalog installs.

## Submit a character

1. Fork this repository and create a branch in your fork.
2. Export your character against HOTW's shared full-body skeleton. Use an updated character as a reference. The deformation rig is `hotw-humanoid-v4`: 74 runtime nodes, with IDs `hotw_v4_0` through `hotw_v4_73`. Preserve that bind pose and use `skeletonProfile: "hotw-humanoid-v4"` and `boneCount: 74` in `fullbody.json`. Include matching mesh metadata, foot contacts, and material layout. Include assets you have permission to share and credit their original creators.
3. Create a folder under `characters/` using a unique ID of up to 40 characters. Use lowercase letters, numbers, hyphens, or underscores, and start with a letter or number. The ID `default` is reserved.
4. Add the files listed below. Set the ID, display name, and author in `character.json`.
5. From the repository root, run `python tools/update_catalog.py`. Review the generated `catalog.json`, then commit it together with the character folder and open a pull request against `characters`.

```json
{
  "id": "example-driver",
  "name": "Example Driver",
  "authors": ["Original Artist", "Another Artist"]
}
```

Use one item in `authors` for each creator (up to 10 names). The game and Hub join the names using the selected language. Existing characters with a single `author` string remain supported.

| File | Contents |
| --- | --- |
| `character.json` | ID, display name, and list of authors |
| `fullbody.xml` | Rigged Collada model exported for HOTW |
| `fullbody.json` | Mesh metadata used for in-game visibility |
| `feet.json` | Left and right foot contact points |
| `materials.json` | BeamNG materials owned by this character |
| `colors.json` | Optional recolor bindings. Use `[]` if the character has none |
| `thumbnail.png` | 1024 × 1024 portrait. Match the framing and background of the existing portraits |
| `textures/` and `pbr/` | PNG and DDS texture assets referenced by the character |

Material names and `mapTo` values must start with `hotw_character_<id>_`, replacing hyphens in the ID with underscores for the material name. Texture paths in the material and recolor files should point to `/hotw/characters/<id>/` and stay within that character's folder. Keep the model's Collada references local to the asset. The catalog accepts model, texture, and metadata files.

## Roughness and motion blur

For ordinary opaque PBR v1.5 surfaces, use `roughnessFactor: 0.9921568627450981` (`253 / 255`) in the visible stage of `materials.json`. HOTW uses that exact value to recognize the surface in BeamNG's material buffer. Set a constant roughness and remove any roughness map or roughness detail layer on that stage. Set the numeric value in the JSON if the material editor rounds its display.

```json
{
  "version": 1.5,
  "Stages": [
    {
      "baseColorMap": "/hotw/characters/example-driver/textures/suit.color.dds",
      "normalMap": "/hotw/characters/example-driver/textures/suit.normal.dds",
      "metallicFactor": 0,
      "roughnessFactor": 0.9921568627450981
    }
  ]
}
```

Keep the character's base color, normal, opacity, and other surface maps as appropriate. Opaque alpha cutouts can use the same value while retaining alpha testing. A translucent visor can keep its own roughness, with the opaque helmet and suit tagged separately. If a surface must stay polished or chrome, retain its authored roughness and note the material name in your pull request for review.

For classic v1 stages, set `specularPower: 8.004435665644374` and keep `diffuseMap` and `specular`. BeamNG converts that power to the same reserved roughness.

Check the character from the cockpit with motion blur enabled, especially during a turn. Include an in-game screenshot with your submission and note the graphics settings used for testing.

## How the catalog verifies downloads

Run the generator again whenever any asset changes. It reads each file as bytes and records its relative `path`, its exact byte count as `size`, and its SHA-256 checksum as `sha256`. The HOTW Hub checks the size and checksum before installing a character. The generator uses Python's standard library.

The generator also records `createdAt` and `updatedAt` for the Hub's **New** and **Updated** sorting options. These dates are maintained automatically. Rebuilding an unchanged character preserves its dates, while changing an asset advances `updatedAt`.

In the pull request, include an in-game screenshot, the source and redistribution terms for the model and textures, and any notes about the rig or materials. The catalog reads the manifest from `characters`, so the character becomes available after the pull request is merged.

## Character removal requests

If you own a character included in this catalog and would like it removed, please contact [1Matzh on the BeamNG.drive forum](https://www.beamng.com/members/1matzh.835029/).
