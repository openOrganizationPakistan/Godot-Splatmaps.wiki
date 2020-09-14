# Welcome to the Godot-Splatmaps wiki!

## What are splatmaps?
Splatmap is a simple image only containing only solid Red Green Blue and/or alpha colors 

## What the code does?
It takes splatmap extrace easch color chanel individually and appply the complete PBR texture(given by user) to individual area of splatmaps.
not only that it also takes one subsplatmap to apply to splatmap for enhanced vissuals and Optimizations.

### Requirements for this to use
Godot Splatmaps is actually a shader which takes several parameters to apply to the model's surface below are pre-requisites:
`Godot engine,
properly UV unwraped model,
sense of understanding knowledge,
correct splatmap and a noisy splatmap for minor details if required,
textures to apply,
if you dont understand this project is to help you understand all of this 
it takes two splatmaps
`major
 sub_splatmap`
sub_splatmap's textures are applied to major's red area only for now but I am looking forward to enhance the functionality. But you can easily get arround by tinkering with the code its pretty self explainatory and no code is removed its just commented so that not only I but also others can understand how I achieved it and what is disabled and what are alternative equations.

actual image on terrain
![original texture on terrain](https://drive.google.com/file/d/18wLPCZLeWyQlp5BT0r6xpFo7E8fvv6iv/view?usp=sharing)
changing the resolution values numbers to some what high like 50 we get
![15 sub-tex and 50 tex resolution](https://drive.google.com/file/d/1qb4A-nGhzcUXUQ8Zh5bM9xz4e0skijzK/view?usp=sharing)
more images are:
![](https://drive.google.com/file/d/1cRqH9LcdLYWRwEK8zdPIS8fBqu-EAadc/view?usp=sharing)
