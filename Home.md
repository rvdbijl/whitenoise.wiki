Welcome to the whitenoise wiki!

This is used on a Linux machine that has a rotated (portrait) monitor. To make sure the touch is correct, this is the setting to change in Linux Mint
`xinput set-prop "touch id"  --type=float "Coordinate Transformation Matrix" 0 1 0 -1 0 1 0 0 1`

The ID for the touch screen can be found by just running xinput

