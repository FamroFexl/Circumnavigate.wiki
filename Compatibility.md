# Client-Side Mods
All mods which are client-side ONLY should be supported by default.  
<br>

Some common examples include:
- Sodium
- Iris Shaders
- Entity Culling
<br>

Mods which have the blue "Client" tag in ModMenu should work. Any mod which only has a `"client":[]` entry in it's `fabric.mod.json`'s  `"entrypoints:"{}` JSON block should be supported.

### Dynamic Curvature Shader
Iris Shaders (and therefore Sodium) are required to use the integrated shader.


# Server-Side Mods
Unless listed below, all server-side mods are considered unsupported by default.