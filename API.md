# API
sorted by modules and files

## rendertext (rendertext.lua)
```lua
renderUtf8Text(buffer, xpos, ypos, face, facehash, text, kerning)
```
Draw text, start from point (xpos, ypos).


## fb (einkfb.c)
```lua
fb:refresh(fxtype, xpos, ypos, width, height)
```
Refresh (update) a given area of the screen, specify by (xpos, ypos, width and height). The screen will remain the unchanged unless you call this function.