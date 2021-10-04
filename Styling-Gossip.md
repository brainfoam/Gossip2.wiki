All of these variables can be altered in the `gossip_set_style()` function, under the "Customization" folder.

---

# Textbox Variables
| Variable | Type | Description |
| ----------- | ----------- | ----------- |
| `textbox_font` | string | The default font for the textbox's main text body. |
| `textbox_font_color` | string | The default color for the textbox's main text body. Note: This value is a string, and not a generic color datatype.|
| `textbox_line_height` | real | The vertical spacing between lines in the textbox's main text body. |
| `textbox_theme` | sprite | The sprite for the textbox's body. If `textbox_is_tiled` is set to true, this sprite's height and width should be divisible by 3. |
| `textbox_theme_index` | real | The index for the textbox theme sprite. |
| `textbox_is_tiled` | boolean | Whether the textbox sprite is a tiled sprite (3x3). |
| `draw_textbox` | boolean | Whether the textbox sprite is drawn at all. |
| `textbox_transition_in` | gossip_transitions | The type of transition for the opening animation. |
| `textbox_transition_out` | gossip_transitions | The type of transition for the closing animation. |
| `textbox_transition_speed` | real | The speed of the transition animations. |
| `textbox_proceed_arrow` | sprite | The sprite for the textbox's proceed arrow. |
| `textbox_proceed_arrow_speed` | real | The animation speed of the textbox's proceed arrow. |
| `textbox_position` | struct | The `x` and `y` position of the textbox. This is the anchor for all other position values. |
| `textbox_dimensions` | struct | The `width` and `height` of the textbox. |
| `textbox_padding` | struct | The padding values for inside the textbox (`left`, `top`, `right`, `bottom`). Affects where text is drawn. |
| `textbox_proceed_arrow_offset` | struct | The `x` and `y` offset for the proceed arrow sprite (from bottom-right). |

For `textbox_typewriter`, refer to [Typewriter Variables](https://github.com/brainfoam/Gossip2/wiki/Styling-Gossip#typewriter-parameters).

---

# Nametag Variables
| Variable | Type | Description |
| ----------- | ----------- | ----------- |
| `nametag_font` | string | The default font for the nametag. |
| `nametag_font_color` | string | The default color for the nametag. Note: This value is a string, and not a generic color datatype. |
| `nametag_theme` | sprite | The sprite for the textbox's body. If `textbox_is_tiled` is set to true, this sprite's height and width should be divisible by 3. |
| `nametag_theme_index` | real | The index for the nametag theme sprite. |
| `nametag_is_tiled` | boolean| Whether the nametag sprite is a tiled sprite (3x3). |
| `nametag_is_fit` | boolean| Whether the nametag is fit to the width of the current message name (only applies to tiled nametag sprites) |
| `nametag_min_width` | real | The minimum width for fit nametag sprites. |
| `draw_nametag` | boolean| Whether the nametag sprite is drawn at all. |
| `nametag_offset` | struct | The `x` and `y` offset of the nametag relative to the textbox. |
| `nametag_dimensions` | struct | The `width` and `height` of the nametag. Note: width is irrelevant if nametag is fit. |
| `nametag_padding` | struct | The padding values for inside the nametag (`left`, `top`, `right`, `bottom`) |

For `nametag_typewriter`, refer to [Typewriter Variables](https://github.com/brainfoam/Gossip2/wiki/Styling-Gossip#typewriter-parameters).

--- 

# Typewriter Variables
| Variable | Type | Description |
| ----------- | ----------- | ----------- |
| `is_enabled` | boolean | Whether the typewriter is enabled or not. |
| `speed` | real | [The speed of the typewriter](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_inspeed-smoothness). |
| `speedup` | real | The multiplier for the speed of the typewriter when holding the speed-up input. |
| `smoothness` | real | [How smoothly the text fades in](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_inspeed-smoothness). |
| `ease.ease_method` | [SCRIBBLE_EASE](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_easeeasemethod-dx-dy-xscale-yscale-rotation-alphaduration) | [The ease function for character animations](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_easeeasemethod-dx-dy-xscale-yscale-rotation-alphaduration). |
| `ease.offset` | struct | [The (relative) starting `x` & `y` offset for each character](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_easeeasemethod-dx-dy-xscale-yscale-rotation-alphaduration). |
| `ease.scale` | struct | [The (relative) starting `x` & `y` scale for each character](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_easeeasemethod-dx-dy-xscale-yscale-rotation-alphaduration). |
| `ease.rotation` | real | [The starting rotation for each character](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_easeeasemethod-dx-dy-xscale-yscale-rotation-alphaduration). |
| `ease.alpha_duration` | real | [Controls how characters fade in with alpha blending](https://github.com/JujuAdams/Scribble/wiki/scribble()-Methods#typewriter_easeeasemethod-dx-dy-xscale-yscale-rotation-alphaduration). |

--- 

# Portrait Variables
| Variable | Type | Description |
| ----------- | ----------- | ----------- |
| `portrait_behind` | boolean | Whether the portrait is drawn in front or behind the textbox. |
| `portrait_speed` | real | The speed of the portrait sprite's animation. |
| `portrait_offset` | struct | The `x` and `y` offset of the portrait relative to the textbox. |

---

# Question Box Variables
| Variable | Type | Description |
| ----------- | ----------- | ----------- |
| `question_box_font` | string | The default font for the question box's body. |
| `question_box_font_color` | string | The default color for the question box's body. Note: This value is a string, and not a generic color datatype. |
| `question_box_theme` | sprite | The sprite for the question box's theme. |
| `question_box_theme_index` | real | The index for the question box's theme sprite. |
| `question_box_location` | gossip_question_box_locations | The location for the question box relative to the textbox. |
| `question_box_option_spacing` | real | The vertical spacing between each answer in the question box. |
| `question_box_option_arrow` | sprite | The sprite for the option arrow inside the question box. |
| `question_box_option_arrow_smooth` | boolean | Whether the option arrow smoothly moves between answers. |
| `question_box_option_arrow_speed` | real | The speed of the option arrow. Note: only applies if the option arrow is set to smooth. |