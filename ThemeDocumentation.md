# Theme Documentation
 all GUI elements support "style" (some like a css)

```json
{
  "components": {           /// root for all
    "default": {},          /// default (null obj)
    "button_style": {},     /// button style
    "slider_style":{},      /// slider style
    "checkbox_style":{}     /// checkbox style
  }
}
```
basic button have 
```json
{
  "default": {          /// name of style
    "name": "default",  /// name for inside debuging
    "colors": {
      "text": {                         /// color of text
                                        /// int 0-255 in RGBA format
        "idle":       [R, G, B, A],     /// idle color
        "hover":      [R, G, B, A],     /// hover color (when mouse is over)
        "active":     [R, G, B, A],     /// active color (when mouse is pressed)
        "disabled":   [R, G, B, A]      /// disabled color (when button is disabled)
      },
      "background": {
        /// same state
      },
      "outline": {
                /// same state
      }
    },
      "outline_thickness" : -1,   /// outline thickness (-1 = 1px outline inside)
        "text": {                   /// variables for text
        "font": "default",      /// name of font (default = use default font included in game)
      "font_size": 40         /// font size
    }
  }
}
```
### example for button_style
```json
{
  "name": "default",
  "colors": {
    "text": {
      "idle": [255, 255, 255, 255]  // white text
    },
    "background": {
      "idle": [100, 100, 100, 255]  // gray background
    }
  }
}
```

```json
{
  "button_style": {
    "transperent":{
      "name": "transperent",     //name of style
      "colors": {
        "text": {
          "idle": [255, 255, 255, 255]    // white text
        },
        "background": {
          "idle": [0, 0, 0, 0]  // transperent background
        },
        "outline": {
          "idle": [0, 0, 0, 0] // transperent outline
        },
       "outline_thickness" : -1
      }
    }
  }
}
```
## special 
### outline_thickness
- `outline_thickness` - thickness of outline (default = -1)
- `outline_thickness = -1` - 1px outline inside
- `outline_thickness = 0`  - no outline
- `outline_thickness = 1`  - 1px outline outside
### font
- `default` -  use default font included in game
- `name_font` - use custom font included in appfolder/mods/fonts

## types of Buttons
1. **default** - Standard button
2. **apply** - Confirm button (green)
3. **cancel** - Cancel button (red)
4. **dropdown** - Dropdown list (also a button)
5. **delete** - Delete button (very red)
6. **slot** - Inventory slot
7. **tab** - Tab button
8. **hide_btn** - Hide button
9. **selector** - Select button
10. **pause** - Pause button
11. **editor** - Editor button
12. **tool** - Tool button

## recomendations for files
```
styles/
├── style.json       # main style file
├── dark.json        # dark theme of style
├── light.json       # light theme of style
└── custom/          # custon styles
    ├── theme1.json  # custom theme 1
    └── theme2.json  # custom theme 2
```