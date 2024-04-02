Welcome to the sad wiki! In this wiki I am going to talk about what this sad program is, how to make your life 420% more miserable using this program, and else!

## What the fuck is this shit???
The main purpose of this program is to generate textures, using a script and a bunch of input files.

<img align="left" src="https://raw.githubusercontent.com/cnedclub/sad/master/docs/example_atlas.png" width=128/>
Let's say you have this texture atlas, consisting of 2 16x16 sections. The top fella is called "happy" and the bottom one is called "sad".

Now, let's say you want to split this atlas apart and save both "happy" and "sad" with corresponding filename. Although normal people would boot up a competent image edition software to manually crop and save each of them, but you're not normal. You're special. And a special person such as you should be accompanied by a special kind of tool. A special solution for a special person, with special needs.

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
generate("sad_with_hat", layer(hat, happy))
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

## Command Line Arguments
Look at the code lol idk (TODO)

## Script Functions
Look at the code lol idk (TODO)
