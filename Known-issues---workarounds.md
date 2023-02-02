# 1 -  White last.fm login page

Tidal-hifi uses Electron's sandboxing features- for improved security.
This does, however, cause last.fm to be unavailable during regular operation.
The workaround is rather simple:

1. Disable the sandbox when running Tidal (`tidal-hifi --no-sandbox`)
2. Login and connect Last.fm
3. Restart Tidal-hifi without the `no-sandbox` flag (`tidal-hifi`)