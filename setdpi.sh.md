setdpi.sh is a script called by [setinterface.sh](https://github.com/4194304/fluorine/wiki/setinterface.sh) to handle GTK and X11 DPI scaling.

### Syntax:
`setdpi.sh $1 $2`

$1 represents the Xresources scale (Xft.dpi), meanwhile $2 represents the GTK scale factor.

Both inputs should be in integer form (375% scale would be 375).