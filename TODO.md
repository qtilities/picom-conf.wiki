# compton-conf options

The following is the list of compton options compared with the ones implemented
in the configurator and in the new picom one.

Empty spaces in tables means missing feature.

```
✓ = Implemented
x = Unimplemented
D = Deprecated
? = Unknown implementation state
! = Changed
+ = Pseudo setting used in configurator to set other values
```

## Picom only (from `next` branch)

| Name                    | Type   | Comment
| :---                    | :---   | :---
| blur-deviation          | bool   |
| blur-method             | string |
| blur-size               | int    |
| blur-strength           | int    |
| clip-shadow-above       | list   |
| corner-radius           | int    |
| debug-mode              | bool   |
| diagnostics             | bool   |
| experimental-backends   | bool   |
| log-file                | string |
| log-level               | string |
| log-path                | string |
| max-brightness          | double | Requires `no-use-damage` or experimental glx backend
| monitor-repaint         | bool   | xrender debug only
| no-ewmh-fullscreen      | bool   |
| no-vsync                | bool   |
| no-use-damage           | bool   |
| rounded-corners-exclude | list   |
| transparent-clipping    | bool   |
| use-damage              | bool   |

## Backend

See <https://github.com/yshui/picom#call-for-testers> about renders.

Note: why no `xr-glx-hybrid`?

| Name (*)                  | Type   | compton-conf | Picom | picom-conf | Comment
| :---                      | :---   |    :---:     | :---: |   :---:    | :---
| backend                   | string |      ✓       |   ✓   |     ✓      | 
| backend-glx               | +      |      +       |   +   |     +      | 
| backend-xrender           | +      |      +       |   +   |     +      | 
| glx-copy-from-front       | bool   |      x       |   x   |     x      | 
| glx-no-rebind-pixmap      | bool   |      x       |   ✓   |            | 
| glx-no-stencil            | bool   |      x       |   ✓   |            | 
| glx-swap-method           | string |      x       |   D   |     x      | replaced by `use-damage`
| glx-use-copysubbuffermesa | bool   |      x       |   x   |     x      | 
| glx-use-gpushader4        | bool   |      x       |   D   |     x      | 
| opengl                    | -      |      x       |   ✓   |     x      | backend-glx
| xrender-sync              | bool   |      x       |   D   |            | Use `xrender-sync-fence`
| xrender-sync-fence        | bool   |      x       |   ✓   |            | 

## Fading

| Name                     | Type   | compton-conf | Picom | picom-conf | Comment
| :---                     | :---   |    :---:     | :---: |   :---:    | :---
| fade-delta               | int    |      ✓       |   ✓   |     ✓      | 
| fade-exclude             | list   |      x       |   ✓   |            | 
| fade-in-step             | double |      ✓       |   ✓   |     ✓      | 
| fade-out-step            | double |      ✓       |   ✓   |     ✓      | 
| fading                   | bool   |      ✓       |   ✓   |     ✓      | 
| no-fading-destroyed-argb | bool   |      x       |   ✓   |            | 
| no-fading-openclose      | bool   |      ✓       |   ✓   |     ✓      | 

## General

