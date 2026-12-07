# ColorblindTV

**See colors more like others see them.**

ColorblindTV is free Windows software for people with red-green colorblindness.
It makes reds and greens easier to tell apart. You choose how strong the
correction is and can change it at any time.

## How it works

ColorblindTV runs on a Windows PC. The video is selected and played on the PC,
either in a browser such as Edge or Chrome, or in an app such as Netflix,
YouTube, Xfinity, or a video game.

The color-enhanced picture is shown on a TV connected to the PC with an HDMI
cable. On PCs that use the Desktop version (see below), the laptop's own screen is enhanced
too, so you can also watch on the laptop alone, without a TV.

Only video that plays on the PC is enhanced. Cable boxes, antennas, streaming devices and the TV’s
own apps which send video straight to the TV are not color enhanced.

## Download

**[Download ColorblindTV for Windows (v1.2.2)](https://github.com/medhed9/ColorblindTV/releases/download/v1.2.2/ColorblindTV_Setup_1.2.2.exe)**

Requires a PC with a recent Intel processor (12th-gen Intel Core or newer, or Intel N100 / N150),
or a PC with Windows 11 version 24H2 or newer. Setup checks this for you before installing anything.

## How to install

1. Click the download link above.
2. Open the downloaded file.
3. When Windows asks **"Do you want to allow this app to make changes to your device?"**, click **Yes**.
4. Follow the installer's steps/Guide instructions.

## Which version you get

The installer checks your PC and picks the right version by itself. You don't need to choose.

| Your PC | Version installed |
| --- | --- |
| Newer Intel processor (12th-gen Intel Core or newer, or Intel N100 / N150) | **Standard**: the correction is done by the graphics chip itself |
| Other PCs with Windows 11 version 24H2 or newer | **Desktop**: the correction is done by Windows' own screen drawing, on the TV and on the laptop's own screen |

Other PCs (for example Windows 10, or Windows 11 before version 24H2) can't run ColorblindTV.
If Windows Update offers Windows 11 version 24H2 or newer for your PC, install it first.

To see which version your PC has, look in the `C:\ColorblindTV` folder: it contains a folder named
**IGCL** (Standard) or **DWM** (Desktop).

**Desktop version and Windows updates:** this version depends on parts of Windows that Microsoft
sometimes changes in its monthly updates. If the TV picture stops being corrected after a Windows
update, press **Ctrl+Alt+L** to turn ColorblindTV off, and check this page for a newer release.

For all versions, Windows HDR must be switched off for the TV.

## More information

https://colorblindtv.com

Questions: colorblindtv9@gmail.com

## Licenses

The Desktop version includes [dwm_lut](https://github.com/attcai-cn/dwm_lut-windows-26h2)
(commit f23225d), which is licensed under the GNU General Public License v3.0. Its source code
is available at that link, and the license text is installed in `C:\ColorblindTV\Licenses`.
