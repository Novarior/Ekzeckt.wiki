# Theme Documentation
 all GUI elements support "style" (some like a css)

```json
{
    "components": {            /// root for all
        "default": {},         /// default (null obj)
        "button_style": {},    /// button style
        "slider_style":{},     /// slider style
        "checkbox_style":{}.   /// checkbox style
}
```
basic button have 
```json
            "default": {
                "name": "default",
                "colors": {
                    "text":{
                                      /// int 0-255 in RGBA format
                        "idle":       [R, G, B, A], /// int 0-255 in RGBA format
                        "hover":      [R, G, B, A],
                        "active":     [R, G, B, A],
                        "disabled":   [R, G, B, A],
                    },
                    "background":{
                       /// same data
                    },
                    "outline":
                    {
                        /// same data
                    }
                },
                "outline_thickness" : -1,
                "text": {
                    "font": "default",
                    "font_size": 40
                }
            
```