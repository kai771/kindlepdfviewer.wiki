# User Guide for kindlepdfviewer

## Features

## Settings
Currently, every settings file can be edited with any text editors, from notepad to Emacs/Vim. Setting files use **Lua** syntax, so remember to add a `,` to the end of every entry.

### Reader settings
Reader settings are stored in `.reader.kpdfview.lua` under `kindlepdfviewer` folder. kindlepdfviwer supports following setting entries for reader:

* `lastfile`:
The last file you open. If you run kindlepdfviewer in command line without any arguments, it will open this file.

* `cfont`:
The font for content display. Now we have 14 built in fonts. For details, please refer to `fontchooser.lua`.

* `pan_overlap_vertical`:
The overlap you gain when panning vertically. Default is 30.

* `cache_max_memsize`:
The maximum memory usage for caching. The larger you set, the more pages will be cached while reading. Default to 1024*1024*5 (5mb).

* `cache_max_ttl`:
The maximum time to live for each cache entry. The larger you set, the more pages will be cached while reading. Default to 20.

There is also muPDF memory limit which is currently hard-coded to 64M, see https://github.com/hwhw/kindlepdfviewer/issues/79

#### example for .reader.kpdfview.lua:
```lua
-- we can read Lua syntax here!
return {
	["cache_max_memsize"] = 5242880,
	["cache_max_ttl"] = 20,
	["lastfile"] = "/mnt/us/documents/test.djvu",
	["cfont"] = "sans",
        ["partial_refresh_count"] = 5,
	["pan_overlap_vertical"] = 30
}
```

### Book settings
Each opened book will have a setting file called `name_of_the_book.kpdfview.lua`. You can edit these files to change the settings.