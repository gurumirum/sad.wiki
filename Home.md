Welcome to the sad wiki! In this wiki I am going to talk about what this sad program is, how to make your life 420% more miserable using this program, and else!

# What the fuck is this shit???
The main purpose of this program is to generate textures, using a script and a bunch of input files.

<img align="left" src="https://raw.githubusercontent.com/cnedclub/sad/master/docs/example_atlas.png"/>
Let's say you have this texture atlas, consisting of 2 16x16 sections. The top fella is called "happy" and the bottom one is called "sad".

Now, let's say you want to split this atlas apart and save both "happy" and "sad" with corresponding filename. Although normal people would boot up a competent image editing software to manually crop and save each of them, but you're not normal. You're special. And a special person such as you should be accompanied by a special kind of tool. A special solution for a special person, with special needs.

<br clear="left"/>

Enter _sad_, the most saddest, sad, and sad sad tool in 2024 (self-nominated). You can use scripts like this:

```sad.kts
val happy = region(image("atlas"), xOffset = 0, yOffset = 0 , width = 16, height = 16)
val sad   = region(image("atlas"), xOffset = 0, yOffset = 16, width = 16, height = 16)

generate("happy", happy)
generate("sad", sad)
```

And _sad_ will generate two images, `happy.png` and `sad.png`.

Okay, this demo was kind of pathetic. Sad, even. Then let's say that you want to apply a specific tint color to both `happy` and `sad` before writing into the file.

```sad.kts
generate("happy_tinted", tint(happy, rgb(62, 201, 86)))
generate("sad_tinted", tint(sad, Color.fromString("#A572F1")))
```

Or you want to apply gradient mapping.

```sad.kts
// load gradient texture
val happyGradient = gradient(image("gradient"), 0)
val sadGradient = gradient(image("gradient"), 1)

generate("happy_gradient_mapped", gradientMap(happy, happyGradient))
generate("sad_gradient_mapped", gradientMap(sad, sadGradient))
```

Or you want to give them a cool hat.

```sad.kts
val hat = image("hat")

generate("happy_with_hat", layer(hat, happy))
generate("sad_with_hat", layer(hat, sad))
```

Fuck it. Let's put all the generated images in one atlas and generate that as well.

```sad.kts
generate("atlas", layer(width = 64, height = 32) {
  add(output("happy"), 0, 0)
  add(output("sad"), 0, 16)
  add(output("happy_tinted"), 16, 0)
  add(output("sad_tinted"), 16, 16)
  add(output("happy_gradient_mapped"), 32, 0)
  add(output("sad_gradient_mapped"), 32, 16)
  add(output("happy_with_hat"), 48, 0)
  add(output("sad_with_hat"), 48, 16)
})
```

<img align="right" src="https://raw.githubusercontent.com/cnedclub/sad/master/docs/example_atlas_2.png"/>
Hopefully this little bit of example showed a hint of what this sad bit of program is capable of. If not, then you are a fucking terrible person and you will never understand the true meaning of Sadness.

<br clear="right"/>

# Script Functions

## `generate`
```kt
fun generate(path: String, canvasOp: CanvasOp, optimization: OptimizationType = defaultOptimizationType): DependencyOp
```

Register the canvas operation for image output. The result of canvas operation, if succeeded, will be written in output. The location of generated file will be: `[OUTPUT]/{path}.png`.

