# ScheduleOne-LoaderCheck - Tell players their MelonLoader is too old

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/loadercheck](https://support.doodesch.de/loadercheck).

📖 **Documentation:** [docs.doodesch.de/mods/loadercheck/](https://docs.doodesch.de/mods/loadercheck/)

> One C# file for your MelonLoader mod. Players on an old MelonLoader get a notice they can't miss, instead of a mod that quietly doesn't work.

## What the player sees

- A big red block in the console.
- A Windows window with a button to the MelonLoader download page.

Both show up once per game start, even if ten installed mods use this file. The text says "Your installed mods need 0.7.3 or newer" and names no mod and no author.

The window is in the player's Windows language: English, German, French, Spanish, Italian, Portuguese, Japanese or Chinese. The console block is always English, so you can read it in a log.

The mods keep loading. Nothing gets disabled. If MelonLoader is new enough, nothing is shown or logged.

## Add it to your mod

1. Copy [`LoaderCheck.cs`](LoaderCheck.cs) into your project.
2. Does your mod need more than MelonLoader 0.7.3, the default? Then add this line to your code, with your version:

   ```csharp
   [assembly: System.Reflection.AssemblyMetadata("MelonLoaderCheck.Minimum", "0.7.5")]
   ```

You don't call anything. The file puts an attribute on your assembly, and MelonLoader runs it while it reads your mod's info. Everything in it is `internal`, so it doesn't clash with other mods that use it.

## Don't use [ModuleInitializer]

MelonLoader 0.7.0 and 0.7.1 refuse an IL2CPP mod with a `[ModuleInitializer]` in it. None of your code runs, so this notice can't show up either.

Use the static constructor of your `MelonMod` class instead.

## Good to know

- No window with `-batchmode` or `-nographics`, so a dedicated server only gets the console block.
- The window runs on its own thread and never holds up the game.
- If mods set different minimums, the first one that finds MelonLoader too old shows its number.

## License

[MIT](LICENSE.md) - use it, ship it, modify it.
