Popup is a feature in barik that lets you open an extended and interactive view of a widget by simply clicking on it. This functionality is available for the following widgets: Now Playing, Network, Battery, and Time (Calendar). Each popup is configured as a sub-section within the corresponding widget’s configuration, using the system name of the widget appended with .popup.

Some popups support several view variants (for example: box, vertical, horizontal). To manage them, hover mouse cursor over the bottom right corner of the popup.

<img width="198" alt="SCR-20250226-mrkp" src="https://github.com/user-attachments/assets/2dbd2f05-a6fc-4762-adf7-4b86c0d46489" />

The display option can also be configured in the settings (refer to the specific popup description for details).

# Default Popups

## Now Playing Popup (default.nowplaying.popup)

<img width="405" alt="SCR-20250226-mmqw" src="https://github.com/user-attachments/assets/38100507-32e5-4501-bddc-46532740f5f5" />
<img width="405" alt="SCR-20250226-mmqw" src="https://github.com/user-attachments/assets/79f58da5-d9e1-4a04-89c5-2b563d226353" />

When you click on the Now Playing widget, the popup provides a detailed view of the currently playing track.

### Configuration
```toml
[widgets.default.nowplaying.popup]
view-variant = "vertical"    # sets the popup layout (vertical, horizontal)
```

## Wifi/Ethernet Indicator Popup (default.network.popup)

<img width="378" alt="SCR-20250226-mpjw" src="https://github.com/user-attachments/assets/76ca5094-f02d-4e26-b47c-531471d68e2e" />

Displays detailed data about the current connection.

## Battery Indicator Popup (default.battery.popup)

<img width="397" alt="SCR-20250226-mppn" src="https://github.com/user-attachments/assets/9a241f44-eff3-46c3-90bd-b717084c9461" />

Displays battery charge. In the future, it will show the charge of other devices, such as an iPhone, headphones, or a wireless mouse.

## Calendar Popup (default.time.popup)
<img width="400" alt="SCR-20250226-mogd" src="https://github.com/user-attachments/assets/6cc470e1-75e1-47a1-b9a7-1c742393478d" />
<img width="406" alt="SCR-20250226-moje" src="https://github.com/user-attachments/assets/68c91e64-2064-455c-b23e-daf6ccc3471f" />
<img width="606" alt="SCR-20250226-moje" src="https://github.com/user-attachments/assets/2a5ebbbf-992b-4de1-bc47-563b3ed7b851" />

The Time widget can display additional details, such as calendar events, in an extended view when activated.

### Configuration
```toml
[widgets.default.time.popup]
view-variant = "vertical"    # sets the popup layout for an extended view of time and calendar details
```

# Third-party popups

The Extension API is in development; you can suggest your ideas to help with the implementation: https://github.com/mocki-toki/barik/issues/44