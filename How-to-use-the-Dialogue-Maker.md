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

![Right-click the priority number](https://lh3.googleusercontent.com/E8_l0_L4hNgJvRhGoTZjYV8w1Qv-h9RagC53susE7-aJ8dfG469i9fjNwpwNwBGQOheBwSXdA921mRrClda54sPCNw26GeHyqgfNzDKoIDVOtkOpJUMOwaNVtpwZPwM4YnBIU6OCx0uWcKil_2nGuc64zNMy21eE1Mb1sWeRULyQt0AM6VsgMmhdBktVzoDKl_DR4UyRDdk1AYihk20RGXN8aSxNt7VMzDAYP3OFXccZLkreaLBZJODLWDJIHTHS-EOX36K2FxiUetrUj1xvKCwS6y5T8tIzY8tKPj7NWUw5IQRrWnZUTXL0L93Vc_MZak4lUNqJUDWFpTcKDVBagR6tXGQB7tP_yZZOeCWN5wovyLC2wUH13_BSF8_KSfrGENFxnot1IGwkTpGBoWgZaUKEfvolv27UdoobHlhEpajMIkl0x6LFCkEhQGE76YCMkh6F4cizWyTU4ic5ZhGekWRogsvxwTnn0RaTcMh4jqmm9ED1cftbzhvINlFAHYKAGpvMxqnIQsYZQ_8vLRN93MrQF65SpI9zxIWhdR_ukFf09OmlSoIwaomZSVUcZVK5gzI4QJG6hoTKWqZCcbadHbjGghKRcjWRK6bJIZ1OU_AXv66On82K3N4FhSyBWAX2sG2ZQefdKbxEX8ut-Pawoi8i7WxoCcJc8gCURy-N4QBIRmB_1T4UX1B0Y28rPw=w519-h282-no)

You can turn it back to a normal message by right-clicking the priority number again, which will make it lose its green background.

##### Turning a message into a redirect (and vise versa)
You can also turn the message into a redirect by right-clicking its text, which will turn the message blue. Instead of putting text like a message or a response, you need to type the **full** priority number of the message you want the redirect to point to. (Note: **You cannot redirect to a response.**)

![Right-click the message text](https://lh3.googleusercontent.com/roOvUl_zZPdiOJ1oKf0lmvt_U46ORtl74aEajmo3pkIn1WSMWvG0zS4JBGP9a8yuwWgC4K7wghAp8uInjUmfnP9jZgm6gqWlp8i4QLdPA60FMlHrogfQWKpa5hSIc1KRcxa-Nx5wqutJffy7_RP7wEreFuS24P3Jtbg_oGH4keLzQo3MPj16l2mio4RdSSfIAIOKfhkdZ7j1AsryNZNlzewTQdS92OvwXgdoz6w-6qGpD2Y00BIqOrrcRBjHfP0c7gpf52UCTVdhJLhY8orSYrmTEqwf2znm1-Hhnb-9SE8cOuAYkimRcFP2D6E7wbwA3E7B4BVb2Uanc0DI89XaLji96p1cluX8_6yMBtF-Oco7NzgxYvICJnNHhvH5ZUqgkrtyNJLfvhh5JtbaLtZ33NXoHypWCHnw6DRKBw5aAoygSRJmcTDMGw4wG5e00SNRKtQT4CMMh-yBzfzn1JYDfAzGsb9brA5_KFv5odPisIYYwALNAW3WlDywJWy5BpH-5ZabpnPzb0rAcNbmz2ZutBH-XqUzwcO4nPcv6m8ns3N3Bjs5AIjTrbK_23GddmfNPVqAv66ZfsldyroDJsRrrz3246XOEnWKUBEGaZftj1uBaskrTJiJfP1O57VyK58THQ_Hvc6GP70JwUje7YiQfQSWL_UF5Ib_zbhcwfeq6nIMN51Fsq0FN_0Oe1zMMw=w519-h282-no)

To turn it back to a normal message, all you have to do is right-click its text again.

#### Edit Variables
This button opens the "DefaultVariables" [`ModuleScript`](https://developer.roblox.com/en-us/api-reference/class/ModuleScript) for the NPC you're editing. This script is located in the DefaultVariables folder of the DialogueServerScript.

#### Delete Mode
This button toggles delete mode. If delete mode is enabled, the button will be red. Otherwise, it will be white.

After enabling delete mode, you can remove messages from the dialogue list by pressing its priority number.

![The priority number was highlighted](https://lh3.googleusercontent.com/uHxaUzYgBc7C_kfZF8LXU0ZrjyXOG7h0PEoJFN9vYoR8qwwbv4wxy1tq_zIcMiGc07hfaa7aJlt7nEcT3OIHxeB21OfTyNJ6ZJNUzj0aW9Dcki8CZl1fURv_raBI-Z6tDUsdfLtcCQ=w520-h284-no)

A confirmation box should cover the message asking you if you want to delete it. 

![Deletion confirmation box](https://lh3.googleusercontent.com/nVTpQylFEHd5VsBZBMCjEDkufndYhile-qFWtczU3RWCQ1pI60xXOOfhvSySCfY_3JOyXkkoNyFLTVwaCDxgiIq6UNQU6D2NttebJ8DSS4_SEdxK1-K1-8mQjQO4rohWAuxzz7TUt7P-fJ2jTLSRwciO7K8jUpRCA-1IPjmvtpM0vpFoNTLi6x49c4WzQczomqVLzgnhZvbjUu-uTMfaGl8eCfQGjbFiHZnO3Cs10jQqpr6Yd8KakYcX8hkgH6ZDDT4EFdAa0ycwlqROWr95VZE4yH47Q5WVuBQ_3VvEQmgtadGGSr5sLgtd27o8a8WHQN57ZEyDf2VGwvS3N7gW_-nvOVN_M41-nEozJV1n-srjLOPCSlsoHYo7-cjY1kp5IFA544TTGzUJOxIGLF97b_R1CsM1UUpdoXpp5AKKiQeVclQ3W1XMsEDr_qBjvTsdB2VDwldeOR57qnNvCmq2ECyTKog9irCWc3SLnoOQz8SaSJxw9SmzIB3zwQgaVuzBuJxWKSy_na-eXd1Paz3iwWHk0dLPHIRrSA9uCBFZr4lLyEvmP3VQp5esasTN4KqUYzavPbOgmWVQm6kSdByRONw4dsOL4sWGnQeUdM811kLSKf1owCer_3z3ZKcwAFjMom5BciWvRblEqVKc_nqOQcAiy3p38wpHaEgkpOsZxpOENTEpuOTh4pVjZn--vg=w519-h280-no)

#### Adjust Settings
This button opens the NPC-specific dialogue settings menu.

![The NPC-specific settings menu](https://lh3.googleusercontent.com/jJXPAitd1k-liLPebQ4S5X_U3d8mKoOjIfqQsWtlWaCgUMxVHa8FuorX7MgS4i6rXH6kpEm6vlU4j5UQ6jDrBjxksiYoHHeMd5WyMNW-KJgv7wsjXNSYBjBwRF__azZfQUWqh3XI0CRdJ4zyRD5XjynQKAIw3BHSa1N4FU7d4AO3O-DVGkYCF85pXL7xb6BD33VysxtikyRcwX0C-YGPe0RRNvL8fhfdpTivqNFMg8BqTSYedwdVoOrpUDcPPm5zMNGM_O99oxpfLpgjz4nfPTZW7bRrgynVfqjnsC1VxalX8P9n4MbULZ86PGwhi8stb77iyA_sBXKgbZ6HHXvrU7ovoEFnjx2LepyVoMXRoMJ3PGFU-kkLaOYlKxwUx7NhAW-NnJ15Dty-GmC0S_DC02l2qbfJDbl94DMeg5tim9oq6lCABVK84Nl5b2gv_L9vYqheJWl9y1SBRiyvhiRXabKd172G5VwJRKyTVHgh_0mui_2_hmP54k8Bu6hVmcnD2EaRkT9v2UIEJw2BAWlu6Ydu8zp4ooeJKW-y4141hJGo4GjD8S3NzikQJwpmq9EkTU4bsRmA64h16fg4gLhtk_kHG5UpsxYssi-vWXtzjNZHLxB-r1d8H-u-gKcWG2bWddvlQVCV2H0B6GnMJGC7Yypfye-m3kNSvWXM5lt1ppwU5NkpxmKJ_g2MWLj1-w=w517-h279-no)

**Prompt region enabled/disabled:** This is the toggle that causes the player to automatically start a conversation with the NPC when they touch a part specified by the button to the right of this button.

**Conversation timeout enabled/disabled:** This is the toggle that causes the conversation to end after an amount of time specified by the TextBox on the right. (Note: **Don't type any characters other than positive integers in the text box.**)

**Speech bubble enabled/disabled:** This is the toggle that causes a speech bubble to appear over the part (or "Head") that you define with the button on the right. The player will be able to click this speech bubble to start the conversation.

**Clicking enabled/disabled:** This is the toggle that causes the conversation between a player and an NPC to start after they trigger a ClickDetector that was specified by the button on the right.

**Back:** This takes you back to the NPC dialogue list.

---

If you have any questions on how to use the plugin, you could shoot a DM to [@BeastslashTeam on Twitter](https://twitter.com/BeastslashTeam), message [DraconicChris on the Roblox DevForum](https://devforum.roblox.com/u/draconicchris), or [join our Discord server](https://discord.gg/8CsY3ut) for support.