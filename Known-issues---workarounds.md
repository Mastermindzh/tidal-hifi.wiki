# 1. White last.fm login page

Tidal-hifi uses Electron's sandboxing features- for improved security.
This does, however, cause last.fm to be unavailable during regular operation.
The workaround is rather simple:

1. Disable the sandbox when running Tidal (`tidal-hifi --no-sandbox`)
2. Login and connect Last.fm
3. Restart Tidal-hifi without the `no-sandbox` flag (`tidal-hifi`)

# 2. Tidal-hifi can't launch / browser incompatible

Tidal-hifi will sometimes refuse to play any song or give a warning about the browser being incompatible.
Unfortunately this seems to be an issue with `listen.tidal.com` and as such is unfixable for us.
To fix it make sure you have the latest version of tidal-hifi and just restart the app.

Here are some useful issues about this:

- [#147](https://github.com/Mastermindzh/tidal-hifi/issues/147)