# AGENTS.md

## Repository overview

- This is a community translate plugin for [STranslate](https://github.com/STranslate/STranslate), targeting the Xiaomi MiMo API.
- Built with .NET 10 / C# / WPF, following the STranslate plugin SDK conventions.
- Located in `Plugins/ThirdPlugins/STranslate.Plugin.Translate.XiaomiMiMo/` within the STranslate source tree.
- The nested directory structure (`PluginName/PluginName/`) is intentional — it matches the community plugin development workspace layout.

## Key paths

- Plugin source: `STranslate.Plugin.Translate.XiaomiMiMo/Main.cs` (core translation logic)
- Settings model: `STranslate.Plugin.Translate.XiaomiMiMo/Settings.cs`
- Plugin metadata: `STranslate.Plugin.Translate.XiaomiMiMo/plugin.json`
- UI: `STranslate.Plugin.Translate.XiaomiMiMo/View/SettingsView.xaml`
- ViewModel: `STranslate.Plugin.Translate.XiaomiMiMo/ViewModel/SettingsViewModel.cs`
- Languages: `STranslate.Plugin.Translate.XiaomiMiMo/Languages/` (en, zh-cn)

## Developer commands

```powershell
# Build plugin only
dotnet build STranslate.Plugin.Translate.XiaomiMiMo.csproj --configuration Debug

# Build host app (from src/)
dotnet build STranslate.slnx --configuration Debug

# Run host in debug mode (from src/)
dotnet run --project STranslate/STranslate.csproj
```

## Notes for agents

- The csproj uses NuGet `STranslate.Plugin` (not a project reference) and sets `ManagePackageVersionsCentrally=false` to isolate from the host repo's central package management.
- Debug output goes to `../../../../../.artifacts/Debug/Plugins/STranslate.Plugin.Translate.XiaomiMiMo/` so the host can discover it at runtime.
- The streaming callback in `Main.cs` MUST maintain try-catch error handling — this is the whole reason this plugin exists. The upstream OpenAI plugin removed it, causing `ArgumentOutOfRangeException` with third-party APIs that return empty `choices` arrays.
- `reasoning_content` field from MiMo's reasoning model is skipped (not displayed to user).
- Default API: `https://api.xiaomimimo.com/v1`, model: `mimo-v2.5`, temperature: `1.0`, top_p: `0.95`.
- Icons: `icon.png` (light mode), `xiaomimimo-dark.png` (dark mode, stored but not auto-switched — STranslate has no dark/light icon mechanism).
- Do NOT add this project to the official plugins section of `STranslate.slnx`; it belongs under `/Plugins/ThirdPlugins/`.
