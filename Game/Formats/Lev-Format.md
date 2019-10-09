A LEV file starts with a primary header

| Field              | Length | Description                                          |
|--------------------|--------|------------------------------------------------------|
| `headerSize`       | 4      | Header size. Should be `25`                          |
| `version`          | 4      | Version number (according to the wiki)               |
| `unknown1`         | 5      | Unknown (ould be zero then a number?)                |
| `obsoleteOffset    | 4      | Offset to obsolete data in the file. (Is this true?) |
| `unknown2`         | 4      | Unknown (could be a number?)                         |
| `navigationOffset` | 4      | Offset to navigation data                            |
| `unknown3`         | 5      | Unknown                                              |

And is followed by a map data header

| Field           | Length | Description               |
|-----------------|--------|---------------------------|
| `mapHeaderSize` | 1      | Map section's header size |
| `mapVersion`    | 4      | Map version               |
| `uniqueIdCount` | 8      | Number of unique IDs      |
| `width`         | 4      |                           |
| `height`        | 4      |                           |
| `alwaysTrue`    | 1      | Should be `1`             |

Then, some preliminary map data is given.

**I don't know what most of this is  yet, but I'll provide upstream descriptions**

| Field              | Length | Description                                                  |
|--------------------|--------|--------------------------------------------------------------|
| `heightmapPalette` | 33792  | A palette of themes for the heightmap                        |
| `soundVersion`     | 4      | Ambient sound version. 3 is global, and 0 is heightmap sound |
| `soundThemesCount` | 4      | Amount of sound themes                                       |
| `soundPalette`     | 33792  | A pallete of sound themes for the heightmap                  |
| `checksum`         | 4      | A checksum that is only used sometimes                       |

In addition to this is a list of sound theme names.

The list is `soundThemesCount - 1` in length, and contains

| Field        | Length       | Description          |
|--------------|--------------|----------------------|
| `nameLength` | 4            | The size of the name |
| `name`       | `nameLength` | A string name        |

The heightmap data follow this. Its a list of cells that is `(width + 1) * (height + 1)` in length, and contains

| Field                 | Length | Description                                                 |
|-----------------------|--------|-------------------------------------------------------------|
| `size`                | 4      | Cell size (should be the same for each cell)                |
| `version`             | 1      | Cell version                                                |
| `height`              | 4      | Cell height                                                 |
| `zero1`               | 1      | A byte equal to `0`                                         |
| `groundTheme`         | 3      | An array of 3 bytes specifying the ground theme             |
| `groundThemeStrength` | 2      | An array of 2 bytes specifying the ground theme strength    |
| `walkable`            | 1      | A boolean specifying if the hero can walk at this point     |
| `passover`            | 1      | A boolean specifying if the camera can pass over this point |
| `soundTheme`          | 1      | Sound theme (no further description given)                  |
| `zero2`               | 1      | A byte equal to `0`                                         |
| `shore`               | 1      | A boolean specifying if this is a shore point               |
| `unknown`             | 1      | Unknown                                                     |

A "sound map" follow this. Its a list of cells `width * height` in length, and contains

| Field                | Length | Description                                             |
|----------------------|--------|---------------------------------------------------------|
| `size`               | 4      | Size of the cell (should be the same for each cell)     |
| `version`            | 1      | Cell version                                            |
| `soundTheme`         | 3      | An array of 3 bytes specifying the sound theme          |
| `soundThemeStrength` | 2      | An array of 2 bytes specifying the sound theme strength |
| `soundIndex`         | 1      | An index specifying a sound palette item                |
