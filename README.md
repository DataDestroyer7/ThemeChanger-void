# ThemeChanger-void
Building
--------
Clone `void-packages` and bootstrap:
`$ git clone https://github.com/void-linux/void-packages`
`$ cd void-packages`
`$ ./xbps-src binary-bootstrap`

Clone this repository and copy the `ThemeChanger-void/srcpkgs/ThemeChanger` folder
into `void-packages/srcpkgs`, then run:
`$ ./xbps-src pkg ThemeChanger`

Lastly, install with:
`$ xbps-install -R hostdir/binpkgs ThemeChanger`
