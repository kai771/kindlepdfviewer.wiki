# Known bugs and features

**- If you have earlier version than Librerator R1 installed**, please delete it before installing Librerator R1 (on your Kindle, delete Librerator folder). There are some changes in config files, and if you have old version of them, Librerator R1 will fail to start.

**- bug: line spacing setting does not work for .epub**
It actually works on .epub, just not on all .epub. I don’t know why it doesn’t work on some of the .epub, but since it doesn’t work on same .epub in Cool Reader 3, I can only assume it’s some issue with CREngine. Nothing I can do about it.

**- bug: left prev/next page don't work in CREReader - reported by Iñigo**
I’m to blame for this. This is especially annoying for all the lefties out there. It will most definitely be fixed in R2 release (if I get to it), but in the meantime, you can find the patch [here](http://www.mobileread.com/forums/showpost.php?p=2374319&postcount=48), or, if you prefer, [here](https://github.com/kai771/kindlepdfviewer/commit/2bdafe12055958953727e2b83295864f139b35bd)

**- bug: in CREReader: fw_up does prev_page until the start of section, the other fw_* do nothing - reported by Iñigo**
fw keys are used for panning. Fw_up/fw_down are meant to only be used in scroll mode. I forgot to do a check for scroll mode and disable them in page mode, hence some behaviour (like moving to previous page on fw_up). I consider this really low priority. I’ll probably fix it in the next R2 release (if I get to that). Please use fw_up/fw_down in scroll mode only.

**- feature: it should be a "bookmark deleted" message - requested by Iñigo**
I think waiting on “bookmark deleted” dialog would be annoying, especially since the user can clearly see that deleted bookmark disappeared under the cursor.

**- bug: with "ScreenKB - Home -> exit Librerator", in "book", it closes book if started by Kite - reported by Iñigo**
I don’t know why this happens, and since I don’t have K4NT, it’s hard for me even to try to fix it (even if I knew where to begin). Please use ScreenKB-Home-ScreenKB-Home to exit, or use Menu/Exit Librerator.

**- bug: if started from Kite, device will be unable to go to sleep - reported by Iñigo**
At first I thought that, similar to previous item, it might be caused by some incompatibility between Librerator and Kite. Now I think that it might be that K4NT handles going to sleep in a diffrent way from K3. I don't have K4NT, so I'm unlikely to fix this. If someone sends me the patch, I'll be glad to include it in the next release. However, I consider this low priority. Simply exit Librerator when you're not using it.

**- bug: with "ScreenKB - Home -> exit Librerator", in "last documents", it does nothing - reported by Iñigo**
**(on K3, Alt-Home won’t work either in “last documents”)**
This is my fault, forgot to add the commands. However, I consider it a really low priority. I’ll probably fix it in the R2 release (if I get to that). Please use Back-ScreenKB-Home in “last documents” to exit Librerator. (or Back, then Alt-Home on K3).

**- feature: configurable margins - requested by mayabtlalo, Iñigo**
I'm not really familiar with crengine api. If someone finds the needed functions and documents them, I might be able to add it to Librerator. However, I myself find the margins just right though. Really low priority.

**- feature: fw_left, fw_right turn -10/+10 pages - requested for by Iñigo**
I don’t think many people would use it, but I might add it in the R2 release (if I get to that). If you're impatient, you can use this [dirty hack](http://www.mobileread.com/forums/showpost.php?p=2376004&postcount=56).

**- feature: option to customize crereader header font size - requested by Iñigo**
I don’t think this is really needed, so I have no plans to add it for now. Try using different font. Tigran123 thinks that ideal font for this is Arial Narrow, but I can’t distribute that font. Default is Droid Sans Fallback, in order to support the highest amount of languages possible. You can add any font you like from your pc/mac to librerator/fonts folder on your Kindle.

**- feature: a key shorcut to toggle crereader header on and off on K4NT - requested by Iñigo**
I plan to add defaults.lua option to enable you to use Home to toggle crereader header instead of Info in R2 release (if I get to that). However, there is an issue with crereader header toggling (read next item)

**- feature: toggling crereader header on/off will cause reading position to drift backwards**
Because of the way how crengine handles representation of files in page mode, drift is unavoidable. It might be possible to do a workaround that would possition you at the same spot when you turn on, and then immediatelly turn off header, but it’s not that simple and I have no plans of fixing it for now. Compared to pdf/djvu files, you don’t lose anything if you keep header always on in epub/fb2/mobi files, but if it really bothers you, try using info instead of crereader header.

**- feature: quick key shortcut for "enter" to avoid moving cursor to the "Ent" button? Home would be good. - requested by Iñigo**
You can move cursor all the way up and press fw_press. Although I agree that Home would be better, I think that this is good enough. (too lazy to change)

**- bug: when you change font, font size, or line spacing, some Table of Content might not be usable** (you’ll get “External links unsupported” message when you click on them, although ToC entry is not an external link). This is my fault, and I’ll probably fix it in R2 release (if I get to that). However, this is easily fixable by closing the document and opening it again. I don’t suppose anyone would constantly change font/font size/line spacing. One would usually set it once, and then proceed to read. Therefore, low priority.

**- feature: when opening Librerator, I’d like it to open my last book**
This is actually present in KPV, and I removed it from Librerator wanting to simplify it. It is my opinion that only a few power users would use this, and that they would know how to add this by themselves. But, just in case someone needs it, you can find instructions [here](http://www.mobileread.com/forums/showpost.php?p=2374613&postcount=49).

**- bug: when started from Kite Librerator - last file, closing document closes Librerator too - reported by by Iñigo**
Actually, this hapens whenever you start Librerator with opening last document - no matter if you use Kite, Launchpad or SSH. It's a feature inherited from KPV, and seems it's been deliberate. It will be fixed in the R2 release (if I get to that). If it really bothers you, you can find the patch [here](https://github.com/kai771/kindlepdfviewer/commit/93e09754ec3ee7dcb0fbc552045612559c2e9986). 