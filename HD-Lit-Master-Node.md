## Description

A [Master Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Master-Node) for HD Lit rendering. Supports functionality exposed via HDRP Lit shader, including material types **Standard**, **Subsurface Scattering**, **Anisotropy**, **Iridescence**, **SpecularColor**, and **Translucent**.

Values supplied to the input **Normal**, **BentNormal**, and **Tangent** are expected to be in tangent space. Use the [Transform Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Transform-Node) to convert to tangent space.

## Ports

| Name        | Direction           | Type  | Binding | Description |
|:------------ |:-------------|:-----|:---|:---|
| Position      | Input | Vector 3 | None | Object space position. Used for vertex animation. |
| Albedo      | Input | Vector 3 | None | Defines material's albedo value. Expected range 0 - 1. |
| Normal      | Input | Vector 3 | Tangent Space Normal | Defines material's normal value. Expects normals in tangent space.  |
| BentNormal      | Input | Vector 3 | Tangent Space Normal | Defines material's bent normal value. Expects normals in tangent space.  |
| Tangent      | Input | Vector 3 | Tangent Space Tangent | Defines material's tangent value, used for anisotropy material type. Expects normals in tangent space.  |
| Anisotropy      | Input | Vector 1 | None | Defines material's anisotropy value, used for anisotropy material type .  |
| SubsurfaceMask      | Input | Vector 1 | None | Defines material's mask value for subsurface scattering material type.  |
| Thickness      | Input | Vector 1 | None | Defines material's thickness value for subsurface scattering/translucent material type.  |
| DiffusionProfile      | Input | Integer (0-16) | None | Defines material's diffusion profile for subsurface scattering/translucent material type.  |
| IridescenceMask      | Input | Vector 1 | None | Defines material's mask value for iridescence material type.  |
| IridescenceThickness      | Input | Vector 1 | None | Defines material's iridescence layer thickness value for iridescence material type.  |
| Specular      | Input | Vector 3 | None | Defines material's specular color value for specular material type.  |
| CoatMask      | Input | Vector 1 | None | Defines material's coat mask value for clear coat.  |
| Metallic      | Input | Vector 1 | None | Defines material's metallic value where 0 is non-metallic and 1 is metallic. Used for Standard/Anisotropy/Iridescent material types. | 
| Smoothness      | Input | Vector 1 | None | Defines material's smoothness value. Expected range 0 - 1.  |
| Occlusion      | Input | Vector 1 | None | Defines material's ambient occlusion value. Expected range 0 - 1.  |
| Emission      | Input | Vector 3 | None | Defines material's HDR emission color value. Expects positive values.  |
| Alpha      | Input | Vector 1 | None | Defines material's alpha value. Used for transparency and/or alpha clip. Expected range 0 - 1.  |
| AlphaClipThreshold      | Input | Vector 1 | None | Fragments with an alpha below this value will be discarded. Must be enabled via settings. Expected range 0 - 1. |
| AlphaClipThresholdPrepass      | Input | Vector 1 | None | Fragments with an alpha below this value will be discarded. Must be enabled via settings. Expected range 0 - 1. |
| AlphaClipThresholdPostpass      | Input | Vector 1 | None | Fragments with an alpha below this value will be discarded. Must be enabled via settings. Expected range 0 - 1. |
| SpecularAAVariance      | Input | Vector 1 | None | Controls strength of specular AA reduction. Higher values result in increased blur. Must be enabled via settings.  |
| SpecularAAThreshold| Input | Vector 1 | None | Controls the limit of specular AA reduction. Higher values allow increased reduction.  |
| RefractionIndex      | Input | Vector 1 | None | Defines material's index of refraction for refraction effect used with transparency. Refraction must be enabled via settings.  |
| RefractionColor      | Input | Vector 3 | None | Defines material's transmission color for refraction effect used with transparency. Refraction must be enabled via settings.  |
| RefractionDistance      | Input | Vector 1 | None | Defines material's refraction transmission distance (m) for refraction effect used with transparency. Refraction must be enabled via settings.  |
| Distortion      | Input | Vector 2 | None | Defines material's distortion vector in X and Y. Distortion must be enabled via settings.  |
| DistortionBlur      | Input | Vector 1 | None | Defines material's distortion blur. Distortion must be enabled via settings.  |

## Parameters

| Name        | Type           | Options  | Description |
|:------------ |:-------------|:-----|:---|
| SurfaceType      | Dropdown | Opaque, Transparent | Defines if the material is transparent. |
| Blend Mode      | Dropdown | Alpha, Premultiply, Additive | Defines blend mode of a transparent material. |
| Blend Preserves Specular      | Toggle | On, Off | Blend will only affect diffuse. |
| Fog     | Toggle | On/Off | Apply fog to transparency. |
| Draw Before Refraction     | Toggle | On, Off | Draw transparency before refraction pass. |
| Refraction Model     | Dropdown | None, Plane, Sphere | Model to use for refraction pass. |
| SSRay Model     | Dropdown | Proxy, Hiz | Projection mode used for refraction pass. |
| Distortion     | Toggle | On, Off | Use distortion pass. |
| Mode     | Dropdown | Add, Multiply | Distortion mode. |
| Depth Test     | Toggle | On, Off | Use depth test for distortion. |
| Back Then Front Rendering     | Toggle | On, Off | Render back then front faces for transparency. |
| Sort Priority     | Integer | Positive or negative bias value | User supplied transparent sort priority bias for rendering order. |
| Alpha Cutoff     | Toggle | On/Off | Use alpha test. |
| Alpha Cutoff Depth Prepass     | Toggle | On, Off | Use alpha test for depth prepass. |
| Alpha Cutoff Depth Postpass     | Toggle | On, Off | Use alpha test for depth postpass. |
| Double Sided      | Dropdown| Disabled, Enabled, Flipped Normals, Mirrored Normals | Double sided mode. |
| MaterialType      | Dropdown | Standard, Subsurface scattering, Anisotropy, Iridescence, Specular Color, Translucent | Material type changes available slots. |
| Transmission     | Toggle | On, Off | Use transmission for subsurface scattering. |
| Energy Conserving Specular     | Toggle | On, Off | Will conserve the total amount of energy by adjusting diffuse. |
| Receive decals     | Toggle | On, Off | Surface receives projected decals. |
| Specular AA     | Toggle | On, Off | Use specular anti-aliasing. |
| Motion Vectors For Vertex Animation    | Toggle | On, Off | Create motion vectors. |
| Albedo Affects Emissive    | Toggle | On, Off | Emissive is modulated by albedo. |
| Specular Occlusion Mode      | Dropdown| Off, On, OnUseBentNormal | Type of specular occlusion to use. |