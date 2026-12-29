[简体中文](../README.md) · [Releases](https://github.com/CJYSEX/Framion/releases) · [Feedback](https://github.com/CJYSEX/Framion/issues/new/choose)

# Framion

Framion is a client-side frame generation mod for Minecraft Java Edition, developed by **CJYS Labs**. Minecraft still renders the world with OpenGL. Framion presents through Direct3D 12 and uses NVIDIA DLSS Frame Generation to insert intermediate frames. It does not provide DLSS Super Resolution or speed up server ticks.

> **First public beta planned: Framion 0.9.0 Beta 1 (`0.9.0-beta.1`). No public mod download yet.** This repository contains documentation and feedback forms, not the mod source or binaries. GitHub’s “Download ZIP” is not an installable mod. These notes describe development build `0.8.0-beta.25`.

## Requirements and first run

- Windows x64, Java 21, Minecraft 1.21.1, NeoForge 21.1.82 or later in the 21.1 series. No server installation. Sodium and Iris are optional.
- A compatible NVIDIA driver, Direct3D 12, OpenGL texture sharing and hardware-accelerated GPU scheduling. [Check DLSS hardware support](https://www.nvidia.com/en-us/geforce/technologies/dlss/). Start with 2× on GeForce RTX 40 or 50 series. Multi Frame Generation requires compatible hardware; the UI illustrates options, not guaranteed performance.
- If you already have a test build, close the game and place one Framion JAR in the client instance’s `mods/` folder. Avoid other mods that take over presentation. Press **F8** in a world, enable frame generation, select **Recommended**, **NGX**, **2×** and the default model, then apply.
- Compare game FPS with backend-reported output FPS while moving in the world. Output can include repeated frames and is not a measurement of monitor refresh or input latency. NGX presets do not carry over to Streamline.

If the game cannot reach the menu, temporarily add `-Dframion.safeMode=true` to the instance’s JVM arguments. Remove it before retrying normal startup. You can also remove the mod JAR with the game closed.

## Modpack policy

After public release, CJYS Labs plans to allow inclusion in free, non-commercial modpacks. Commercial use requires separate prior permission from CJYS Labs, even if the pack is free to download. This plan does not authorize redistribution of test builds or grant rights to third-party runtimes. Check the specific release notes and bundled terms before distributing a JAR.

## Reporting a problem

**Official QQ group (Chinese): `1138214611`**. Search for the group number in QQ to request access.

For private feedback, copyright questions or commercial licensing, contact CJYS Labs at [cjysa@qq.com](mailto:cjysa@qq.com).

English reports are welcome in the Chinese forms. Include what you did, what happened, your build, GPU, backend and multiplier if known. **No log upload is required.** Diagnostic exports are local, not automatically sent. Public issues and attachments can be read by anyone. Never post raw logs, account details or server addresses. [Privacy and diagnostics (Chinese)](privacy.md)

Framion stores preferences in the instance configuration directory and does not write NVIDIA global or application profiles. The mod is closed source during beta. [Credits and notices](notices.md)

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.** Not affiliated with or endorsed by NVIDIA.
