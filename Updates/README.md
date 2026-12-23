# Windows updates

Application ID: `Nope`. Feed: `https://api.github.com/repos/leesh0829/Nope.exe/releases/latest`. Stable `vX.Y.Z` tags must match the project version. Release workflow publishes self-contained `Nope.exe` and `update-windows.json` containing applicationId, version, assetUrl, sha256, size, releaseUrl and format=exe. Only strictly newer numeric versions are accepted.

Startup checks asynchronously; the existing context/tray menu changes to an update action without interrupting the app. Manual checking asks before downloading. JSON is capped at 1 MiB, EXEs at 512 MiB; requests have 30-second/10-minute time budgets. URLs stay on the pinned repo, with only GitHub HTTPS asset CDN redirects allowed.

The embedded native helper requests normal UAC consent, verifies product/version/size/hash and Authenticode signer continuity, waits up to 120 seconds for controlled exit, replaces only the running EXE, and restarts through Explorer. It retains a backup until the new process survives five seconds and restores it on startup failure. No settings, rules, passages or databases are replaced. Unsigned installations accept only unsigned payloads; signed installations require the same valid signer.

Initial installation of this updater-enabled build requires the existing native install procedure or controller installation script.

Portable validation: `dotnet run --project tests/UpdateContract/UpdateContract.csproj`. Native Windows CI publishes and verifies the Windows application. This WSL session does not execute WPF/WinForms or PowerShell. Workflow configuration is prepared, not proof of a completed native build or installation. Authenticode signing secrets are not configured here.
