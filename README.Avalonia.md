# ClassDesk — Avalonia rewrite

This branch contains the new .NET desktop application. The existing Electron/Vue
implementation remains in place as the behavior and UI reference during migration.

## Requirements

- .NET 10 SDK
- Windows, Linux, or macOS desktop environment

## Run

```sh
dotnet restore ClassDesk.sln
dotnet run --project src/ClassDesk.Desktop/ClassDesk.Desktop.csproj
```

## Build

```sh
dotnet build ClassDesk.sln --configuration Release
```

## Architecture direction

- **ClassDesk.Desktop** — Avalonia desktop entry point and presentation layer.
- **MVVM** — CommunityToolkit.Mvvm for view models and commands.
- **Fluent** — Avalonia Fluent theme with system theme support.
- **Migration** — Keep the original Electron application intact while porting
  shell services, app package/runtime, settings, device integration, and UI in
  separate steps.

The current window is only a bootstrap shell; the original application features
have not yet been ported.
