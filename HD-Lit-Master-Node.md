## Description

A [Master Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Master-Node) for HD Lit rendering. Supports functionality exposed via HDRP Lit shader, including material types **Standard**, **Subsurface Scattering**, **Anisotropy**, **Iridescence**, **SpecularColor**, and **Translucent**.

Values supplied to the input **Normal**, **BentNormal**, and **Tangent** are expected to be in tangent space. Use the [Transform Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Transform-Node) to convert to tangent space.

## Ports

| Name        | Direction           | Type  | Binding | Description |
|:------------ |:-------------|:-----|:---|:---|
| Albedo      | Input | Vector 3 | None | Defines material's albedo value. Expected range 0 - 1. |
| Normal      | Input | Vector 3 | Tangent Space Normal | Defines material's normal value. Expects normals in tangent space.  |
| BentNormal      | Input | Vector 3 | Tangent Space Normal | Defines material's bent normal value. Expects normals in tangent space.  |
| Tangent      | Input | Vector 3 | Tangent Space Tangent | Defines material's tangent value, used for anisotropy. Expects normals in tangent space.  |
| SubsurfaceMask      | Input | Vector 1 | None | Defines material's mask value for subsurface scattering.  |
| Thickness      | Input | Vector 1 | None | Defines material's thickness value for subsurface scattering.  |
| IridescenceThickness      | Input | Vector 1 | None | Defines material's thickness value for iridescence.  |
| IridescenceMask      | Input | Vector 1 | None | Defines material's mask value for subsurface iridescence.  |
| DiffusionProfile      | Input | Vector 1 | None | Defines material's diffusion profile to use for subsurface scattering.  |
| CoatMask      | Input | Vector 1 | None | Defines material's coat mask value for applying clear coat.  |
| Specular      | Input | Vector 3 | None | Defines material's specular color value. Expects positive values.  |
| Emission      | Input | Vector 3 | None | Defines material's emission color value. Expects positive values.  |
| Metallic      | Input | Vector 1 | None | Defines material's metallic value where 0 is non-metallic and 1 is metallic. Only available in Metallic **Workflow** mode.  |
| Specular      | Input | Vector 3 | None | Defines material's specular color value. Expected range 0 - 1. Only available in Specular **Workflow** mode.  |
| Smoothness      | Input | Vector 1 | None | Defines material's smoothness value. Expected range 0 - 1.  |
| Occlusion      | Input | Vector 1 | None | Defines material's ambient occlusion value. Expected range 0 - 1.  |
| Alpha      | Input | Vector 1 | None | Defines material's alpha value. Used for transparency and/or alpha clip. Expected range 0 - 1.  |
| Alpha Clip Threshold      | Input | Vector 1 | None | Fragments with an alpha below this value will be discarded. Requires a node connection. Expected range 0 - 1. |
| RefractionIndex      | Input | Vector 1 | None | Defines material's index of refraction for refraction effect used with transparency.  |
| RefractionColor      | Input | Vector 3 | None | Defines material's transmission color for refraction effect used with transparency.  |
| RefractionDistance      | Input | Vector 1 | None | Defines material's refraction transmission distance (m) for refraction effect used with transparency.  |
| Distortion      | Input | Vector 2 | None | Defines material's distortion vector in X and Y, when distortion is active.  |
| DistortionBlur      | Input | Vector 1 | None | Defines material's distortion blur, applied to distortion when distortion is active.  |

## Parameters

| Name        | Type           | Options  | Description |
|:------------ |:-------------|:-----|:---|
| SurfaceType      | Dropdown | Opaque, Transparent | Defines if the material is transparent |
| Blend      | Dropdown | Alpha, Premultiply, Additive, Multiply | Defines blend mode of a transparent material |
| Two Sided      | Toggle | True, False | If true both front and back faces of the mesh are rendered |
| MaterialType      | Dropdown | Standard, Subsurface scattering, Anisotropy, Iridescence, Specular Color, Translucent | If true both front and back faces of the mesh are rendered |