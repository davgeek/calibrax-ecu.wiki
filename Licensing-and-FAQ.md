# Licensing and FAQ

## What needs a license and what costs?

CalibraX needs no license to read, edit or write: download it, sign in with an account, open a project, browse calibrations, edit tables and scalars, read the ECU and **write the flash back**.

The **patches** (Boost OS conversion, Launch Control and similar) are calculated on our servers and cost **tokens**, one token per patch step. The editor, the Logger and flash writing never use tokens. Your balance and history are in Account inside the application.

## Can I write the flash of any calibration?

Yes. Flash writing is available for every calibration that is in the list of [Supported vehicles](Supported-vehicles), JTEC (1996-1998) and JTEC+ (1999-2005). The procedure is the same for all of them.

Before you write:
- **Read the ECU first and keep that file.** It is your way back.
- The image must have the size of the flash (256 KiB); the application refuses to write one that does not.
- The application asks you to confirm, repairs the checksum and verifies the write.
- Writing has been used on a few ECUs; it was not tried on every calibration. Check the vehicle after a write.

## Windows SmartScreen shows "Windows protected your PC"

This is expected the first time you run the downloaded `.exe`: the build is not signed with a paid code-signing certificate, so it has no publisher reputation with Microsoft yet. Click **More info**, then **Run anyway**. You can verify the file by comparing its SHA256 hash against the value shown on the release page.

## Which Windows do I need?

The release is a portable, self-contained `.exe` for Windows (win-x86). No separate .NET runtime install is required. Unzip and run `CalibraX.exe`.

## My vehicle is not in the list

Support is by part number, and new ones are added regularly. Open an issue with the part number of your ECU (it is printed on the label) and the vehicle.

## How do I know a new version is available?

CalibraX checks this repository when it starts and points you to the latest release.
