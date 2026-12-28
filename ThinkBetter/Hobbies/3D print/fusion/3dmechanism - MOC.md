#Exercise/fusion

[Master 3D CAD Sketches for Your Mechanical Product Development Process | Comprehensive Guide](https://www.3dmechanism.com/3dcadsketches)


基准 → 主体毛坯 → 主要切除 → 功能孔槽 → 加强筋/凸台 → 阵列/镜像 → 圆角倒角 → 检查
- 基准组：原点、基准面、中心线、对称面；
- 主体组：底板、立板、筒体、弯管主体；
- 功能组：安装孔、定位销孔、槽、键槽、配合面；
- 加强组：筋板、凸台、翻边；
- 过渡组：圆角、倒角、拔模；
- 重复组：阵列孔、镜像特征、对称结构。


[[如何建模]]




最佳实践：
- 原点放在零件中心（对齐方便）
- 默认z轴朝上
- 共享原点让装配时零件自动吸附

草图：约束先于尺寸，保持简单
- 相加约束，再加尺寸
- 完全约束再拉伸（线条变黑再退出草图）
- 复杂逻辑要拆成多个草图
- 需要锚点时，优先用构造线






29、30、41、45、46、52（开始有重量衡量），**54**，55，58，59（有意思）,60,62(排气管),63(腰线)，79（拉锁）

曲面 ：50,57（带壳）

钣金：71，74

练习：68（连接件），69，70，74（为什么没用钣金）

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
定义： 圆润面交接处的锐利边缘。  
工作原理： 你选择边缘，Fusion 应用一个半径来平滑过渡。 
最佳用途： 加强两个连接形状之间的连接（比如手柄与杯子相接处），并去除尖锐的角位。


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
定义： 掏空实心躯体，留下薄壁。  
玩法是这样的： 你从一个实心格挡（或实心扫击）开始。你选择想要“去除”的面（比如杯子顶部），并设置壁厚。Fusion 360 会自动把内部掏出来。 
最佳用途： 将实体形状加工成容器、瓶子或空心管道系统。


**Mirror**
镜像  命令是一种用于生成特征或整件对称副本的图案创建工具。
功能： 它在指定的平面  或平面上复制选定的特征、面或实体。
结果： 创建一个新的、完全相同的特征或实体，与原始物体的真实镜像相符，保持对称性并节省大量建模时间。
用途： 适用于具有双侧对称性的部件，即只建模物体的一半或四分之一。


**Rib**
定义： 专门设计用于制造薄的支撑墙（加劲板）或“腹板”以加固零件。  
运作方式：
魔法： 与 Extrude 不同，你不需要  封闭形状（比如矩形）。你只需要画一条连接两面墙的开放线 。
动作： 肋纹工具会自动把那条线延伸到实体墙面，然后用材料填满空间。  
最佳用途： 在塑料外壳的支架或内部支撑上添加三角形加劲肋，无需绘制复杂几何形状。


**Pipe**
The Pipe command is a specialized feature used to create a cylindrical or tube-like body along a defined path (a sketch line, edge, or curve). It allows you to select a path and then define the section shape (circular, square, or triangular) and size, quickly generating a pipe or cable along the path without needing to sketch the profile and then use the Sweep command.


**Loft**

定义： 创建一个实体，在两个或多个不同形状（轮廓）之间平滑过渡。  
工作原理： 与 Extrude 不同（Extrude 只是拉直一个形状），Loft 会融合各种形状。你可以先在底部做一个方形，然后把它抬高到顶部的圆形。Fusion 计算中间的平滑过渡。 
最适合： 复杂的把手、飞机机身，或造型化的家具腿，形状自上而下变化。


**Combine**
定义： 执行实体体之间的布尔运算（连接、切割、交集）。  
运作方式：
连接： 将两个独立的实体粘合成一个整体（例如，合并镜像半部分）。
切割： 用一个身体从另一个身体上去除材料（像饼干模一样）。
交集： 仅保留两个物体重叠的体积。  最佳用途： 将镜像左右侧面合并为单一部分，或从方块中切割出复杂的形状。


**Plane Tangent to Face at Point**

This is a construction tool used to create a new work plane. You use it to define a plane that is tangent (just touching) to a curved surface (like a cylinder or sphere) and also passes through a specific point on that surface. This is essential for creating new sketches or features at precise locations on curved geometry.


**Circular Pattern**  

定义： 围绕中心轴以圆形排列复制特征、实体或面。  
工作原理： 你不是对一个轮辐进行 5 次建模，而是只模拟一次。然后，选择该特征，选择一个中心轴（比如轮子的中心），然后输入“5”。聚变则让另外四个线条间距完美。 
最适合： 制作轮子、齿轮、淋浴头孔或带螺栓圈的法兰。




**Sweep**

定义： 沿特定曲线路径挤出草图轮廓。  
工作原理： 你需要两张草图：
轮廓： 您想要挤出的形状（例如，圆形）。
路径： 形状所遵循的直线或曲线（例如 S 曲线）。Fusion 将圆圈沿 S 形曲线拖动，形成一个弯曲的管子。 
最适合  ：电线、电缆、弯曲管道、回形针或符合人体工学的手柄。


**Construction Geometry  构造几何**

Plane Along Path: This command creates a construction plane normal to an edge or sketch profile. The plane is perpendicular to the path at the selected location and is crucial for creating the initial sketch profile needed for the Sweep command.

沿路径平面 ：此命令创建垂直于边缘或草图轮廓的构造平面 。该平面在所选位置垂直于路径，对于创建“ 扫掠  ”命令所需的初始草图轮廓至关重要。



**Revolve**

Creates a 3D shape by rotating a 2D profile around a central axis. It’s the most efficient way to model circular or cylindrical symmetric parts such as shafts, pulleys, or vases.


**Coil**

定义： 创建一个弹簧状或螺旋形的原始实体。  
工作原理： 这是一个自动的“扫描”。你定义直径、转数（转数）和高度。Fusion 会自动生成螺旋，无需你手动绘制复杂路径。 
最适合： 建模压缩弹簧、非标准尺寸的定制螺纹，或加热元件。


**Emboss**
定义： 将草图轮廓抬高或凹陷到面上，即使该面是弯曲的。  
工作原理： 与直线移动的拉伸不同，Emboss 会像贴纸一样“包裹”你的草图到表面，然后再推入或推出。  
最佳用途： 将徽标或文字放置在曲面上（如圆柱上的文字），或在圆形手柄上创建握持图案。



**Sphere**
定义：“ 原始”工具，能瞬间制造出完美且坚实的球。  
运作方式： 你不需要画任何草图。您只需点击球体工具，选择一个平面，点击一个中心点，然后输入直径。 
最适合： 滚珠轴承、接头或装饰用耳尖。



**Draft**
定义： 将零件的垂直面倾斜，使其不完全呈 90 度角。  
工作原理： 你选择一个“中性平面”（通常是零件底部）和你想要倾斜的面。你给它一个小角度（例如 2°）。 为什么要使用它？ 如果你设计一个要在模具中制造的零件（塑料注塑 ）， 你必须  有一个拔模角。如果墙面完全笔直，零件会因为摩擦或吸力卡在金属模具里。Draft 让它很容易弹出来。


**Cylinder (Primitive)**
定义： 一种快速工具，无需先绘制草图即可创建实心圆柱体。  
工作原理： 你进入“创建 > 圆柱”，选择一个平面（地面），点击中心点，然后拖动以定义直径和高度。  
最佳用途： 快速制作零件的起始材料，如杆材、底座或硬币，无需经过草图+挤出的两步流程。


**Offset Face**
定义： 将实体面向内或向外移动，在不改变原始草图的情况下调整零件体积。  
工作原理： 你选择一个 3D 面，然后拖动箭头。
公差技巧： 如果你用 3D 打印出一个完全一样大小的盖子和盒子，它们是装不进去的。使用偏移面  将盖子表面向内推 -0.2mm。这就创造了零件滑动所需的物理间隙（公差）。 
最佳用途： 在几何体建模完成后调整配合度和间隙。  

**Offset Plane (Construction)**
定义： 创建一个与现有面或标准平面在特定距离下平行的新草图平面。  
工作原理： 把默认的顶部、前方和右平面想象成一张张纸。偏移平面让你可以在三维空间的任意位置创建一张新的“浮动纸张”。你选择一个参考点（比如地板），然后拖动箭头上方以定义这个新平面的位置（例如，50mm 高）。

**Plane Through 3 Points (Construction)**
定义： 通过在空间中选择三个特定点来创建构造平面。 
工作原理： 在几何学中，任意 3 个非线性点定义一个平面。Fusion 360 采用了这个规则。点击三个点（顶点、草图点或工作点），就会出现一个连接它们的平面。
最佳用途： 在一个角度奇特且没有平面面可点击的角度上创建草图平面。它通常用于切割立方体的角，或构建连接装配体中三个不同部分的几何结构。


**Plane Along Path (Construction)**
定义： 创建一个沿弯曲线或边移动的草图平面。  
其工作原理： 你选择一条路径（比如样条线或弯曲边）和一个距离（0 到 1）。融合会生成一个垂直或切向曲线上该特定点的平面。 
最适合：为扫描创建草图配置文件  （基本用途）。
在弯曲手柄的特定点创建截面草图以检查厚度。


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



**Surface Offset**
定义： 在指定距离创建现有面或曲面的副本。  
运作方式：距离 = 0： 它会创建一个与面完全相同的副本（如果你想从实体复制一个面以开始新的曲面设计，这很有用）。
距离 > 0： 它会在原始表面上方或下方产生一个“气泡”或“皮肤”。  重要区别： 与“增厚”（Thicken）不同（Thicken），Surface Offset 只是让另一张薄如纸的纸片漂浮在空间中。  
最适合： 制造内部间隙（例如制作比手机大 0.5 毫米的手机壳）或提取几何形状作为切割工具。



Sketch Project (**Project to Surface/Plane**)
定义： 取存在于三维空间其他位置的几何体（实体、边缘、轮廓），并将其“投射”到当前活动草图平面上。  
操作方式： 按键盘上的 P （快捷键）。这会将参考几何体锁定在你的草图中。如果原始 3D 实体发生变化，投影草图会自动更新。 
最佳用途： 参考 3D 对象的边缘，这样你就可以构建一个完全匹配该对象的新特征，而无需重新绘制。




#### 钣金

**Sheet Metal Extrude (Base Flange)**
定义： 大多数钣金零件的起点。它将草图轮廓变成特定厚度的平板。 
工作原理： 与标准实心挤出机输入“5mm”不同，这里你需要选择钣金规则  （例如“钢（毫米）”）。Fusion 会根据该规则自动应用厚度。 
最适合： 制作初始的平板或“底层法兰”，用来弯曲墙体。

**Flange**
定义： 该工作区中最重要的工具。它会从现有边缘形成一面墙（法兰），并带有弯曲半径。 
工作原理： 你选择底板的边缘，然后向上拖动箭头。Fusion 会根据你的 K 因子规则自动添加材料和  弯曲弧度（即角落上的细小切割）。  
最佳用途： 创建箱体、支架或机箱的垂直墙壁。



**Unfold**
定义： 暂时将弯曲的部分压平，让你能像处理平板一样操作它。  
工作原理： 你选择一个静止的面（也就是保持不动的那个），以及你想要压平的弯角。  为什么要使用它？ 如果你需要切一个环绕  弯道的槽（从前墙穿过角落，再到上墙），在 3D 中是不容易做到的。你展开  它，在平面区域切开槽口，然后重新折叠。  
注意： 不要将此与“创建平面图案”混淆。Unfold 是用来建模的;平面图案用于制造 。

**Refold**
定义： “展开”工具的合作伙伴。它会把零件重新按回 3D 弯曲的形状。 
操作方式： 在展开模式下切完复杂孔后，点击 “ 重新折叠 ”。墙壁会重新弯曲，你的切割完美地绕过了角落。 
最佳用途： 完成交叉弯折操作后返回完成后的视图。

