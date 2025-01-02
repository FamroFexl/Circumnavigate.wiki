- <ins>**Position**</ins> is a stand-in for a `ChunkPos`, `SectionPos`, `BlockPos`, `Vec3i`, `Vec3`, etc. 
  
  Basically, it is anything that stores a coordinate in the world.<br/><br/>

- <ins>**Dimension/Level**</ins> is a coherent realm with distinct properties. Some examples include **The Overworld**, **The Nether** and **The End**. 
In general, prefer the use of **Dimension** over **Level** as it isn't ambiguous (see below).

  While the [minecraft.wiki](https://minecraft.wiki/w/Level) considers the term **Level** outdated compared to **Dimension**, it is still regularly in use in the official minecraft mappings and is an acceptable equivalent to **Dimension**. <ins>NEVER</ins> use the term **Level** when referring to a **World** in **Circumnavigate**. While the term may be generally considered ambiguous, the official minecraft mappings are consistent in their usage of the word as referring to a **Dimension**.<br/><br/>

- <ins>**World**</ins> is a universe containing multiple **Dimensions/Levels**.<br/><br/>

- <ins>**Border**</ins> is the invisible divider between two sides of a tiled **Dimension**. 

  In the simplest explanation, it is the divider between the **North** and the **South** or the **East** and the **West** sides of a Minecraft **Dimension**.<br/><br/>

- <ins>**Upper/Lower (X/Z) Axis**</ins> refers to the _direction_ along an axis (and sometimes the axis itself).

  **Upper** and **Lower** can also be substituted for **Positive** and **Negative**.<br/><br/>

- <ins>**Bounds/Limit**</ins> is a **Position** that describes the defined end of an axis in a direction. 

  For example, the **Bounds** of a **Upper Axis** could be 32 and the **Bounds** of a **Lower Axis** could be 16.
  
  In Circumnavigate, these **Bounds** are described using `ChunkPos` **Positions**.<br/><br/>

- <ins>**Upper/Lower (X/Z) Bounds**</ins> refers to the **Bounds** along an axis (and sometimes the axis itself), with the **Lower Bounds** always being less than the **Upper Bounds**.

  **Upper** and **Lower** can also be substituted for **Positive** and **Negative**.<br/><br/>

- <ins>**Wrapped Position**</ins> refers to a **Position** which is _absolute_. This **Position** is valid irrespective if Circumnavigate is active or not. It is called a **Wrapped Position** because it wraps the **Position** around the **Dimension** until it can be contained within the **Upper** and **Lower** **Bounds**.

  In a map editor, this **Position** will point to the same place.<br/><br/>

- <ins>**Unwrapped Position**</ins> refers to a **Position** which is _relative_ to another **Position**. This is best explained in [Principles](https://github.com/FamroFexl/Circumnavigate/wiki/Principles) under [Chunk Wrapping](https://github.com/FamroFexl/Circumnavigate/wiki/Principles#chunk-wrapping) and [Coordinate Wrapping](https://github.com/FamroFexl/Circumnavigate/wiki/Principles#chunk-wrapping)