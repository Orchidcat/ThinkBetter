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
曲面 ：50

```dataview
list from #Exercise/fusion 


```

功能描述：
**Extrude**

挤压  是通过赋予二维草图深度将二维草图转换为三维物体的过程。
功能： 它沿垂直于草图平面的直线投射封闭的二维轮廓 。
结果： 创建棱柱形形状（如方块、圆柱体或孔洞）。
用途： 可用于从现有实体中添加  材料（Cut Expressude）。移除  材料（Boss/Base Expressude）或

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
倒角  是一种制造和设计细节，用于在锋利的边缘或角位上形成直线、斜角切割。
功能： 它去除材料，使两面相接处形成斜边 。
结果： 用斜面替换锐角。
为什么使用它：可制造性： 简化组装过程，防止螺纹或内部结构损坏。
美学： 呈现简洁、现代的外观。
安全性： 去除尖锐的弯道，提升操控性。


**Revolve**
旋转  是一种用于创建具有旋转对称形状的特征。
功能： 它将一个二维剖面沿指定的旋转轴（ 直线）沿圆形路径扫动。  
结果： 创建旋转形状，如锥形、球体、环形环面，或典型的车削部件，如车轴、滑轮和瓶子。
使用方式： 你可以旋转完整 360º ，或指定部分角度。


**Hole** 
The Hole command is a dedicated tool for creating various types of cylindrical cuts. Unlike a simple extruded cut, it provides a streamlined interface for defining industry-standard holes, including simple, clearance, countersunk, and tapped (threaded) holes. It saves time and ensures accuracy by automatically handling the geometry and thread specifications. 


**Shell**
This command is used to remove material from the interior of a solid body, creating a hollow part with a specific wall thickness. You can also select one or more faces to be removed, which creates an opening in the hollowed-out part. It's a very efficient way to design things like plastic casings, bottles, or enclosures that need to be hollow.


**Mirror**
镜像  命令是一种用于生成特征或整件对称副本的图案创建工具。
功能： 它在指定的平面  或平面上复制选定的特征、面或实体。
结果： 创建一个新的、完全相同的特征或实体，与原始物体的真实镜像相符，保持对称性并节省大量建模时间。
用途： 适用于具有双侧对称性的部件，即只建模物体的一半或四分之一。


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




#### surface

**surface loft**
定义： 在两个或多个草图轮廓或平面面之间创建平滑的过渡形状。  
工作原理： 可以把它想象成在一排肋骨上拉伸一层布料。你可以选择起始轮廓、终轮廓以及任何导轨来控制中间的形状。 
最适合： 复杂、有机的形状，其几何形状从一端逐渐变化到另一端（例如船体或吸尘器手柄）。

**Surface Patch**
定义： 创建一个曲面以封闭开环或填补空隙。  
工作原理： 你选择一个封闭边界（边链或草图环）。该工具会生成一个“上限”来填充该区域。 
关键功能： 你可以将连续性设置为“切线”或“曲率”，使补丁圆顶或无缝融入周围表面，而非仅仅平放。  
最佳用途： 封闭导入几何体中的孔洞或封闭复杂有机形状的端部。

**Surface Revolve**
定义： 通过围绕选定轴旋转草图轮廓或平面面来创建曲面。  
工作原理： 类似于实心旋转，但最终呈现的是空心外壳而非实心块。你需要一个轮廓和一个中心轴（比如构造线或边缘）。 
最适合： 制作对称、空心或弯曲的物体，如瓶子、花瓶或圆顶。

**Surface Stitch**
定义： 表面建模中的“粘合剂”。它将各个独立的表面物体连接在一起，形成一个单一的表面物体。
“魔法”时刻： 如果你将表面缝合在一起，形成一个完全封闭、密封的体积（没有缝隙），Fusion 360 会自动将结果转换为实体。  
最佳用途： 将各种补丁和高架组合成一个可用的对象。

**Surface Thicken**
定义： 向表面面添加材料厚度，将其转换为实体实体。  
工作原理： 由于表面为零厚度，你无法直接 3D 打印或制造它们。将表面壁面偏移特定距离（例如 2 毫米）以增加体积。 
最佳用途： 将复杂的美学“外皮”转变为可制造的塑料部件或外壳。



**Cross-sectional**
定义： 一种参数化工具，用于创建螺旋或螺旋形状的实体图元。  
工作原理： 你指定平面、直径以及诸如旋转、高度和截面尺寸（圆、方形、三角形）等参数。 
最适合： 制作弹簧、非标准 ISO/ANSI 的内螺纹，或在圆柱体上切割螺旋槽。






Sketch Project (**Project to Surface/Plane**)
定义： 取存在于三维空间其他位置的几何体（实体、边缘、轮廓），并将其“投射”到当前活动草图平面上。  
操作方式： 按键盘上的 P （快捷键）。这会将参考几何体锁定在你的草图中。如果原始 3D 实体发生变化，投影草图会自动更新。 
最佳用途： 参考 3D 对象的边缘，这样你就可以构建一个完全匹配该对象的新特征，而无需重新绘制。


