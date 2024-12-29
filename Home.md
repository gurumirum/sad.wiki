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

# How to use
To use _sad_, you start with creating _sad_ configuration file. In the working directory, run
```sh
sad init
```
to generate `config.sad.kts` file.


Once you have the configuration file, you can start writing down the operations you want _sad_ to perform. Consult [Configuration API](https://github.com/gurumirum/sad/wiki/Configuration-API) page for more.


After that, run
```sh
sad generate
```
to generate image files. The resulting images will be put in `out` directory, with a cache file to keep track of generated file's contents.

# Command Line Arguments

Below is documentation on each command and its arguments. Note that you can type `--help` or `-h` for the program or any subcommand to see help messages in CLI.

## Init

```sh
sad init
```

Creates a new configuration file. Input path must be an existing directory. Configuration file must be a readable file.

* `--input=<PATH>`: Specifies the input directory. Must exist and be readable. If unspecified, current directory will be used.
* `--config=<PATH>`: Specifies the config file. If unspecified, `[INPUT]/config.sad.kts` will be used.
* `--force`/`-f`: Force the creation of the config file. If this option is specified and the configuration file already exists, it will be overwritten; if this option is not specified, the command will instead abort.

## Generate

```sh
sad generate
```

Reads configuration file, and generates images. Input path must be an existing directory. Output path must be directory or not exist. Configuration file must be a readable file. Cache file must not be directory.

* `--input=<PATH>`: Specifies the input directory. Must exist and be readable. If unspecified, current directory will be used.
* `--output=<PATH>`: Specifies the output directory. If unspecified, `[INPUT]/out` will be used.
* `--config=<PATH>`: Specifies the config file. If unspecified, `[INPUT]/config.sad.kts` will be used.
* `--cache=<PATH>`: Specifies the cache file. If unspecified, `[OUTPUT]/.cache` will be used.
* `--ignore-cache`: Flag to ignore preexisting cache and write all outputs. `--use-cache` to disable the flag.
* `--no-output-cache`: Flag to disable cache output. `--output-cache` to disable the flag.
  Note that, while using this flag, generated files cannot be tracked. Thus on consecutive runs the outdated files might not be removed.
* `--max-compressing-parallel=<int>`: Specifies the maximum number of process usable for image compression. Especially relevant on Zopfli compression method. Must be positive. Default is 4.
