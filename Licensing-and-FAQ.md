# Licensing and FAQ

## What needs a license?

CalibraX is free to download and try: you can open a project, browse calibrations, and edit tables and scalars without a license. **Writing a checksum-valid flash back to a real ECU, and some optional apps, require a license**, since a bad checksum can leave the ECU unable to boot.

To purchase one, contact the developer. You will receive an additional file to drop into the app's `definitions` folder that unlocks the licensed feature immediately: no account, activation server, or restart required.

## Windows SmartScreen shows "Windows protected your PC"

This is expected the first time you run the downloaded `.exe`: the build is not signed with a paid code-signing certificate, so it has no publisher reputation with Microsoft yet. Click **More info**, then **Run anyway**. You can verify the file by comparing its SHA256 hash against the value shown on the release page.

## Which Windows do I need?

The release is a portable, self-contained `.exe` for Windows (win-x86). No separate .NET runtime install is required. Unzip and run `CalibraX.exe`.

## My vehicle is not in the list

Support is by part number, and new ones are added regularly. Open an issue with the part number of your ECU (it is printed on the label) and the vehicle.

## How do I know a new version is available?

CalibraX checks this repository when it starts and points you to the latest release.
