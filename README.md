# TECH EMOJI

20 emojis of tech memes.

![20-emojis](./out.PNG)

# CREDITS

Font

This project uses [Yusei Magic](https://github.com/tanukifont/YuseiMagic),
licensed under the [SIL Open Font License 1.1](https://openfontlicense.org).

Tool

Inkscape

# LICENSE

These emojis are released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

# dev notes

generate the header iamge.

```sh
magick ./emoji-png/*.png -compose Copy -bordercolor '#222' -border 2 miff:- | magick montage - -tile 5x -geometry +0+0 -background none out.PNG
```

