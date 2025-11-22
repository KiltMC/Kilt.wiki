This wiki page will go over Frequently Asked Questions. If you have a question that is not so frequent, please join our [Discord server](https://discord.gg/enGK2TymYJ).

## How do I know which mods work?
Check out the [issues page](https://github.com/KiltMC/Kilt/issues). If a mod does not exist in the list or was closed, it may work! If a mod crashes or has unintended behavior, make an [issue](https://github.com/KiltMC/Kilt/issues) using the main page's [guide](https://github.com/KiltMC/Kilt/wiki#need-help) if an issue doesn't already exist. **__Do not report any issues to the original mod developers, we will do that ourselves if we need to.__**

## What about updating/backporting to other versions of Minecraft?
While updates to newer versions are planned, Kilt is an incredibly large undertaking for only two people to work on. A NeoForge 1.21.1 build is currently in progress, however that is going to take some time. Afterwards, we are able to move forward onto the latest version of Minecraft. Anything in-between and earlier is going to be unsupported, however someone else may take on that role instead.

## What about Connector?
Connector's aim is to have Fabric mods on (Neo)Forge, while Kilt aims to have (Neo)Forge mods on Fabric. Isn't it reasonable to just have both?

## How does this work? Is it Witchcraft?
No, it's not Witchcraft, as this basically recreates FML in a way that functions with Fabric Loader, with some of its own changes to hopefully improve on its performance, and bridging together Forge APIs with Fabric-native APIs for the sake of compatibility. Additionally, the entire Forge API is already bundled within Kilt, it just relies on the patch re-implementations (known as "injects" in Kilt's codebase) to be created first in mixin form.

For making the Forge mods themselves work, Kilt first remaps them from the Forge SRG format into Fabric's Intermediary format, then applies some of its own "fixers" to ensure that everything will work correctly in the Fabric environment.

## What platforms does Kilt work on?
Almost any platform. Some platforms, such as [PojavLauncher derivatives](https://github.com/KiltMC/Kilt/issues/230) or others that do weird things when launching the game will crash immediately. Some platforms which use modpacks; for instance [QCXR](https://questcraft.org/), may also cause issues with Kilt, or other Forge mods.

**You may suggest more FAQ items in the [Discord](https://discord.gg/enGK2TymYJ).**