| Name                        | Type   | compton-conf | Picom | picom-conf | Comment
| :---                        | :---   |    :---:     | :---: |   :---:    | :---
| benchmark                   | long   |      x       |   ✓   |            | 
| benchmark-wid               | long   |      x       |   ✓   |            | 
| daemon                      | bool   |      x       |   ✓   |            | 
| dbus                        | bool   |      x       |   ✓   |            | 
| detect-client-leader        | bool   |      x       |   ✓   |            | 
| detect-client-opacity       | bool   |      x       |   ✓   |            | 
| detect-rounded-corners      | bool   |      x       |   ✓   |            | 
| detect-transient            | bool   |      x       |   ✓   |            | 
| dbe                         | bool   |      x       |   ✓   |            | 
| focus-exclude               | list   |      x       |   ✓   |            | 
| force-win-blend             | bool   |      x       |   ✓   |            | 
| glx-fshader-win             | string |      x       |   ✓   |            | 
| invert-color-include        | list   |      x       |   ✓   |            | 
| mark-ovredir-focused        | bool   |      x       |   ✓   |            | 
| mark-wmwin-focused          | bool   |      x       |   ✓   |            | 
| no-name-pixmap              | -      |      x       |   D   |     x      | 
| no-x-selection              | bool   |      x       |   ✓   |            | 
| paint-exclude               | list   |      x       |   ✓   |            | 
| paint-on-overlay            | bool   |      x       |   D   |     x      | Enabled whenever possible
| refresh-rate                | int    |      x       |   ✓   |            | 
| resize-damage               | int    |      x       |   ✓   |            | 
| respect-prop-shadow         | -      |      x       |   D   |     x      | 
| show-all-xerrors            | bool   |      x       |   ✓   |            | 
| sw-opti                     | bool   |      x       |   ✓   |            | 
| unredir-if-possible         | bool   |      x       |   ✓   |            | 
| unredir-if-possible-delay   | int    |      x       |   ✓   |            | 
| unredir-if-possible-exclude | list   |      x       |   ✓   |            | 
| use-ewmh-active-win         | bool   |      x       |   ✓   |            | 
| version                     | string |      x       |   ✓   |     x      | 
| vsync                       | bool   |      x       |   !   |            | was string type, `none` replaced with `false`
| vsync-aggressive            | bool   |      x       |   D   |     x      | 
| vsync-use-glfinish          | bool   |      x       |   ✓   |            | 
| wintypes                    | struct |      x       |   ✓   |            | 
| write-pid-path              | string |      x       |   ✓   |            | 

## Opacity

| Name                      | Type   | compton-conf | Picom | picom-conf | Comment
| :---                      | :---   |    :---:     | :---: |   :---:    | :---
| active-opacity            | double |      ✓       |   ✓   |     ✓      | 
| alpha-step                | double |      ✓       |   D   |     x      | 
| blur-background           | bool   |      ✓       |   ✓   |     ✓      | 
| blur-background-fixed     | bool   |      ✓       |   ✓   |     ✓      | 
| blur-background-frame     | bool   |      ✓       |   ✓   |     ✓      | 
| blur-background-exclude   | list   |      x       |   ✓   |            | 
| blur-kern                 | string |      x       |   ✓   |            | 
| frame-opacity             | double |      ✓       |   ✓   |     ✓      | 
| inactive-dim              | double |      ✓       |   ✓   |     ✓      | 
| inactive-dim-fixed        | bool   |      ✓       |   ✓   |     ✓      | 
| inactive-opacity          | double |      ✓       |   ✓   |     ✓      | 
| inactive-opacity-override | bool   |      x       |   ✓   |            | 
| menu-opacity              | double |      ✓       |   D   |     x      | Use the wintype option `opacity` of `popup_menu` and `dropdown_menu`
| opacity-rule              | list   |      x       |   ✓   |            | 

## Shadow

| Name                 | Type   | compton-conf | Picom | picom-conf | Comment
| :---                 | :---   |    :---:     | :---: |   :---:    | :---
| clear-shadow         | bool   |      ✓       |   D   |     x      | Removed, always enabled
| no-dnd-shadow        | bool   |      ✓       |   D   |     x      | Use the the wintype option `shadow` of `dnd`
| no-dock-shadow       | bool   |      ✓       |   D   |     x      | Use the the wintype option `shadow` of `dock`
| shadow               | bool   |      ✓       |   ✓   |     ✓      | 
| shadow-color         | string |      +       |   ✓   |     +      | 
| shadow-red           | double |      ✓       |   ✓   |     ✓      | 
| shadow-green         | double |      ✓       |   ✓   |     ✓      | 
| shadow-blue          | double |      ✓       |   ✓   |     ✓      | 
| shadow-exclude       | list   |      x       |   ✓   |            | 
| shadow-exclude-reg   | string |      x       |   D   |     x      | Use `clip-shadow-above`
| shadow-ignore-shaped | bool   |      ✓       |   D   |     x      | Use `shadow-exclude bounding_shaped` or `shadow-exclude bounding_shaped && !rounded_corners`
| shadow-offset-x      | int    |      ✓       |   ✓   |     ✓      | 
| shadow-offset-y      | int    |      ✓       |   ✓   |     ✓      | 
| shadow-opacity       | double |      ✓       |   ✓   |     ✓      | 
| shadow-radius        | int    |      ✓       |   ✓   |     ✓      | 
| xinerama-shadow-crop | bool   |      ✓       |   ✓   |     ✓      | 
