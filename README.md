# ExalyCampus downloads

The Windows installer, hosted so the Microsoft Store submission has the versioned HTTPS URL its
EXE/MSI package form asks for. Nothing here is source code.

## Current

| Version | Installer | URL |
| --- | --- | --- |
| 1.0.1 | `ExalyCampus-1.0.1-x64.msi`, 126.6 MB | https://github.com/holderj-dev/exalycampus-downloads/releases/download/v1.0.1/ExalyCampus-1.0.1-x64.msi |

## Why releases rather than files in the repository

A versioned URL is what the Store form wants, and a release asset gives one without putting 126 MB
into a git history that keeps it for ever. The asset URL is also immutable: republishing a version
means a new tag, which is exactly the rule the Store needs, because the bytes behind a submitted URL
must never change under it.

## Publishing the next version

    .\Scripts\make-installer.ps1                       # in the PowerSchool-2026 repository
    gh release create v1.0.2 ExalyCampus-1.0.2-x64.msi -R holderj-dev/exalycampus-downloads `
        -t "ExalyCampus 1.0.2 (x64)" -n "<what changed, for the Store listing>"

Then put the new asset URL in Partner Center. The app version has to move first - it lives in
`ApplicationDisplayVersion` in the csproj and `Identity/@Version` in
`Platforms/Windows/Package.appxmanifest`, and the build refuses to run if they disagree.