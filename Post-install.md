This page contains a few things you can do after installing Adrenaline to get better performance, better stability, etc. Some mods are already configured well enough to get improvements, so this guide will not include information about those. Depending on your system, you may or may not see an improvement, however on low-end systems you should notice an improvement. Some parts of this page were inspired by the Simply Optimized wiki.

## Improve performance

There are some ways to improve your performance past installation. Some of them are experimental and should only be used if you really want to.

### Extra mods to consider

#### [Nvidium](https://modrinth.com/mod/nvidium)

[I plan on adding this mod to Adrenaline in the future once it's considered stable enough for general use.](https://github.com/skywardmc/adrenaline/issues/35) Nvidium is a replacement rendering backend for sodium that uses Nvidia-only OpenGL extensions to increase FPS by a significant amount. This mod requires an Nvidia GPU that supports mesh shaders - a feature that was introduced in the Turing microarchitecture, which means this mod will work with any GPU that is 16xx series or newer. If you are on an unsupported GPU, the mod will automatically disable itself and your gameplay will not be affected. This mod is currently in a beta state and may, in rare cases, cause Minecraft to unexpectedly terminate.

#### [Concurrent Chunk Management Engine](https://modrinth.com/mod/c2me-fabric)

C2ME is a mod designed to improve chunk performance using multi-threading. While on some systems this can increase chunk generation speeds and possibly improve framerates, the mod itself is an alpha and can be unstable at times - possibly, in rare cases, causing world corruption. If you don't care about the mod being experimental, you can install it manually after installing this modpack. The mod is already pre-configured by Adrenaline. Keep in mind that C2ME can possibly increase resource usage.

#### [Exordium](https://modrinth.com/mod/exordium)

Exordium aims to render the GUI and screens at a lower framerate to speed up world rendering. This is not included in Adrenaline due to possible mod conflicts and because it can make performance worse on GPU-bottlenecked setups. If you're CPU-bottlenecked and don't have any mod conflicts, consider checking this mod out.

#### [Sodium Extra](https://modrinth.com/mod/sodium-extra)

This is an add-on to Sodium that adds some extra configuration settings for Sodium. It does not improve performance by itself, but it allows you to control various graphical effects such as particles and animations, which could improve performance at the cost of visuals. This is already included in Additive.

#### [Methane](https://modrinth.com/mod/methane)

Methane completely removes the lighting engine from the client. This results in a major performance boost, however it does make the game look way worse as it removes the lighting engine :p If you don't care about visuals and just need the best performance, consider checking this out.

### Setting your allocated memory

Before setting your memory used by Minecraft, you should first check your system's memory.

<details>

<summary>How to check on Windows, Linux, and Mac</summary>

---

**If you're on a Windows system**, open up Task Manager, go to the performance tab, and under "memory" you should see the amount you have installed on your system.

![I have 32 GB of memory installed on mine, however most people will have 8-16 GB installed.](https://user-images.githubusercontent.com/42325132/215305534-e4636441-ecb5-4f1f-9135-3ada4050fe06.png)

**If you're on a Linux system**, you can see how much memory you have installed by running this command. You'll see it in column "Total" and row "Mem".

```bash
free -g -h -t
```

**If you're on a Mac**, click the Apple menu and click "About This Mac". You'll see your installed RAM next to "Memory".

---

</details>

Allocating more memory to Minecraft may increase performance greatly, but setting it too high can cause issues as well. If you have a low amount of memory installed, please make sure to keep enough memory for your system. As a general recommendation, **2-4 GB (2048-4096 MB)** is usually all you should use for unchanged Adrenaline, Additive, or Vanilla. Playing with many mods? I'd suggest **3-6 GB (3074-6144 MB)**, however you may set this lower if needed. Do what works for you. *Never set your allocated memory to the same amount as your installed memory.*

If you are severely limited on memory, Adrenaline can run surprisingly well even with a minimum of 768 MB because of ModernFix and FerriteCore. Probably can be playable at even lower allocations, however I do not test with very low RAM so your mileage may vary.

In Prism Launcher, you can set your memory by going to `Settings > Java > Maximum memory allocation`. You may set the minimum memory too, however I haven't noticed any improvement over using the default.

### Change your Minecraft settings

By default, Adrenaline does **not** change any of Minecraft's quality/graphics settings, except for simulation distance which will be explained later.

#### General

Start by changing your render distance. The higher this number, the further you can see. If you are playing on multiplayer, servers usually have a cap for render distance. On low-end systems, this should be set to 4-8 chunks. Mid-range systems will usually work well with 8-16 chunks, and high-end systems should be fine with 12-24 chunks.

After this, you can change your simulation distance. This is the distance in chunks that entities, blocks, fluids, etc are ticked, meaning that things like farms outside of this distance may not work properly. Unless you have areas with big farms and such, the default 5 should work well. If not, use 8-12. *This only affects singleplayer - you won't notice anything while playing on servers as they have their own setting for simulation distance.*

I recommend keeping V-Sync turned off unless you notice screen tearing, which in that case, turn it on or use Adaptive V-Sync. To use Adaptive V-Sync, you will need to install the [Sodium Extra](https://modrinth.com/project/sodium-extra) mod. If you are using Additive, this mod is already included. Adaptive V-Sync typically has less input latency than normal V-Sync.

#### Quality

Set graphics quality to "fast" on low-end systems and "fancy" on mid-range to high-end systems. This will affect if leaves are transparent or not, weather particles, and other things. **Do not use Fabulous unless you absolutely need it's benefits, as it can have a noticeably negative impact on performance.**

Set particles to "minimal"/"decreased" on low-end systems, and "all" on other systems. For greater control over particles, install Sodium Extra.

### Optimized Java runtime and JVM flags (advanced)

> **Warning**
> This part is generally meant for advanced users! If you don't understand how to do this, then you should ignore this and stick with what you have now. I will not offer support for setting this up.

Tuning the JVM can be a good way to improve performance for some people, especially server-side. [Follow along with this page for some more information about this.](https://github.com/brucethemoose/Minecraft-Performance-Flags-Benchmarks)

## Improve your experience

### Sodium add-ons

First, you can get [Sodium Extra](https://modrinth.com/mod/sodium-extra). This mod lets you configure extra graphics options and also add an FPS counter in the corner of your screen. Next, get [Reese's Sodium Options](https://modrinth.com/mod/reeses-sodium-options). This mod improves the experience and looks of the Sodium menu. If you are using Additive, both of these are already included by default.

### Shader support

To get support for shaderpacks, install the [Iris Shaders](https://modrinth.com/mod/iris) mod and then go to the Video Settings menu. If you are using Additive, this is already included by default.

### Immersive VR support

If you want to play immersively on VR, the [Vivecraft](https://modrinth.com/mod/vivecraft) mod exists for that. View [vivecraft.org](https://www.vivecraft.org) for more information on how the mod works and how to use it.