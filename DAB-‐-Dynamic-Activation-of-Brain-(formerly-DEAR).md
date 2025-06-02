******This page aims to explain the downsides and pros of this mechanism in addition to the comments in the `pufferfish.yml` file******

*****For a TL;DR scroll down the page, however it's best you read all of this*****

#### Quick FAQ


- #### What is DAB exactly?

> [!TIP]
> DAB is an optimization that reduces the frequency of brain ticks. Brain ticks are very intensive, which is why they are limited. DAB can be tuned to meet your preferred performance-experience tradeoff. The farther away entities are from players, the less frequently their brains will be ticked. While DAB does impact the AI goal selector behavior of all entities in very incompatible ways with some plugins which is why you should think twice before enabling it. While it has some pros which can be *meaningful*, all of them come at a cost due to the fact that it's *impossible* to make any meaningful optimizations without breaking things due to how the mechanisms are coded.

- #### Then... what would be an example divergence from vanilla/paper in terms of mob behaviors since you talk about it so much?

> [!TIP]
> An example of such a divergence from vanilla/paper would be mobs far away drowning randomly or the warden's despawn timer being disrupted, not to mention plugins that expect entity ticks to happen *every tick* which does **not** happen with DAB enabled

- #### Do you have any numbers for DAB actually improving the entity tick times?

> [!TIP]
> Unfortunately the original project did not provide them in their wiki but there are many benchmarks available online and you can see dab's benefits yourself! Just run `/spark --profiler start` and see the profiler upload

- #### So should i enable it or keep it disabled?

> [!TIP]
> This is a tricky question since it all depends on your server, plugins and playerbase. You're alone on this decision unfortunately but one thing i can advise you to do is just test. If you don't have plugins which depend on mob mechanics every tick nor a technical playerbase then you can have *probably* have it enabled; but once again it depends on so many factors that i can't tell you what would be the best thing

- #### What entities would be affected by it and can i exclude some?

> [!TIP]
> The entities affected by default are:
```java

        ZOGLIN,
        PIGLIN_BRUTE,
        ALLAY,
        AXOLOTL,
        CAMEL,
        FROG,
        TADPOLE,
        GOAT,
        SNIFFER,
        HOGLIN,
        PIGLIN,
        WARDEN,
        VILLAGER,
	CREAKING,
	BREEZE,
	HAPPY_GHAST
```
> To blacklist any of them simply add one of the names here to the blacklist in the config!

- #### I have heard many negative things about DEAR/DAB in the past
> [!TIP]
> That's mainly because of the divergences mentioned above and some other quirks which i didn't mention but mainly related to the ticks being skipped since with a game based purely on ticks many bad things can happen once you skip some of them especially with the bukkit/paper api which *expects* all ticks to happen as they should happen.

- #### TL;DR for those who don't read?
> [!WARNING]
> DAB is a system which allows to squeeze out extra performance from otherwise heavy entities but one that comes with its own sets of downsides which might be unacceptable by technical players and break things if you have plugins that expect mob ticks to happen regularly.
> It's simply a tradeoff between extra performance and breaking vanilla vs less performance but everything works as expected;
> And whether you should enable it or not is up to your discretion after carefully analysing your server
> **Also if your server is NOT struggling with entities i would recommend leaving it at `false`**