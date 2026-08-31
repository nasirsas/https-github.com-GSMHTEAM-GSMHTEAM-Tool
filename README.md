# GSMH Team Device Suite 6.1

GSMH Team Device Suite is a Windows desktop utility for technicians servicing supported Android devices through ADB and Fastboot. The checked-in application source is a WPF/C# desktop program; it is not a Flask application and cannot run inside a browser or a Vercel serverless runtime.

## Capabilities

- Detect connected Android devices
- Read device information
- Coordinate supported reset and bootloader workflows
- Support firmware, backup, and restore operations
- Display operational status and logs in a Windows interface

Only use device-service capabilities on hardware you own or are authorized to service.

## Desktop requirements

- Windows with a compatible .NET desktop toolchain
- Android Platform Tools (`adb` and `fastboot`)
- Appropriate device drivers and physical USB access

The current desktop source is located at `.devcontainer/GSMHTEAM_DeviceSuite_SingleFile.cs`. It depends on Windows GUI and local hardware APIs, so it must be built and run on Windows rather than Vercel.

## Vercel deployment

Vercel hosts the informational page in `public/index.html`. The root route is explicitly rewritten to that file by `vercel.json`.

This separation is intentional:

- **Vercel:** serves the public product information page.
- **Windows:** runs the WPF desktop application and communicates with attached devices.

A successful Vercel deployment does not automatically make arbitrary repository files available as web routes. Every requested URL must match a generated framework route, function, rewrite, or static asset. Without the landing page and root rewrite, `/` had no matching deployment output and Vercel returned `NOT_FOUND`.

## Source and releases

- [Source repository](https://github.com/nasirsas/https-github.com-GSMHTEAM-GSMHTEAM-Tool)
- [Releases](https://github.com/nasirsas/https-github.com-GSMHTEAM-GSMHTEAM-Tool/releases)

## Support

- Email: gsmhteam276@gmail.com
- Issues: use the repository issue tracker
