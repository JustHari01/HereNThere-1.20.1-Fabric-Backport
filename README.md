# Here 'n' There (UNOFFICIAL)

Fabric 1.20.1 backport of [TerminalMC's HereNThere by NotRyken](https://github.com/TerminalMC/HereNThere/tree/1ca2a14335bee03e6988fd2ee603680cf46c6c75), version 0.6.0. Independent community release under Apache-2.0. Copyright 2025 TerminalMC.

## Using the mod

Install the JAR on your client with Fabric Loader 0.16.14 or newer, Fabric API and Cloth Config API for Minecraft 1.20.1. Mod Menu is optional. Do not install another copy of herenthere.

In chat, type a keyword and press Tab. Use `here` for your block position and `there` for the block you are looking at. Append a comma to the keyword for comma-separated output. Review coordinates before sending them. Customize aliases through Mod Menu or config/herenthere.json.

## Changes and testing

The backport combines the common and Fabric sources in one Loom build. It targets Java 17 bytecode and uses Vec3.atBottomCenterOf in place of the newer BlockPos method. The optional AdvancedChatCore integration is omitted because that mod has no listed Fabric 1.20.1 release.

Build with JDK 21 using `gradlew.bat remapJar`. The isolated Fabric 1.20.1 client on Java 21 loaded the remapped JAR through Loom. Six Tab tests passed in a singleplayer world, covering both aliases, both delimiters, a mid-line replacement and a word that should remain unchanged. Java 17 runtime, multiplayer, other chat mods and the settings screen have not been tested.

AI tools assisted with the backport, test automation and documentation.
