# Publishing

This repository produces two public NuGet packages:

- `CanDoItAll.AgentFramework.Rag.Driver`
- `CanDoItAll.AgentFramework.Rag.Qdrant`

The console sample, Blazor sandbox, and test project are release-proof hosts,
not package outputs.

## Prerequisites

- The .NET SDK pinned by `global.json`
- PowerShell 7
- Access to nuget.org for restore

Restore through the repository-owned source configuration:

```powershell
git submodule update --init
dotnet restore CanDoItAll.AgentFramework.Rag.slnx --configfile NuGet.config
```

## Preview a package build

The repository packaging entry point supports `-WhatIf` and makes no file or
process changes during a preview:

```powershell
./tools/deployment/nugets/Build-NuGets.ps1 `
  -Version 0.1.19 `
  -WhatIf
```

## Build release candidates

Always pass the intended release version explicitly:

```powershell
./tools/deployment/nugets/Build-NuGets.ps1 `
  -Configuration Release `
  -Version 0.1.19
```

By default, the tool creates a fresh
`artifacts/packages/<version>_<timestamp>` directory. It rejects a destination
that already contains `.nupkg` or `.snupkg` files so stale artifacts cannot
satisfy the current validation run. Versions must use normalized SemVer
core/prerelease syntax without build metadata.

The version override is forwarded to restore, build, test, and pack. The
entry point selects only the Driver and Qdrant projects, creates symbol
packages, and then validates every package archive.

The validation gate proves:

- the exact expected package and symbol-package set;
- matching package and Driver dependency versions;
- repository, website, SPDX MIT license, README, and icon metadata;
- byte-identical project README and approved icon;
- portable symbols and XML documentation.

The build entry point deliberately does not publish. Publishing is a separate,
authorized operation so local validation and CI cannot push packages
accidentally.

## Publish an approved candidate

Normal CI runs validate `0.0.0-ci.<run>` packages. For a stable release, use
the approved clean checkout and its pinned submodule. Confirm the expected
commit with `git rev-parse HEAD` and check that `git status --porcelain` is
empty. Build both packages at the approved version into a fresh directory:

```powershell
$version = '0.1.19'
$candidate = "artifacts/packages/${version}_$(Get-Date -Format yyyyMMdd-HHmmssfff)"
./tools/deployment/nugets/Build-NuGets.ps1 -Version $version -OutputDirectory $candidate
```

After approval, push the validated Driver first so Qdrant's dependency can
resolve. Run from the same checkout and PowerShell session:

```powershell
dotnet nuget push "$candidate/CanDoItAll.AgentFramework.Rag.Driver.$version.nupkg" `
  --source https://api.nuget.org/v3/index.json `
  --api-key $env:NUGET_API_KEY
if ($LASTEXITCODE -ne 0) { throw 'Driver package push failed.' }

dotnet nuget push "$candidate/CanDoItAll.AgentFramework.Rag.Qdrant.$version.nupkg" `
  --source https://api.nuget.org/v3/index.json `
  --api-key $env:NUGET_API_KEY
if ($LASTEXITCODE -ne 0) { throw 'Qdrant package push failed.' }
```

Do not put API keys in project files, scripts, command history, or CI logs.
Confirm the package pages and dependency metadata after nuget.org finishes
indexing the release.
