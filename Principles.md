# Principles
For this explanation, we will use a world with limits (-16, 16) on the X and Z axis.

# Mechanics

## World Limits
Each Level/Dimension can be configured with individual limits. This allows the nether to use different limits than the overworld so nether portals line up, and so the end can go on forever. This also allows custom limits for custom dimensions.

## Chunk Limits
World limits are defined in terms of chunks. This is required because it allows the server to simply swap out chunks for other chunks rather than generate new chunks composed of two separate chunks.

When you enter in an axis' limit from -4 to 4 for example, the limit goes from the start of the minimum chunk (-4) to the start of the maximum chunk (4). This means chunk 4 isn't actually included. This is required because world coordinates start at chunk (0,0) on the north-west side of that chunk.
![Chunk Graph](https://github.com/user-attachments/assets/41a402e3-5ea5-44da-b414-e3a4d20b647d)


## Chunk Loading
When the client requests a chunk, the server interprets that request relative to its limits.
1. If the client requests 
2. The client loads chunk -16 in place of chunk 16, because chunk 16 is the first wrapped chunk after the X+ bounds.
3. This process continues. If the player crosses the bounds to the other side, only the server teleports the player to the other side. On the client, the player isn't teleported. This means that as soon as the player crosses the bounds once, their coordinates are now relatively equivalent to the server.[^2]

[^1]: Originally, only one set of world limits was possible. While this meant that the limits could be accessed anywhere in the code through use of a singleton instance, it also meant that the nether would have a larger limit when it needed a smaller one, and the end would have a limit when it didn't need one at all. This does unfortunately mean that mixin methods now need some way to access their operating Level to apply the correct limit transformations. On the client side, this is fine, since it has a singleton level instance. Server-side however, if the Level isn't in the class of the mixin method, it has to be retrieved from further up the call stack.

[^2]: This has some advantages and disadvantages. For one, this means that every position the server sends the client, the client will have to translate it into its relative coordinate space. Also, shared code between the client and the server will have to be changed client-side, which is a massive amount of work. But, what this does mean is that vanilla-clients have the potential to connect without issue, and are able to walk across the bounds without being teleported. This means vanilla clients won't have to completely reload their chunk cache, which will cause visual abnormalities on the client and will require the server to resend all of the chunks the client already had. 
Alternatively in the future, modded clients will use the same coordinate space as the server, and when they teleport, they are smart enough to not request chunks they already have, or visually glitch. The server will accommodate vanilla clients by sending them unwrapped coordinates and chunks, essentially doing all the wrapping work for them.
