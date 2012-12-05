This page is to serve as tips for some useful but not easy to find features.

## Shift-X usage
[Reference](https://github.com/hwhw/kindlepdfviewer/issues/457#issuecomment-9519967)
You can define crop box for odd and even pages of pdf with Shift-X.

1. Press A to see the full page
1. Press Shift-X and set the boundaries (top-left and bottom-right) of the bbox appropriately. Note you can use the keyboard shortcut to select some position directly instead of keep moving cursor.
1. Press Next to go to the next page.
1. Press Shift-X and do the same for this page also.
1. Press Prev to go back to the previous page (assuming that is where you want to start reading).
1. Press Shift-S and enjoy reading. This is "fit content-width" mode, so the screen area will be used fully. When you finished reading on current screen, press page down will bring to the remaining part of current page, and that part can be less than one screen which is normal. There is feature suggestion on "scroll mode" which will connect next page to the remaining part of current page, but that is not easy to implement right now.

## Jump in last documents list
[Reference](https://github.com/hwhw/kindlepdfviewer/issues/508)
In other part of kpv user can often jump to certain position of a list directly by pressing keys listed before items of list. This is not available in "Last Documents" (by pressing L in file browser) list because this is a part of file browser which is quite different with other lists.

Though user still have plenty of options to locate an item in "Last Documents" quickly:

1. Press Numbers (Alt-Q... Alt-P) to jump to 10%, 20%,... 0% of the list instantly. Note user can press the first line of keyboard directly without the Alt modifier to input numbers in other places, but Alt modifier is needed in this case.
1. Press s to search, which can filter result quickly.
1. Just press and hold the five way button, the cursor moving speed is fast enough.

 ## Change the margin color

Some user would want to change the color of pdf margin to make the margin box disappear.

Use text editor to open defaults.lua under kpv folder, edit this line and change the value to 0.
`-- background colour: 8 = gray, 0 = white, 15 = black`

`DBACKGROUND_COLOR = 0`
