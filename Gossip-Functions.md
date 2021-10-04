# Dialogue Logic

**`gossip_start`**

**Syntax: `gossip_start(dialogue_sheet, conversation_key)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `dialogue_sheet` | string | The name of the dialogue sheet to grab a message from. |
| `conversation_key` | string | The conversation key of the message to index. |
> Returns: Nothing

The main function of Gossip, and in reality, the only function for Gossip you should be calling outside of more custom implementations. This function takes a `dialogue_sheet` and `conversation_key`, grabs the data for the message, and initializes the textbox. Note: Running this function will initialize dialogue whether the textbox is currently open or not, so in essence, conversations can interrupt one another.


***


**`gossip_end`**

**Syntax: `gossip_end()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

Ends the current message, and completes the entire dialogue sequence.

***

**`gossip_get_empty_message`**

**Syntax: `gossip_get_empty_message()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: An empty message struct

Returns an dialogue struct containing keys for dialogue variables, but no parameters. Used to construct the Gossip controller's `current_message` object.

***

**`gossip_get_message_from_conversation_key`**

**Syntax: `gossip_get_message_from_conversation_key(sheet_name, conversation_key)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `sheet_name` | string | The name of the dialogue sheet to grab a message from. |
| `conversation_key` | string | The conversation key of the message to index. |
> Returns: A message struct

Retrieves message data given a sheet name and conversation key. 

***

**`gossip_get_message_from_row_number`**

**Syntax: `gossip_get_message_from_row_number(sheet_index, row_number)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `sheet_index` | real | The sheet index to grab a message from. |
| `row_number` | string | The row number to grab the message from. |
> Returns: A message struct

Retrieves message data given a sheet index and row number. Implemented purely for engine-specific purposes.

***

**`gossip_message_changed`**

**Syntax: `gossip_message_changed()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

Executed when the dialogue inside the textbox has changed, due to input or otherwise.

***

**`gossip_proceed`**

**Syntax: `gossip_proceed()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

Proceeds the dialogue and sets the `current_message` variable to the next message.

***

**`gossip_select_choice`**

**Syntax: `gossip_select_choice(choice_index)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `choice_index` | real | The index of the selected answer from the question box. |
> Returns: Nothing

Proceeds the dialogue in the direction of the choice the user makes in the question box.

***

**`gossip_sheet_index_to_name`**

**Syntax: `gossip_sheet_index_to_name(sheet_index)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `sheet_index` | real | The index of a dialogue sheet. |
> Returns: The name of the dialogue sheet

Finds the name of a dialogue sheet given its index in the lookup table. Implemented purely for engine-specific purposes.

***

# Drawing

**`gossip_draw_window`**

**Syntax: `gossip_draw_window(x_pos, y_pos, width, height, theme, theme_index)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `x_pos` | real | The x position of the window. |
| `y_pos` | real | The x position of the window. |
| `width` | real | The width of the window. |
| `width` | real | The height of the window. |
| `theme` | sprite | The theme for the window. Should be a sprite who's height and width is divisible by 3. |
| `theme_index` | real | The sprite index for the window. |
> Returns: Nothing

Draws a tiled window on the screen. If the given height and width are less than 2/3rd's of the sprite's width or height, they are locked to that value. 

***

# Helpers

**`__bracket`**

**Syntax: `__bracket(str)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `str` | string | The string to encase in brackets. |
> Returns: The string parameter encased in brackets

Encases a string in brackets.

***

**`__lerp_snap`**

**Syntax: `__lerp_snap(from, to, lerp_amt)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `from` | real | The starting value. |
| `to` | real | The goal value. |
| `lerp_amt` | real | The interpolation factor. |
> Returns: A linearly interpolated value

Like a normal `lerp()` function, except it takes into account a threshold of .01 to snap graphics in place and move along state machines.

***

**`__string_array_to_asset_array()`**

**Syntax: `__string_array_to_asset_array(strarr)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `strarr` | array | The starting value. |
> Returns: An array of assets

Turns an array of asset names into an array of their respective assets.

***

**`__string_clean()`**

**Syntax: `__string_clean(str)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `str` | string | The string to clean. |
> Returns: A cleaned string

Turns a string with scribble commands into a clean string, free from any formatting or in-line bracket operations. ex: `__string_clean("Hello, [c_red]how are you?[/c]);` -> returns `"Hello, how are you?"`

***

**`__string_split()`**

**Syntax: `__string_split(str)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `str` | string | The string to split. |
> Returns: An array of strings

Splits a string into an array of strings, using `,` as a delimiter. 

***

# Input

**`gossip_process_input()`**

**Syntax: `gossip_process_input()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

Process input every frame when gossip is running. Change your controls here.

***

# Setup

**`gossip_reset_textbox_typewriter()`**

**Syntax: `gossip_reset_textbox_typewriter()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

Resets textbox variables when transitioning between states. 

***

**`gossip_scan_dialogue_sheet(sheet_name)`**

**Syntax: `gossip_scan_dialogue_sheet()`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `sheet_name` | string | the name of the sheet to scan. Extension optional. |
> Returns: Nothing

Scans a dialogue sheet from included files, and adds it to the gossip registry.

***

# Transitions

**`gossip_init_transition()`**

**Syntax: `gossip_init_transition()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

Initializes the transitions that gossip uses. This is run only once when the textbox appears, so initialize the transition variables here.

***

**`gossip_transition_in()`**

**Syntax: `gossip_transition_in()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

The transition code for transitioning the textbox in. The transition is not finished until the `done` variable is declared `true`.

***

**`gossip_transition_out()`**

**Syntax: `gossip_transition_out()`**
| parameter | type | description |
| --------- | ---- | ----------- |
> Returns: Nothing

The transition code for transitioning the textbox out. The transition is not finished until the `done` variable is declared `true`.