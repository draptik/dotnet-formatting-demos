# Demo1 - CSharpier

## Initial project setup

Add `.gitignore` and `.editorconfig`:

```bash
dotnet new gitignore
dotnet new editorconfig
```

Create a solution, a library project, and a test project. Wire them up:

```bash
dotnet new sln -n Demo1
dotnet new classlib -n DemoLib
dotnet new xunit -n DemoLib.Tests
dotnet sln add DemoLib DemoLib.Tests
dotnet add DemoLib.Tests reference DemoLib
```

Convert to CPM (Central Package Management):

```bash
dotnet new buildprops
dotnet new packagesprops

dotnet tool install -g devdeer.tools.tocpm
tocpm execute .
```

Convert to `slnx` (requires dotnet minimal version `v9.0.200`):

```bash
dotnet sln migrate
rm Demo1.sln
```

Add CSharpier to tool manifest:

```bash
dotnet new tool-manifest
dotnet tool install csharpier
```

## CSharpier usage

CSharpier respects `.editorconfig` settings.

Documentation: <https://csharpier.com/docs/About>

- CLI usage: `dotnet csharpier format .`
- Git hooks: <https://csharpier.com/docs/Pre-commit>
- Editor integration: <https://csharpier.com/docs/Editors>
  - Rider
    - install the CSharpier plugin
    - configure CSharpier plugin: Settings -> Tools -> CSharpier -> Run on save
  - NeoVim
    - configure `conform.nvim` to use CSharpier
  - Visual Studio: also has a plugin (untested)
  - Visual Studio Code: also has a plugin (untested)
