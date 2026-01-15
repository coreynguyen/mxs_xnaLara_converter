# XNALara/XPS Converter for 3ds Max

![Script Preview](preview.png)

**Version:** v1.41 (2021.01.19)  

## Description

This MaxScript provides a robust pipeline for importing and exporting models between XNALara/XPS and Autodesk 3ds Max. It is designed to preserve rigging, skin weights, UVs, and material render groups, making it an essential tool for character modding and porting.

## Features

### General
* **Version Support:** Compatible with older versions (2011+) up to modern releases (includes patches for 3ds Max 2021+).
* **Virus Check:** Includes a safety check for the "AutodeskLicSerStuckCleanBeta" script controller virus.
* **Scale Controls:** Adjustable input/output scaling (Metric/Imperial).

### Import Functionality
* **Supported Formats:** * `.mesh` (Binary)
    * `.xps` (XNA Posing Studio)
    * `.ascii` (Text)
    * `.pose` (Pose files)
* **Rigging:** Full support for skin weights and bone hierarchies.
* **Material Handling:** Automatically sorts textures into "Render Groups" (e.g., Diffuse, Lightmap, Bump, Specular, Emission).
* **Options:** * Import as Single Mesh.
    * Hide unused bones automatically.
    * Vertex Normal support.
    * Bone re-orientation.

### Export Functionality
* **Supported Formats:**
    * `.ascii` / `.mesh.ascii` (XNALara Text)
    * `.pmx` (MikuMikuDance)
    * `.obj` (Wavefront - Geometry only)
    * `.mesh` (Binary - *Requires `MeshAsciiToBin.exe` in the script folder*)
* **Optimization:** Options to optimize vertices and remove duplicates.
* **Texture Management:** Ability to copy textures to the export folder.
* **Skinning:** Supports exporting skin weights (up to 4 weights per vertex).

## Installation & Usage

1.  Download the repository.
2.  Open Autodesk 3ds Max.
3.  **To Run:** Drag and drop the `.ms` file into the 3ds Max viewport, or go to **Scripting > Run Script...** and select the file.
4.  The GUI will appear with options for Import and Export.

### Dependencies for Binary Export
To export directly to the binary `.mesh` format, you must have `MeshAsciiToBin.exe` located in the same directory as the exported file or the script. The script exports an ASCII file first and attempts to convert it using this external tool.

## Supported Formats Map

| Format | Import | Export | Notes |
| :--- | :---: | :---: | :--- |
| **.mesh (XPS/Generic)** | ✅ | ✅ | Binary format (Export requires external tool) |
| **.xps** | ✅ | ❌ | XNA Posing Studio format |
| **.ascii / .mesh.ascii** | ✅ | ✅ | Standard text interchange format |
| **.pmx** | ❌ | ✅ | MikuMikuDance format |
| **.obj** | ❌ | ✅ | Static geometry only |
| **.pose** | ✅ | ❌ | Imports pose data onto existing rig |

## Credits & Acknowledgements

* **mariokart64n:** Original Script Author.
* **johnzero7:** Credits for XPS header reading corrections.
* **XNAaraL:** Format specifications and updates.
* **howfie, Wong2005:** Bug reports and feature requests (Unicode support, weight checks).

## Changelog

* **v1.41 (Jan 19, 2021):** Added virus check and fixed crash importing into Max 2021.
* **v1.40 (Oct 17, 2020):** Patched PhysicalMaterial Error on Max 2021.
* **Aug 17, 2019:** Fixed multi-UV import and skin assignments to combined meshes.
* **May 02, 2016:** Added export support for `.mesh`.
* **Mar 10, 2015:** Added PMX (MikuMikuDance) export support.
* *(Full changelog available inside the script's "About" section)*

## License

This project is released under the **The Unlicense**.

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <http://unlicense.org/>
