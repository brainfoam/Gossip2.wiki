## `gossip_start`
Syntax: **`gossip_start(dialogue_sheet, conversation_key)`**
| parameter | type | description |
| --------- | ---- | ----------- |
| `dialogue_sheet` | string | The name of the dialogue sheet to grab a message from. |
| `conversation_key` | string | The conversation key of the message to index. |

> The main function of Gossip, and in reality, the only function for Gossip you should be calling outside of more custom implementations. This function takes a `dialogue_sheet` and `conversation_key`, grabs the data for the message, and initializes the textbox. Note: Running this function will initialize dialogue whether the textbox is currently open or not, so in essence, conversations can interrupt one another.

