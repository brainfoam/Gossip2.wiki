[Example dialogue sheet](https://docs.google.com/spreadsheets/d/1gAZwuCtlhnMVJf3fDDgwrsHR5tsM3HkzIbIFleCGpsY/edit?usp=sharing)

Maintaining the correct format of a Gossip Dialogue Sheet is important - it allows the engine to parse the sheet properly and turn it into usable data for your game. The order of a dialogue sheet's columns are as follows:

- Conversation Key
- Name
- Text
- Portrait
- Sounds
- End?
- Question?
- Option
- Go To
- Commands

# Conversation Key
> This is a unique identifier for a conversation that you will refer to inside of Gamemaker. To start a Gossip message, for instance, the `gossip_start()` requires two parameters - a sheet name, and a *conversation key*. The conversation key allows Gossip to point to this exact message, and extract data from here on.

# Name
> The name that will display inside of the textbox's nametag.

# Text
> The text that will appear inside of the textbox's main body. Please refer to the [Scribble documentation](https://github.com/JujuAdams/Scribble/wiki/Text-Formatting) for instructions on how to use inline commands and format text.

# Portrait
> The name of the portrait sprite that will display alongside the textbox's main text. If blank, the portrait sprite will parse to `noone`.

# Sounds
> The name of the sounds assets that will play when characters are revealed. Sound asset names should be separated by commas. If blank, the sounds will parse to `noone`.

# End? (End Flag)
> Whether this message will end the conversation once the player proceeds. Should be denoted as a `Y` or `N`, but in reality, any text will flag this as true.

# Question? (Question Flag)
> Whether this message is a question. Should be denoted as a `Y` or `N`, but in reality, any text will flag this as true. If the current message is a question, the following messages should be blank with the exception of the *Option* and *Go To* fields.

# Option
> The text for the option that this represents. Please refer to the [Scribble documentation](https://github.com/JujuAdams/Scribble/wiki/Text-Formatting) for instructions on how to use inline commands and format text.

# Go To
> The conversation key that this option will take the user to if it is selected.

# Commands
> A free column to do what you'd like, whether it be custom commands, formatting, setting flags, etc. The world is your oyster! 