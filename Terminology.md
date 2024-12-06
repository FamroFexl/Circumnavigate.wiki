- <ins>**Position**</ins> is a stand-in for a `ChunkPos`, `SectionPos`, `BlockPos`, `Vec3i`, `Vec3`, etc. 
  
  Basically, it is anything that stores a coordinate in the world.<br/><br/>

- <ins>**Border**</ins> is the invisible divider between two sides of a tiled world. 

  In the simplest explanation, it is the divider between the **North** and the **South** or the **East** and the **West** sides of a Minecraft world.<br/><br/>

- <ins>**Upper/Lower (X/Z) Axis**</ins> refers to the _direction_ along an axis (and sometimes the axis itself).

  **Upper** and **Lower** can also be substituted for **Positive** and **Negative**.<br/><br/>

- <ins>**Bounds/Limit**</ins> is a **Position** that describes the defined end of an axis in a direction. 

  For example, the **Bounds** of a **Positive Axis** could be 32 and the **Bounds** of a **Negative Axis** could be 16.
  
  In Circumnavigate, these **Bounds** are described using `ChunkPos` **Positions**.<br/><br/>

- <ins>**Upper/Lower (X/Z) Bounds**</ins> refers to the **Bounds** along an axis (and sometimes the axis itself), with the **Lower Bounds** always being less than the **Upper Bounds**.

  **Upper** and **Lower** can also be substituted for **Positive** and **Negative**.<br/><br/>

- <ins>**Wrapped Position**</ins> refers to a **Position** which is _absolute_. This **Position** is valid irrespective if Circumnavigate is active or not. 

  In a map editor, this **Position** will point to the same place.<br/><br/>

- <ins>**Unwrapped Position**</ins> refers to a **Position** which is _relative_ to another **Position**.

  Let's say you are standing on the edge of a **Border** and facing it. From your perspective, the blocks past that **Border** are an _extension_ of the blocks before the **Border**. If you are standing on block with a coordinate of 200, the block in front of you should have a coordinate of 201 and the block behind you should have a coordinate of 199 (or vice versa). 

  In reality, those blocks aren't an extension past the **Border**, but on the complete opposite side of the world! It only looks like the blocks extend past the **Border** because they were _unwrapped_ relative to your perspective. 