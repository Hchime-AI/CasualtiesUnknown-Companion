# Contributing to CUCompanion

Contributions, bug reports, translations, and pull requests are welcome!

## Building from Source

`CUCompanion.csproj` targets **.NET Framework 4.8** (`net48`) and references game/BepInEx assemblies from the *Casualties: Unknown* installation directory.

If your game is installed in a non-default location, pass `-p:GameDir` when building:

```powershell
dotnet build CUCompanion.csproj -c Release -p:GameDir="C:\Program Files (x86)\Steam\steamapps\common\Casualties Unknown"
```

## Pull Request Guidelines

- Keep API keys, tokens, and personal save data out of commits.
- Preserve existing localization keys across supported languages when adding UI text.
- Document user-facing changes and tested game/BepInEx versions in your PR description.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
