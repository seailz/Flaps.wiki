If you want to override the existing presets and add custom effects to your shaders, that is an option available. You'll need to understand GLSL code to some extent.

First, you'll need to choose which type of shader you want to override:

- **Vertex shaders** control the position of vertices on the screen - so are useful for things like camera effects or changing the position of something. Camera shake, camera roll, desert heat distortion, and similar effects would fall into this category.
- **Fragment shaders** control colour and lighting, so are good for colour grading and effects like seasonal/biome colour grading, flashing lights, etc.

Sometimes you may need to use a combination of the two. 

## Vertex Shaders
If you want to modify or create a vertex shader, open the `assets/elytraglide/shaders/include/eg_effects_vertex.glsl` and scroll down to the bottom of the file where you'll find the `eg_apply_vertex_effects` function. Each shader effect is defined by a code, and this is where you'll assign codes up to 7 for each shader.

```glsl
vec4 eg_apply_vertex_effects(vec4 clip, float gameTime01) {
    const int EG_EFF_ROLL  = 0;
    const int EG_EFF_SHAKE = 1;
    const int EG_EFF_HEAT  = 2;

    EgBus b = eg_decode_bus(gameTime01);

    vec4 outClip = clip;

    if (eg_has(b, EG_EFF_ROLL))  outClip = eg_apply_roll(outClip, b);
    if (eg_has(b, EG_EFF_SHAKE)) outClip = eg_example_shake(outClip, gameTime01);
    if (eg_has(b, EG_EFF_HEAT))  outClip = eg_apply_heat_vertex_wobble(outClip, gameTime01);

    return outClip;

}
```

You can override the preset effects if you need more space for shaders. The `b` value is the information provided from the server, and you can access arguments from this using either `b.arg0` or `eg_arg0_signed(b)` depending on what you need.

Make a function for your effect that looks something like this:

```glsl
vec4 your_effect(vec4 clip, EgBus b) {
    // Your logic here
    return clip;
}
```

and from here you can modify `clip` to create any sort of effect that you like.

Once you've created your shader code, add it back into `eg_apply_vertex_effects` by including a line like this:
```glsl
const int FLAPS_YOUR_EFFECT  = 4;
if (eg_has(b, FLAPS_YOUR_EFFECT))  outClip = your_effect(outClip, b);
```
and you'll be good to go.


## Fragment shaders
TODO

## On the server
Once you've defined your effect in the resource pack, you'll need to enable it in the plugin. You can do this simply using the `enable` method on a player as seen in the Usage guide, and use something like this to specify your effect:

```java
Flaps.getInstance().player(player)
    .enable(FlapsEffect.custom("YOUR_EFFECT", 4))
    .commit();
```