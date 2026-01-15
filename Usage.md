# Resource Pack
First, find the correct resource pack for the version that you're using. Resource packs can be found in [`/resourcepacks`](https://github.com/seailz/Flaps/tree/master/resourcepack).

**Flaps only supports 1.21.5 and above due to significant resource pack changes in 1.21.5.**

For versions `1.21.5`, `1.21.6`, `1.21.7`, `1.21.8`, `1.21.9`, and `1.21.10`, you need the [`1.21.8`](https://github.com/seailz/Flaps/tree/master/resourcepack/1.21.8) resource pack.

For versions `1.21.11` and `26.1`, use the [`1.21.11`](https://github.com/seailz/Flaps/tree/master/resourcepack/1.21.11) resource pack.

Either add this to your `.minecraft` folder or set it as the default resource pack on your server. Note that some modded clients, notably **Lunar Client** and those which use Sodium either do not support or partially support Flaps shaders, which could lead to visual bugs. You should not offer the resource pack or disable effects for users running on these versions.

# API
To start enabling effects on clients, grab an instance of the `Flaps` class using `Flaps.getInstance()`. A few preset effects are included in the `FlapsEffect` class so you can experiment, including:

- `SHAKE` which enables a screen shake
- `ROLL` which sets a roll angle on the camera up to a maximum of +/- 16 degrees, based on the fraction provided in the first argument.
- `HEAT_DISTORTION` supplements the desert effect and creates a visual distortion from moving air
- `DESERT` enables some dust effects and colour grading suitable for a desert
- `WINTER` enables colour grading and snow effects

You can activate multiple effects at the same time, but are currently limited to a maximum of 7 effects (this is a limitation of the trick used to communicate with shaders) including the presets. If you want to get rid of the presets, see the **Custom Effects** section on how to override them in the shader.

## Managing effects for players
You can start an effect for a player like this:
```java
Flaps.getInstance().player(player)
    .enable(FlapsEffect.SHAKE)
    .commit();
```
The `commit` method is what sends the effect to the client's shader. You can disable effects like this:
```java
Flaps.getInstance().player(player)
    .disable(FlapsEffect.SHAKE)
    .commit();
```
To enable multiple effects, just add another `enable` method to the builder.
## Arguments
Shaders can be passed an argument to control a specific value of an effect. Again, due to limitations, all shader effects receive the same argument. You can pass an argument to the shaders like this:
```java
Flaps.getInstance().player(player)
    .enable(FlapsEffect.ROLL)
    .arg0Signed(degreesFraction)
    .commit();
```
You can either use `arg0Signed` which allows signed floats or `arg0` which takes only unsigned floats, but know that arg0 is limited to 7 bits only with 92 distinct states. If you exceed this, you will receive an exception.
### Transitions
You can also add server-controlled transitions when using arguments, allowing for a smooth transition from point to point across a certain amount of ticks. Know that you will likely experience some level of jitter when using transitions; there is no solution to this as shaders are stateless.

To do this, simply add on a `transitionTicks` method call:
```java
Flaps.getInstance().player(player)
    .enable(FlapsEffect.ROLL)
    .arg0Signed(degreesFraction)
    .transitionTicks(4)
    .commit();
```

So we've now created a simple method that will roll the camera of the player to `degreesFraction` over a period of 4 ticks. Lovely!