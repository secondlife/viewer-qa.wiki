1. Create a "water_exclusion_surface script" by adding the following script to a new script in your Inventory.

~~~
default
{
    state_entry()
    {
        // Make this prim a water_exclusion_surface.
        llSetPrimitiveParams([PRIM_BUMP_SHINY, ALL_SIDES, PRIM_SHINY_NONE, PRIM_BUMP_NONE,
            PRIM_COLOR, ALL_SIDES, <1.0, 1.0, 1.0>, 1.0, PRIM_TEXGEN, ALL_SIDES, PRIM_TEXGEN_DEFAULT,
            PRIM_TEXTURE, ALL_SIDES, "e97cf410-8e61-7005-ec06-629eba4cd1fb", ZERO_VECTOR, ZERO_VECTOR, 0.0]);
        
        // Delete ourselves from the prim; we are no longer needed.
        llRemoveInventory(llGetScriptName());
    }
}
~~~

2. Make a water_exclusion_surface object by dragging the script from inventory onto a new prim. Take the prim to your inventory and name it water_exclusion_surface.
3. Rez the water_exclusion_surface prim onto a water surface.
4. Look at the water from above and **verify** a hole is present that conforms to the shape of the object.
* Eg. Check this above-the-water example with large cylinders at http://maps.secondlife.com/secondlife/Bug%20Island%202/143/101/24

<img width="663" alt="water exclusion above" src="https://github.com/user-attachments/assets/e20ea323-057d-402a-a7b5-f14efc8de924" />

5. Look at the water from below the surface and **verify** there is an unrefracted view to the sky or any other "above water" elements that conforms to the shape of the object.
* Eg. Check this below-the-water example:

<img width="756" alt="water exclusion below" src="https://github.com/user-attachments/assets/a0e8bab3-456c-46c5-b4a2-85b48c67062f" />



Attach a water_exclusion_surface object to your avatar.

If the water_exclusion_surface object works against water, fail. water_exclusion_surface object should never work against water when attached.

Watch another avatar wearing a water_exclusion_surface object.

If the water_exclusion_surface object works against water, fail.

If the rigged mesh water_exclusion_surface object works against water, fail. Rigged water_exclusion_surface object are not to be supported.

Rigged water_exclusion_surface object should appear solid. Their color should be black, and their specular may be present. Rigged water_exclusion_surface object appearance is undefined behaviour - the point is they should not work as water_exclusion_surface object.

HUD - Verify it does not appear to affect rendering in any way, although it will block you clicking into the world.

Mirror (reflective object) - The reflective object will not become invisible because its shininess is set to a texture.

Shininess (specular) - If the specular Blinn Phong texture is not set to blank, the object will not be invisible.

Mirror (Reflection probe) - a reflection probe can be made to also be a water_exclusion_surface object. A water_exclusion_surface object can be made into a Reflection probe, but it will lose its water_exclusion_surface object attribute.

Transparency - Transparency is changed to 0% transparent and becomes a water_exclusion_surface object. Adding any transparency to a water_exclusion_surface object removes its invisiprim attribute.

Glow - the glow parameter does not appear to have any effect on a water_exclusion_surface object.

PBR - If an object has a PBR material it will not change to a water_exclusion_surface object when the water_exclusion_surface script is applied.