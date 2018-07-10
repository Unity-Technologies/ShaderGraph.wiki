## Description

A **Port** defines an input or output on a [Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Node). Connecting [Edges](https://github.com/Unity-Technologies/ShaderGraph/wiki/Edge) to a **Port** allows data to flow through the [Shader Graph](https://github.com/Unity-Technologies/ShaderGraph/wiki/Shader-Graph) node network.

Each **Port** has a [Data Type](https://github.com/Unity-Technologies/ShaderGraph/wiki/Data-Types) which defines what [Edges](https://github.com/Unity-Technologies/ShaderGraph/wiki/Edge) can be connected to it. Each [Data Type](https://github.com/Unity-Technologies/ShaderGraph/wiki/Data-Types) has an associated color for identifying its type.

Only one [Edge](https://github.com/Unity-Technologies/ShaderGraph/wiki/Edge) can be connected to any input **Port** but multiple [Edges](https://github.com/Unity-Technologies/ShaderGraph/wiki/Edge) can be connected to an output **Port**.

You can open a contextual [Create Node Menu](https://github.com/Unity-Technologies/ShaderGraph/wiki/Create-Node-Menu) by dragging an [Edge](https://github.com/Unity-Technologies/ShaderGraph/wiki/Edge) from a **Port** with left mouse button and releasing it in an empty area of the workspace.

### Default Inputs

Each **Input Port**, a **Port** on the left side of a [Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Node) implying that it is for inputting data into the [Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Node), has a **Default Input**. This appears as a small field connected to the **Port** when there is no [Edge](https://github.com/Unity-Technologies/ShaderGraph/wiki/Edge) connected. This field will display an input for the ports [Data Type](https://github.com/Unity-Technologies/ShaderGraph/wiki/Data-Types) unless the **Port** has a [Port Binding](https://github.com/Unity-Technologies/ShaderGraph/wiki/Port-Bindings).

### Stage Capability

All **Ports** have a Stage Capability. This determines whether this port is capable of being connected to **Ports** on the [Master Node](https://github.com/Unity-Technologies/ShaderGraph/wiki/Master-Node) that are part of the vertex shader definition, fragment shader definition, or both.

Some shader operations are only available in fragment stage. In this case their [Nodes](https://github.com/Unity-Technologies/ShaderGraph/wiki/Node) cannot be connected to **Ports** that define the vertex stage. For example, the following [Nodes](https://github.com/Unity-Technologies/ShaderGraph/wiki/Node) are not valid in vertex stage:

- DDX
- DDY
- DDXY
- Sample Texture 2D
- Sample Texture 2D Array
- Sample Texture 3D
- Normal Create
- Checkboard
- Ellipse
- Polygon
- Rectangle
- Rounded Rectangle
- Triplanar
- Is Front Face

Sampling Texture 2D type can still be achieved in vertex stage by using the Sample Texture 2D LOD node.