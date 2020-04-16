This is a tutorial on how to use the Dialogue Maker.

## The toolbar button
Currently, Dialogue Maker only has one button: the Edit Dialogue button.

![The Edit Dialogue button](https://lh3.googleusercontent.com/ZKwLn7GtHjW4Ny7OH3CbzdEj8Tg3a2JIDdMnbqaElC0suLhZhRWrcdI62m7Z8VhwSXK8m7PyHTyO5wbrk7u0d1cmGYIwnsij5vYutkXsswM2IV92MgFLOiZImYt5XYEjFJLWgICCKw=w185-h116-no)

This button creates Dialogue Maker-related scripts and opens the Dialogue Maker GUI. You can only press it after selecting a model.

## The scripts
### DialogueClientScript
After pressing the Edit Dialogue button, the plugin should've created a [`LocalScript`](https://developer.roblox.com/en-us/api-reference/class/LocalScript) in the [`StarterPlayerScripts`](https://developer.roblox.com/en-us/api-reference/class/StarterPlayerScripts) service named "DialogueClientScript". This script allows the player to receive, read, and interact with the dialogue the server sends it.

### DialogueServerScript
The plugin should've also created a [`Script`](https://developer.roblox.com/en-us/api-reference/class/LocalScript) in the [`ServerScriptService`](https://developer.roblox.com/en-us/api-reference/class/ServerScriptService) named "DialogueServerScript". This script handles conditions and action scripts and sends dialogue to the client. 

## The GUI
After creating the scripts, the Dialogue Maker GUI should open. 

![Dialogue Maker GUI](https://lh3.googleusercontent.com/C3qJ01TMdUI2iKm2WxOV0XY83wNnMlYu5_SGRbJK_Au8ifLGq9SVKeeDRertrYRWuhgDkn4MtpfdRQ9Q1vdoLyy2qJP9r3VNdkrP7DVB7SAqoaWx_sun_TPIhHqH0EPVbts3kM6VrQ=w520-h283-no)

### The GUI buttons
#### Add Dialogue
This button creates a new message and places it on the current directory you're viewing.

![A new message was created](https://lh3.googleusercontent.com/wlU53IlxaELMkcWXDlorCgZQaj0vqjWI3MACvwqFqlalT1emUrF7fwKqPzXQ4KPHCGIReMbFZDuJK5Xwi2cFI_YkxjmUHWy9CXfsA-361WtrmjpFFSqfVG4pe4Abe1NDBpwoIXz3_w=w519-h282-no)

You'll be able to edit its priority (under the # label), text, condition, scripts that run before and after the message, and other messages, responses, and redirects you put into its children.

##### Turning the message into a response (and vise versa)
You can turn the message into a response by right-clicking the priority number, which will turn the message green. This will make the conversation more interactive!

![Right-click the priority number](https://lh3.googleusercontent.com/3WjNfQA55vrbLVk1l-GI1t4HiqLx7mCXaovYfy83DUTqgi7FOEin845AuKIWQ2OhizfxdWuXwMbkjise8YBrpWXwU8TZHz2kdUyJRihVuuEyQz31y6hDqij1kV1Nfr50Ce5OG4JNBQ=w519-h282-no)

You can turn it back to a normal message by right-clicking the priority number again, which will make it lose its green background.

##### Turning a message into a redirect (and vise versa)
You can also turn the message into a redirect by right-clicking its text, which will turn the message blue. Instead of putting text like a message or a response, you need to type the **full** priority number of the message you want the redirect to point to. (Note: **You cannot redirect to a response.**)

![Right-click the message text](https://lh3.googleusercontent.com/9Ip4P5hYpPgqldMrHXKCOkifyCP3_AvhiA4KuyPrJIf_HB5N6jXSVSTighOZW7O-TKyukyhxbOlMXot3zYdG2RMKruekY2noodpsfwY5cIb2IfwrkR5WB9bsUl9X2wnE8Qt7dyRtwA=w519-h282-no)

To turn it back to a normal message, all you have to do is right-click its text again.

#### Edit Variables
This button opens the "DefaultVariables" [`ModuleScript`](https://developer.roblox.com/en-us/api-reference/class/ModuleScript) for the NPC you're editing. This script is located in the DefaultVariables folder of the DialogueServerScript.

#### Delete Mode
This button toggles delete mode. If delete mode is enabled, the button will be red. Otherwise, it will be white.

After enabling delete mode, you can remove messages from the dialogue list by pressing its priority number.

![The priority number was highlighted](https://lh3.googleusercontent.com/uHxaUzYgBc7C_kfZF8LXU0ZrjyXOG7h0PEoJFN9vYoR8qwwbv4wxy1tq_zIcMiGc07hfaa7aJlt7nEcT3OIHxeB21OfTyNJ6ZJNUzj0aW9Dcki8CZl1fURv_raBI-Z6tDUsdfLtcCQ=w520-h284-no)

A confirmation box should cover the message asking you if you want to delete it. 

![Deletion confirmation box](https://lh3.googleusercontent.com/ue8u826kPonKIRHtYo28J_nMevrBGdEWSCjG1-Mp87TzwL5Z_mhiWGL8zpdrGpMf7hQtkFdgYVqI2aET1yHciFIayrkJtI3Pry0IIsJpHeIiiIqZX30mokbmjd6gRFEOhVZcK36NjA=w519-h280-no)

#### Adjust Settings
This button opens the NPC-specific dialogue settings menu.

![The NPC-specific settings menu](https://lh3.googleusercontent.com/ivnISDtldaNWFjkTLjM97oz7W6F3V8qzdstQ18ivpHmiNO_M6UK62bPboZjRMOi0HKc_URxM0bGpf8B7uHQ0TZopgWwSff_kZD-Glp_vHLW8JTTSe3XI1xWfmqZLmq8WAshsNwE2rQ=w517-h279-no)

**Prompt region enabled/disabled:** This is the toggle that causes the player to automatically start a conversation with the NPC when they touch a part specified by the button to the right of this button.

**Conversation timeout enabled/disabled:** This is the toggle that causes the conversation to end after an amount of time specified by the TextBox on the right. (Note: **Don't type any characters other than positive integers in the text box.**)

**Speech bubble enabled/disabled:** This is the toggle that causes a speech bubble to appear over the part (or "Head") that you define with the button on the right. The player will be able to click this speech bubble to start the conversation.

**Clicking enabled/disabled:** This is the toggle that causes the conversation between a player and an NPC to start after they trigger a ClickDetector that was specified by the button on the right.

**Back:** This takes you back to the NPC dialogue list.

---

If you have any questions on how to use the plugin, you could shoot a DM to [@BeastslashTeam on Twitter](https://twitter.com/BeastslashTeam), message [DraconicChris on the Roblox DevForum](https://devforum.roblox.com/u/draconicchris), or [join our Discord server](https://discord.gg/8CsY3ut) for support.