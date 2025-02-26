# Widgets

Widgets are elements that are placed on barik. For example: time, battery indicator.
The `widgets` section in the configuration is responsible for widget settings. You can configure the displayed widgets using `displayed` property in the desired order. Widgets can be duplicated and customized individually using `= {}` construction if needed (see the commented-out `default.time` example).

```toml
[widgets]
displayed = [ # widgets on menu bar
    "default.spaces",
    "spacer",
    "default.nowplaying",
    "default.network",
    "default.battery",
    "divider",
    # { "default.time" = { time-zone = "America/Los_Angeles", format = "E d, hh:mm" } },
    "default.time",
]
```

## Default widgets

### Spaces (`default.spaces`)

<img width="545" alt="SCR-20250226-lzdk" src="https://github.com/user-attachments/assets/648387bb-d428-4462-bdec-16ad41ff4566" />

A widget that uses yabai or aerospace to display the current spaces, windows within them, as well as the currently active window and space.
Clicking on an application icon changes the focus to that window.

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
### Spacer (`spacer`)

<img width="954" alt="image" src="https://github.com/user-attachments/assets/1e8702ec-7b43-4483-87af-0c28cd534afe" />

An auxiliary widget that creates empty space between the widgets it is placed between.

### Now Playing (`default.nowplaying`)

<img width="187" alt="SCR-20250226-meih" src="https://github.com/user-attachments/assets/c0fcf3a6-b7fa-4e9c-9ae4-d425d70f5570" />

A widget that displays the currently playing song. Supports the following services:

1. Spotify (requires the desktop application)
2. Apple Music (requires the desktop application)

Create an issue so we can add your favorite music service: https://github.com/mocki-toki/barik/issues/new

### Wifi/Ethernet indicator (`default.network`)

<img width="42" alt="SCR-20250226-mepu" src="https://github.com/user-attachments/assets/b9baf1d7-5f88-4ef4-8b94-2f7fab96cb71" />

A widget that appears when successfully connected to the internet via WiFi or Ethernet.

### Battery (`default.battery`)

<img width="59" alt="SCR-20250226-meud" src="https://github.com/user-attachments/assets/12fa0b10-cba9-4849-9166-b0c3e60fa3d4" />

A widget that displays the current battery charge.

#### Configuration
```toml
[widgets.default.battery]
show-percentage = true
warning-level = 30
critical-level = 10
```
### Divider (`divider`)

<img width="30" alt="SCR-20250226-meyx" src="https://github.com/user-attachments/assets/8dfe6e10-b249-4ee2-b0a2-f0b3dd0eeb00" />

An auxiliary widget that creates a visual separation between widgets.

### Time (`default.time`)

<img width="114" alt="SCR-20250226-mfba" src="https://github.com/user-attachments/assets/9d6f3db7-e310-4ec7-89d9-da130eae23f8" />

A widget that displays the current time in the specified format. It also displays the nearest event for today if this feature is enabled in the configuration.

#### Configuration
```toml
[widgets.default.time]
format = "E d, J:mm"
calendar.format = "J:mm"

calendar.show-events = true
# calendar.allow-list = ["Home", "Personal"] # show only these calendars
# calendar.deny-list = ["Work", "Boss"] # show all calendars except these
```

## Third-party widgets

The Extension API is in development; you can suggest your ideas to help with the implementation: https://github.com/mocki-toki/barik/issues/44