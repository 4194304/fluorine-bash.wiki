If replace.sh is not working correctly, window borders, window snapping, and right click desktop menus may not work properly.

### High contrast (fallback theme) being shown
The fallback theme has a very contrasted nature to it, in the sense that it lets the user know that something is wrong.

If this theme is shown, use [replace.sh](https://github.com/4194304/fluorine/wiki/Internal-interface-scripts-called-by-setinterface.sh) to set the Openbox theme properly.

If attempting to scale Fluorine still yields this theme, update Fluorine or create an issue on the matter.

### Blue theme (Clearlooks)
If you see a theme with blue window buttons, you have likely entered an invalid number into setinterface.sh.

To fix this, go into the directory `~/.fluorine/openbox`, and open the file with your text editor of choice.

Keep the window open, copy the contents of the file to clipboard, and open `~/.config/openbox/rc.xml`. With the window still open, scroll down in the file until you see these lines of text:
`</placement>`
and
`<desktops>`.

Copy what was on your clipboard between those two lines of text, and run `openbox --configure`.