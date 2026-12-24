#Exercise/fusion

[Master 3D CAD Sketches for Your Mechanical Product Development Process | Comprehensive Guide](https://www.3dmechanism.com/3dcadsketches)



最佳实践：
- 原点放在零件中心（对齐方便）
- 默认z轴朝上
- 共享原点让装配时零件自动吸附

草图：约束先于尺寸，保持简单
- 相加约束，再加尺寸
- 完全约束再拉伸（线条变黑再退出草图）
- 复杂逻辑要拆成多个草图
- 需要锚点时，优先用构造线




29、30、41、45、46

```dataview
list from #Exercise/fusion 


```

功能描述：
**Extrude**

This is the most fundamental command for turning a 2D sketch into a 3D solid. You take a sketch profile and either push it out to add material (a "join" operation) or push it in to remove material (a "cut" operation). It's the most common way to start building a 3D part.

**Extrude with Offset**

The Extrude command is the fundamental tool for transforming a 2D sketch into a 3D solid. The Offset option within this command allows the extrusion to start at a specified distance from the original sketch plane, rather than directly on it.

This is useful for creating features that need to float or start deeper within a part without having to create a separate construction plane.

You define the offset distance first, and then the depth (Distance) of the actual extrusion.


**Thin Extrude** (Thin Feature)

This option, found within the standard Extrude command, is used to create a thin-walled solid from an open sketch profile (a line or a curve). Instead of creating a solid block, it generates a sheet-like feature with a specified thickness, making it ideal for features like ribs or fins.


**Fillet**

This command creates a smooth, rounded edge on a part by adding or removing material. You can choose a constant radius for a uniform curve or a variable radius for a curve that changes along the edge.


**Full Round Fillet**
This is a specific type of fillet that automatically creates a fully rounded edge between three adjacent faces. You simply select the two side faces and the middle face, and Fusion 360 creates a perfect round without you having to input a radius.


**Chamfer**
Similar to a fillet, a chamfer is also used to modify an edge, but instead of creating a rounded curve, it creates a flat, angled surface. It's often used for aesthetics or to break a sharp corner. You can define the chamfer by a distance and an angle, or by two equal or unequal distances.


**Revolve**
This command creates a 3D object by rotating a 2D profile around a central axis. It's the most efficient way to model parts that have circular or cylindrical symmetry, such as shafts, pulleys, or even complex shapes like vases. You simply draw half of the cross-section, and Revolve generates the full 3D shape.


**Hole** 
The Hole command is a dedicated tool for creating various types of cylindrical cuts. Unlike a simple extruded cut, it provides a streamlined interface for defining industry-standard holes, including simple, clearance, countersunk, and tapped (threaded) holes. It saves time and ensures accuracy by automatically handling the geometry and thread specifications. 


**Shell**
This command is used to remove material from the interior of a solid body, creating a hollow part with a specific wall thickness. You can also select one or more faces to be removed, which creates an opening in the hollowed-out part. It's a very efficient way to design things like plastic casings, bottles, or enclosures that need to be hollow.


**Mirror**
The Mirror command is used to create a symmetrical copy of a feature, body, or component. It's a powerful tool for designing symmetrical parts, as you can model one half and then mirror it to create the other.


**Rib**
A Rib is a command used to create a thin-walled support feature that adds strength and rigidity to a part. It's often used to reinforce walls and prevent them from bending under load. You create a rib by sketching a single line (or multiple lines) that represents the path of the rib, and the command automatically creates the rib feature with a specified thickness.


**Pipe**
The Pipe command is a specialized feature used to create a cylindrical or tube-like body along a defined path (a sketch line, edge, or curve). It allows you to select a path and then define the section shape (circular, square, or triangular) and size, quickly generating a pipe or cable along the path without needing to sketch the profile and then use the Sweep command.


**Loft**

The Loft command creates a 3D shape by blending two or more sketch profiles (or a profile and a point) that are on different planes. Unlike Extrude, which works from a single profile in a single direction, Loft allows you to create complex, organic shapes that smoothly transition from one profile to another. You can use it to make objects like a vase that changes shape from its base to its top, or a boat hull that needs a constantly changing cross-section. You can also add "rails" or "centerlines" to guide the shape of the loft.


**Plane Tangent to Face at Point**

This is a construction tool used to create a new work plane. You use it to define a plane that is tangent (just touching) to a curved surface (like a cylinder or sphere) and also passes through a specific point on that surface. This is essential for creating new sketches or features at precise locations on curved geometry.


**Circular Pattern**  

This is a powerful automation tool that duplicates a feature (like a hole or an extruded boss) or an entire body in a circular arrangement. You select the object to copy, specify the axis of rotation, and set the number of instances, ensuring all copies are perfectly spaced and aligned.


**Sweep**

This command creates a 3D solid by extruding a 2D closed profile sketch along a 2D or 3D path sketch. The unique feature of Sweep is that the closed profile can be tapered or twisted as it extrudes along its path, allowing for complex, curved geometry.


**Construction Geometry  构造几何**

Plane Along Path: This command creates a construction plane normal to an edge or sketch profile. The plane is perpendicular to the path at the selected location and is crucial for creating the initial sketch profile needed for the Sweep command.

沿路径平面 ：此命令创建垂直于边缘或草图轮廓的构造平面 。该平面在所选位置垂直于路径，对于创建“ 扫掠  ”命令所需的初始草图轮廓至关重要。



**Revolve**

Creates a 3D shape by rotating a 2D profile around a central axis. It’s the most efficient way to model circular or cylindrical symmetric parts such as shafts, pulleys, or vases.


**Coil**

This is a specialized feature used to create springs, threads, or spiral geometry. You define the coil by specifying its diameter, pitch (the distance between revolutions), height, and the cross-sectional shape of the wire.



