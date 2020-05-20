DoodleBox works on Android. This has a few quirks. You'll need a keyboard that has arrow keys so you can navigate the file. I've been using [Codeboard](https://play.google.com/store/apps/details?id=com.gazlaws.codeboard).

In theory it should work on iOS as well, but I don't own an iOS device so I haven't tested it.

Löve doesn't (as far as I know) have any way to know what part of the screen the keyboard takes up, to account for it there's a "safe height" variable which you can set with `setSafeHeight(height)`. You can also set the font size with `fontSize(pt)`.