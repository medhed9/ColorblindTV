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
cable. The PC's own screen (for example, a laptop screen) is not changed.

Only video that plays on the PC is enhanced. Cable boxes, antennas, streaming devices and the TV’s
own apps which send video straight to the TV are not color enhanced.

## Download

**[Download ColorblindTV for Windows (v1.2.0)](https://github.com/medhed9/ColorblindTV/releases/download/v1.2.0/ColorblindTV_Setup_1.2.0.exe)**

Requires Windows 10 or 11.

## How to install

1. Click the download link above.
2. Open the downloaded file.
3. When Windows asks **"Do you want to allow this app to make changes to your device?"**, click **Yes**.
4. Follow the installer's steps/Guide instructions.

## Which version you get

The installer checks your PC and picks the best version by itself. You don't need to choose.

| Your PC | Version installed |
| --- | --- |
| Newer Intel processor (12th-gen Intel Core or newer, or Intel N100 / N150) | **Standard**: the correction is done by the graphics chip itself |
| Other PCs with Windows 11 version 24H2 or newer | **Desktop**: the correction is done by Windows' own screen drawing |
| Everything else (Windows 10, older Windows 11) | **Compatibility mode**: watch Netflix and other protected video in the ColorblindTV Browser (Ctrl+Alt+B), which uses Google Chrome |

To see which version your PC has, look in the `C:\ColorblindTV` folder: it contains a folder named
**IGCL** (Standard), **DWM** (Desktop) or **Overlay** (Compatibility mode).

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
