This page contains a few things you can do after installing Adrenaline to get better performance, better stability, etc. Some mods are already configured well enough to get improvements, so this guide will not include information about those. Depending on your system, you may or may not see an improvement, however on low-end systems you should notice an improvement.

## Adding C2ME

As of 1.14.4, C2ME is no longer shipped with Adrenaline by default. It's a mod designed to improve chunk performance using multi-threading. While on some systems this can increase chunk generation speeds and possibly framerates, the mod itself is an alpha and can be unstable at times - possibly, in rare cases, causing world corruption. If you don't care about the mod being experimental, you can install it manually after installing this modpack. The mod is already pre-configured by Adrenaline. Keep in mind that C2ME can possibly increase resource usage.

Download link for those who don't use third-party launchers: https://modrinth.com/mod/c2me-fabric

## Adding your own mods

I recommend adding a few mods for extra features, but this part is optional as some people may just want to have plain vanilla w/ optimization.
Here are a few ones I usually add:
- [Sodium Extra](https://modrinth.com/project/sodium-extra) for an FPS counter, greater particle control and other features
- [Reese’s Sodium Options](https://modrinth.com/mod/reeses-sodium-options) or [Xander’s Sodium Options](https://modrinth.com/mod/xanders-sodium-options) for an improved Sodium menu
- [Iris Shaders](https://modrinth.com/mod/iris) for OptiFine shader support
- [Shared Resources](https://modrinth.com/mod/shared-resources) for shared game files across instances

### VR support

You can get VR support in Minecraft by installing the [Vivecraft](https://modrinth.com/mod/vivecraft) mod. You will probably need SteamVR (and obviously a VR headset) for this. Not sure how it works on Oculus headsets because I don't own one, but I'm sure it works somewhat similar.

## Change your Minecraft settings

By default, Adrenaline does **not** change any of Minecraft's quality/graphics settings, except for simulation distance.

Most people will do this already. If you haven't though, you should. This all depends on your system, so choose what works well for you.

Start by changing your render distance. The higher this number, the further you can see. On low-end systems, this should be set to 4-8 chunks. Mid-range systems will usually work well with 8-16 chunks, and high-end systems should be fine with 12-24 chunks.

After this, you can change your simulation distance. This is the distance in chunks that entities, blocks, fluids, etc are ticked, meaning that things like farms outside of this distance may not work properly. Unless you have areas with big farms and such, the default 5 should work well. If not, use 8-12. *This only really affects singleplayer - you won't notice anything while playing on servers.*

I recommend keeping V-Sync turned off unless you notice bad screen tearing, which in that case, turn it on or use Adaptive V-Sync. To use Adaptive V-Sync, you will need to install the [Sodium Extra](https://modrinth.com/project/sodium-extra) mod. If you are using Additive, SE is already included.

In the quality section, set graphics quality to "fast" on low-end systems and "fancy" on mid-range to high-end systems. This will affect if leaves are transparent or not, weather particles, and other things.

Set particles to "minimal"/"decreased" on low-end systems, and "all" on other systems. For greater control over particles, install Sodium Extra.

## Adjust C2ME configuration

**This is only necessary if you followed [Adding C2ME](Post-install#adding-c2me)**

There is only one setting that you may want to change:

```toml
# (Default: 1) Configures the parallelism of global executor.
globalExecutorParallelism = "1"
```

If you need to increase the speed of chunk generation/loading, you could try making this higher. You may sacrifice some TPS and FPS. This is mostly done server-side, so you won't experience much of a difference while connected to a multiplayer server.

## Setting your allocated memory

Before setting your memory used by Minecraft, you should first check your system's memory. To see this on Windows, open up Task Manager, go to the performance tab, and under "memory" you should see the amount you have installed on your system.

![I have 32 GB of memory installed on mine, however most people will have 8-16 GB installed.](https://user-images.githubusercontent.com/42325132/215305534-e4636441-ecb5-4f1f-9135-3ada4050fe06.png)

Allocating more memory to Minecraft may increase performance greatly, but setting it too high can cause issues as well. If you have a low amount of memory installed, please make sure to keep enough memory for your system. As a general recommendation, **2-4 GB (2048-4096 MB)** is usually all you should use for bare Adrenaline/Vanilla. Playing with many mods? I'd suggest **3-6 GB (3074-6144 MB)**, however you may set this lower if needed. Do what works for you. *Never set your allocated memory to the same amount as your installed memory.*

In Prism Launcher, you can set your memory by going to `Settings > Java > Maximum memory allocation`. You may set the minimum memory too, however I haven't noticed any improvement over using the default.

## Optimized Java runtime and JVM flags (advanced)

> **Warning**
> This part is generally meant for advanced users! If you don't understand how to do this, then you should ignore this and stick with what you have now. I will not offer support for setting this up.

For your JVM, I recommend the use of [GraalVM](https://www.graalvm.org/). It's the one I personally use and I have not had issues with it. After installing, in whatever your launcher you are using, set your Java runtime. In Prism Launcher, you can go to `(Instance?) Settings > Java > Java Runtime`.

After this, you should set your Java flags. You can get good flags from this very detailed [repository](https://github.com/brucethemoose/Minecraft-Performance-Flags-Benchmarks) which also includes information about which JVM distribution you should choose, and more. These flags are a great improvement over the defaults.