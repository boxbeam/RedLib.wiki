Writing performant code can be difficult sometimes. Things don't always go as planned the first time. Because of that, RedLib has a profiler built-in as one of the dev tools. To use it, you have to enable `devMode` in the config. Once you've done that, you can use it fairly simply:

`/profiler start` will start a passive profiler to get a summary of how long everything on the server is taking.

`/profiler stop` will stop the profiler.

`/profiler summary` will generate and **select** the summary from the passive profiler - though it doesn't need to be stopped to do this!

**Selecting** a summary will set it as the active summary, select its root method, and display it. That looks like this:

![](https://i.imgur.com/d4fXoot.jpg)

After that, you can click the + next to a method to expand it:

![](https://i.imgur.com/irbk6ze.jpg)

This will show all the methods that were called by the selected method.

But this method can be a bit slow when you know what you're looking for but not where to find it. For that, you'll want to use the search command:

`/profiler search [-o over-percent] [-d over-depth] [-m over-millis] term`

This command will search through the profiler summary to find methods that meet the criteria of your search. It will include package, class, and method names when searching:

![](https://i.imgur.com/ObT7ilR.jpg)

And once you've searched, you can click any method entry to select it.

But sometimes your server is running smoothly 99% of the time, with huge lag spikes every few minutes. For cases like this, the passive profiler won't help much. You'll want the tick monitor.

`/profiler monitor setminimum [millis]` will set the minimum tick duration in milliseconds to be considered warranting a report.

`/profiler monitor start` will start watching for ticks over the specified minimum (default of 100ms).

From there, the tick monitor will hold onto the longest ticks for you to investigate later. To view the reports, you can run `/profiler monitor reports`:

![](https://i.imgur.com/UNmbxti.jpg)

Clicking any of these will select it and show the breakdown of the tick.

The passive profiler and tick monitor profiler can both be enabled by default in RedLib's config.