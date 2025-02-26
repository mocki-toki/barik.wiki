# Widgets

Widgets are elements that are placed on barik. For example: time, battery indicator.

## Default widgets

### Spaces (`default.spaces`)

#### Configuration
```toml
[widgets.default.spaces]
space.show-key = true        # show space number (or character, if you use AeroSpace)
window.show-title = true
window.title.max-length = 50

# A list of applications that will always be displayed by application name.
# Other applications will show the window title if there is more than one window.
window.title.always-display-app-name-for = ["Mail", "Chrome", "Arc"]
```
### spacer
### default.nowplaying


### default.network
### default.battery
### divider
### default.time