If desirable, image optimization type can be specified for each entry. The following values are available:
* `DefaultOptimization`: Default lossless image optimization algorithm offered by [Pngtastic](https://github.com/depsypher/pngtastic) library. This is the default option.
* `ZopfliOptimization`: Lossless optimization via [Zopfli](https://en.wikipedia.org/wiki/Zopfli) compression algorithm. This option is slowest, but provides highest compression rate.
* `NoOptimization`: Outputs the unoptimized image directly. This option is fastest.

It's hard to pinpoint the exact difference in performance between options, but here's the result I got by running some things.

1. Image filled with one color (16x16):
   ```
   DefaultOptimization : 83 bytes
   ZopfliOptimization  : 82 bytes
   NoOptimization      : 86 bytes
   ```
2. The second example atlas shown above (64x32)
   ```
   DefaultOptimization : 874 bytes
   ZopfliOptimization  : 813 bytes
   NoOptimization      : 971 bytes
   ```
3. The second example atlas shown above, upscaled (256x128)
   ```
   DefaultOptimization : 1.8 KiB
   ZopfliOptimization  : 1.7 KiB
   NoOptimization      : 3.1 KiB
   ```

Attempting to register a path that has already registered will result in an exception.

This method returns `DependencyOp`. The content of the operation is identical to calling `output(path)`.

## Image
```kt
fun image(path: String): RawImageOp
```

A canvas operation that loads raw PNG images from input file. The location of input file will be: `[INPUT]/{path}.png`.

Failing to read the file, e.g. no file at location, insufficient permission, etc. will result in an operation failure.

The dimension of the canvas produced is identical to the dimension of PNG file.

## Fill
```kt
fill(color: Color, width: Int? = null, height: Int? = null): ColorFillOp
```

A canvas operation that creates a canvas filled with one color.

If `width` or `height` is unspecified, this operation produces dynamically sized canvas based on fallback dimension provided by parent operation. If the dimension can't be resolved, it will result in an operation failure.

## Output
```kt
output(path: String): DependencyOp
```

A canvas operation that references to a generated image. Using this canvas operation on other operation creates _dependency_, that is, the output of the latter operation is _dependent_ on the result of former operation.

_Sad_ keeps track of dependency graph during operation. If a canvas operation tries to create circular dependency, or create dependency on itself, it will result in an operation failure.

The dimension of the canvas produced is identical to the output.

Result of `generate(path, ...)` is identical to the result of `output(path)`.

## Region
```kt
region(
    source: CanvasOp,
    xOffset: Int,
    yOffset: Int,
    width: Int? = null,
    height: Int? = null
): RegionOp
```

A canvas operation that represents a certain section of the child operation. This operation will produce canvas containing sub-area of the child operation, cropped from [`xOffset` ~ `xOffset + width`] [`yOffset` ~ `yOffset + height`].

Attempting to create a region outside of canvas's bounds will result in an operation failure.

If `width` or `height` is unspecified, this operation produces dynamically sized canvas based on fallback dimension provided by parent operation and the result of child operation. If dimension can be resolved, fallback dimension of child operation will be: [`width + xOffset`, `height + yOffset`].

## Tint
```kt
fun tint(target: CanvasOp, color: Color): ColorTintOp
```

Apply color tint to the result of child operation `target`. The color tint is applied with simple multiplication.

The dimension of the canvas produced is identical to the dimension of child operation's result. Fallback dimension values provided to this canvas operation will be passed directly to the child operation.

Note that the color multiplication can be reproduced with `layer` operation with specific blend mode:
```sad.kts
// results in same output
tint(canvasOp, tint)
layer(fill(tint), canvasOp, srcBlend = DstColor, dstBlend = Zero)
```

Although, due to the different behavior on dynamic sizing, both operations can produce different result:

* `tint` operation always produces canvas with dimension identical to `canvasOp`, and the fallback dimension is passed to child operation.
* `layer` operation assumes a fixed dimension, isolated from child operation; if it can't resolve the dimension, it will result in an operation failure.

Despite these shortcomings, `layer` operation can be utilized on more complex use cases, such as applying another image as a tint.

## Layer
```kt
fun layer(
    vararg entries: CanvasOp,
    equation: BlendEquation = BlendEquation.Add,
    srcBlend: BlendFunc = BlendFunc.SrcAlpha,
    dstBlend: BlendFunc = BlendFunc.OneMinusSrcAlpha,
    width: Int? = null,
    height: Int? = null
): LayerOp

fun layer(
    vararg entries: CanvasOp,
    equation: BlendEquation,
    srcColor: BlendFunc,
    dstColor: BlendFunc,
    srcAlpha: BlendFunc,
    dstAlpha: BlendFunc,
    width: Int? = null,
    height: Int? = null
): LayerOp

inline fun layer(
    equation: BlendEquation = BlendEquation.Add,
    srcBlend: BlendFunc = BlendFunc.SrcAlpha,
    dstBlend: BlendFunc = BlendFunc.OneMinusSrcAlpha,
    width: Int? = null,
    height: Int? = null,
    builder: LayerBuilder.() -> Unit
): LayerOp

inline fun layer(
    equation: BlendEquation,
    srcColor: BlendFunc,
    dstColor: BlendFunc,
    srcAlpha: BlendFunc,
    dstAlpha: BlendFunc,
    width: Int? = null,
    height: Int? = null,
    builder: LayerBuilder.() -> Unit
): LayerOp

class LayerBuilder {
    fun add(op: CanvasOp, xOffset: Int = 0, yOffset: Int = 0): Unit
}
```

A canvas operation that combines multiple child operations into one canvas. Each layer is laid out from _reverse_ registration order; i.e. the last entry is drawn first, then the second last, and so on. As a result, the first entry gets placed on the front (on default alpha compositing behavior) and the other layers are drawn on the back side.

Each layer can have x and y offset value, which determines the position of the element in the resulting canvas; if you want to specify layer offset, use the builder method. Otherwise, you can use varargs method.

Despite the fact that 98% of the human species, including the author of this project, cannot comprehend what the fuck the blending functions are doing, the layer operation is implemented using OpenGL's [Blending equation](https://www.khronos.org/opengl/wiki/Blending). The default blend operation performs standard alpha compositing, but if you want specific kind of effects, then you can tweak the blend parameters to produce desired result.

If `width` or `height` is unspecified, this operation produces dynamically sized canvas based on fallback dimension provided by parent operation. If dimension cannot be resolved, it will result in an operation failure.

Possible values of blend equation are:
* `Add`
* `Subtract`
* `ReverseSubtract`
* `Min`
* `Max`

Possible values of blend function are:
* `Zero`
* `One`
* `SrcColor`
* `OneMinusSrcColor`
* `DstColor`
* `OneMinusDstColor`
* `SrcAlpha`
* `OneMinusSrcAlpha`
* `DstAlpha`
* `OneMinusDstAlpha`

For details, contact your local OpenGL tutorials.

## Gradient Map
```kt
fun gradientMap(
    target: CanvasOp,
    gradient: GradientProvider,
    gradientMapChannel: String = "RGB",
    outputChannel: String = "RGBA",
    rescale: Boolean = true
): GradientMapOp
```

A canvas operation that applies gradient mapping to the child operation.

During the operation, each pixel of child canvas is mapped to a scalar value in range of [`0` ~ `1`], then processed with the gradient to determine the resulting color.

`gradientMapChannel` determines which color channel should be used while mapping color to scalar value. The scalar value is equal to the average of each channel's corresponding values.

For example, on a color `#FF8000` with alpha `1.0`:
* The scalar value for channel `R` is `1.0`.
* The scalar value for channel `G` is (roughly) `0.5`.
* The scalar value for channel `B` is `0`.
* The scalar value for channel `A` is `1`.
* The scalar value for channel `RGB` is (roughly) `0.5`.

If `gradientMapChannel` does not contain alpha channel, transparent pixels (Alpha value of `0`) are excluded from gradient mapping.

Note that this logic can create discrepancy between scalar value and perceived brightness. As such, it is recommended to use grayscale image as gradient map template.

`outputChannel` determines which color channel should be mapped with gradient color. For example, using `R` as output channel only maps red channel in resulting canvas.

`rescale` is an option to re-scale scalar values of pixels to fit the whole gradient. After scalar mapping, if `rescale` is enabled, all scalar values are linearly mapped to the scale where minimum scalar value becomes `0.0` and maximum scalar value becomes `1.0`. If there are only one scalar value, `rescale` option does nothing.

The dimension of the canvas produced is identical to the dimension of child operation's result. Fallback dimension values provided to this canvas operation will be passed directly to the child operation.

### Texture Gradient
```kt
fun gradient(
    texture: CanvasOp,
    index: Int,
    direction: GradientDirection = GradientDirection.LeftToRight
): TextureGradientProvider
```

A texture gradient.

A "gradient texture" is a 1 pixel wide strip of gradient. On load, each pixels in the strip is mapped to equal distance, then the colors are linearly mapped to produce the gradient.

A gradient texture can have multiple gradients, by using `index` points as discriminator. For horizontal gradients, the `index` works as an X offset. For vertical gradients, the `index` works as a Y offset.

It is possible to set direction of the gradient. By default the texture gradient is read from left to right - means the scalar value `0.0` is mapped to the leftmost color and `1.0` is mapped to the rightmost color. Possible values of `direction` property are:
* `LeftToRight` (Default)
* `RightToLeft`
* `TopToBottom`
* `BottomToTop`

### Code-Generated Gradient
```kt
inline fun gradient(
    builder: SimpleGradientBuilder.() -> Unit
): SimpleGradient

class SimpleGradientBuilder {
    fun add(point: Float, color: Color)
}
```

Build a gradient from code.

Simple gradients consist of _color points_ - a scalar value mapped with specific color. Color of the gradient at the specific scalar value is equal to specific color. For scalar value that isn't mapped to any colors, the color is equal to linear interpolation between two adjacent color points.

Trying to add two colors on same point, as well as trying to add a color on point outside of range (`0.0` ~ `1.0`), will throw an exception.

## Transform
```kt
inline fun transform(
    target: CanvasOp,
    outOfBoundsFill: OutOfBoundsFill = OutOfBoundsFill.Fill(Color.Transparent),
    width: Int? = null,
    height: Int? = null,
    transform: MutableTransform.() -> Unit
): TransformOp

class MutableTransform : Transform {
    fun translate(x: Float, y: Float)

    fun scale(factor: Float): Unit
    fun scale(x: Float, y: Float): Unit

    fun flipX(): Unit
    fun flipY(): Unit

    fun rotate(degrees: Float): Unit

    fun shear(x: Float, y: Float): Unit

    fun append(transform: Transform): Unit
    fun append(
        m00: Float, m01: Float, m02: Float,
        m10: Float, m11: Float, m12: Float,
        m20: Float, m21: Float, m22: Float
    ): Unit
}
```

A canvas operation that applies affine transformation to the child operation.

If one or more dimensions are not specified, the canvas operation is automatically sized to match the result of transformation.

`outOfBoundsFill` determines what should be drawn in the area not covered by transformed image. The following modes are available:
* <img align="right" src="https://raw.githubusercontent.com/cnedclub/sad/master/docs/clamp.png"/>
  `OutOfBoundsFill.Clamp` stretches the corner pixel of the images to the whole canvas.<br clear="right"/>

* <img align="right" src="https://raw.githubusercontent.com/cnedclub/sad/master/docs/repeat.png"/>
  `OutOfBoundsFill.Repeat` makes the output wrap around the image border, creating a repeating pattern.<br clear="right"/>

* <img align="right" src="https://raw.githubusercontent.com/cnedclub/sad/master/docs/fill.png"/>
  `OutOfBoundsFill.Fill(Color)` fills the area with specified color.<br clear="right"/>

The default option fills the area with transparent color.

## Colors
```kt
class Color {
    val a: Int
    val r: Int
    val g: Int
    val b: Int

    val argb: Int
    val rgb: Int
}
```

`Color` is a representation of ARGB color. All components are capped in range of [`0` ~ `255`].

```kt
fun rgb(rgb: Int): Color
fun rgb(r: Int, g: Int, b: Int): Color
```

A color with specified RGB component, and alpha of `1.0`. Values outside of range (`0` ~ `255`) will be capped.

```kt
fun argb(argb: Long): Color
fun argb(a: Int, r: Int, g: Int, b: Int): Color
```

A color with specified ARGB component. Values outside of range (`0` ~ `255`) will be capped.

```kt
Color.Transparent // argb(0, 0, 0, 0)
Color.Black // rgb(0, 0, 0)
Color.White // rgb(255, 255, 255)
```

There are a few predefined colors as well, which is listed on [this page](https://github.com/gurumirum/sad/wiki/List-of-Named-Colors).

```kt
Color::fromString(string: String): Color
Color::tryParse(string: String): Color?
```

Parse a color from string. If the parsing fails, `fromString` throws an exception, while `tryParse` returns `null`.

There are various type of inputs that can be parsed to color. All of them accepts optional color marking (`#`) at the start.
* `(#)N` -> `rgb(NN, NN, NN)`
* `(#)Nn` -> `rgb(Nn, Nn, Nn)`
* `(#)RGB` -> `rgb(RR, GG, BB)`
* `(#)ARGB` -> `argb(AA, RR, GG, BB)`
* `(#)RrGgBb` -> `rgb(Rr, Gg, Bb)`
* `(#)AaRrGgBb` -> `argb(Aa, Rr, Gg, Bb)`

Any other configuration of inputs will result in failure, including color names like `black`.

## Default Width/Height
```kt
var defaultWidth: Int? = null
var defaultHeight: Int? = null

defaultWidth = 32   // make the script generate 32x16 textures by default
defaultWidth = null // un-sets the width to default value of 16
```

Set default dimension for images generated. If not specified, `16` will be used for both width and height.

Trying to set width or height below `0` will result in an exception.

## Default Optimization Type
```kt
var defaultOptimizationType: OptimizationType = DefaultOptimization

defaultOptimizationType = ZopfliOptimization
defaultOptimizationType = NoOptimization
```

Specifies default optimization type for all entries.

Note that setting this variable does not affect previously registered operations.

## Echo
```kt
fun <T : Any?> echo(t: T): T
```

A function that prints and returns `t`.

# Command Line Arguments
* `--input=<PATH>`: Specifies the input directory. Must exist and be readable. If unspecified, current directory will be used.
* `--output=<PATH>`: Specifies the output directory. If unspecified, `[INPUT]/out` will be used.
* `--config=<PATH>`: Specifies the config file. If unspecified, `[INPUT]/config.sad.kts` will be used.
* `--cache=<PATH>`: Specifies the cache file. If unspecified, `[OUTPUT]/.cache` will be used.
* `--ignore-cache`: Flag to ignore preexisting cache and write all outputs. `--use-cache` to disable the flag.
* `--no-output-cache`: Flag to disable cache output. `--output-cache` to disable the flag.
  Note that, while using this flag, generated files cannot be tracked. Thus on consecutive runs the outdated files might not be removed.
