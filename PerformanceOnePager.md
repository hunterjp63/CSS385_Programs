Hunter Patchett  
One Pager \- Performance Considerations 

**Performance Concerns**  
These are the common performance concerns for 3D Action RPGs;

1) The amount of polygons in a loaded map. A lot of these maps include a lot of items, trees, enemies, etc. and the polygon count adds up quite quickly and can be a lot for the RAM to hold. Games like the Witcher 3 struggle with this sometimes because of the sheer amount of items there are in the world.  
2) Lighting. A lot of 3D RPGs pride themselves on having good graphics to make a more ‘immersive experience’, but that definitely comes at the cost of performance. CyberPunk 2077 had a lot of issues on release mostly because of this.   
3) If there are too many physics assets in the world. That slows down the game significantly. The Elder Scrolls V: Skyrim had issues with this as well, because there are so many items that have physics. Battlefield 6 is another example with this problem, it can be very CPU intensive because many buildings have physics in them since they can be destroyed.

**How to address each of these**

1) You can use simpler assets that have low polygon count. Or you can use blender to merge some of the polygons, so you get a ‘blockier’ mesh, but it’ll improve performance. Or you can not load the part of the level that is far away. However, that may cause issues for the CPU in favor of RAM performance.   
2) There are two lighting systems in Unreal Engine, one of them is significantly more demanding in terms of performance, it’s helpful to not use that one. You can also limit the light sources and the sharpness of the lighting in the world. Many games also have a ‘Performance’ mode that limits graphics but runs at 60fps and a ‘Graphics’ mode that has better graphics but caps the fps at 30\.  
3) Disabling physics for assets that are far away, or deleting the meshes defeated enemies. Or just limit the number of items that have physics and collision logic.

**How I will address each of these**  
	For a 3D RPG, the number of mechanics and details in the world can get out of hand quickly, and I don’t necessarily have a powerful machine myself, so these performance considerations are important to handle. With that being said, I don’t anticipate having good graphics because that’s not something I value in a good game, so I can get away with using low polygon meshes and avoid using intricate light sources. I’m also having smaller levels instead of an open world, so I won’t have to worry about loading a large level for the processor to keep track of. I will use light sources to a minimum so you can navigate the level without issues, but not for visual appeal. As for disabling physics, I have the option to add some effect to ‘delete’ the mesh once I defeat enemies, I think that could improve the performance of the game if that becomes an issue, however, I don’t think that will be because I won’t have that many interactable assets beyond the enemies. 

AI Usage: [https://chatgpt.com/share/690665e2-41b8-8009-8913-acbabacaef0c](https://chatgpt.com/share/690665e2-41b8-8009-8913-acbabacaef0c)   
