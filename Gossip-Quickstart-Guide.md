## Setting Up Gossip

To initialize the Gossip Engine, you need to make sure you have `obj_gossip` instantiated in the first room of your game. This object is persistent, so be sure **not to instantiate it more than once throughout the runtime of your game**.

## Importing Dialogue Sheets

To import a dialogue sheet, include the .csv file in the project's **included files.** You'll also want to add the file name to the `gossip_scan_dialogue_sheets()` function under the customization folder inside Gossip. That's it! As long as your file follows proper formatting, Gossip will read your dialogue sheets and parse all of its data upon game launch.

## Importing Custom Fonts
For importing fonts, please refer to the [Scribble documentation](https://github.com/JujuAdams/Scribble/wiki/Setting-Up#how-do-i-set-up-scribble) on how to set up Scribble fonts.

## Customizing Gossip
To customize the way Gossip looks, alter the values inside `gossip_set_style()`. Please note that this function is only run once upon initialization.

## Initiating Dialogue
To initiate dialogue, simply call the `gossip_start()` function with relevant *Sheet Name* and *Conversation Key* parameters. For instance, if you had a dialogue sheet named "sheet_01", your command might look something like this: `gossip_start("sheet_01", "example_convo");` You can create your own wrapper functions for more specific dialogue scenarios. 

---

**That's it!** That's all it takes to get Gossip running at a very basic level. For more in-depth documentation, please refer to the rest of the wiki. I also urge you to fully understand [Scribble](https://github.com/JujuAdams/Scribble) and all of its use cases, as it is essential to unlocking the full potential of Gossip.