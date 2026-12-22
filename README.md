# QR Code With Logo

Oracle APEX Dynamic Action plug-in to generate a QR code with a logo/image in the center, based on the open source [qr-code-styling](https://github.com/kozakdenys/qr-code-styling) library.

![QR Code With Logo preview](screenshoot.png)

| | |
| --- | --- |
| Type | Dynamic Action plug-in |
| Internal name | `AZMIL.AWALUDIN.QR.LOGO` |
| Version | 1.0 |
| Built for | Oracle APEX 21.1 |
| License | MIT |

## Installation

1. Download the plug-in SQL file for your APEX version from this repository:
   - APEX 21.x: `dynamic_action_plugin_azmil_awaludin_qr_logo_apex21.1.sql` (exported from APEX 21.1)
   - APEX 24.2: `dynamic_action_plugin_azmil_awaludin_qr_logo_apex24.2.sql` (exported from APEX 24.2)
2. In App Builder, open your application and go to **Shared Components > Plug-ins**.
3. Click **Import**, choose the SQL file, and complete the import wizard.

## Usage

1. Create a Static Content region where the QR code should be displayed, and give it a **Static ID**, for example `canvas`:

   ```html
   <center>
     <div id="canvas"></div>
   </center>
   ```

2. Create a Dynamic Action, for example on page load or on a button click.
3. Add a True Action and select **QR Code With Logo [Plug-in]**.
4. Fill in the plug-in attributes:

   | Attribute | Description |
   | --- | --- |
   | Width | Width of the QR code in pixels (default `300`). |
   | Height | Height of the QR code in pixels (default `300`). |
   | Data | Page item whose value is converted into the QR code. |
   | Image | URL of the logo/image shown in the center of the QR code. |
   | Region ID | Static ID of the region/element where the QR code is rendered, for example `canvas`. |

The QR code is generated as SVG with error correction level `H`, so the logo in the center does not break scanning.

> **Note:** The logo image is loaded with `crossOrigin="anonymous"`. If the image is hosted on another domain, that server must allow cross-origin requests (CORS), otherwise the logo will not appear. Hosting the logo in your APEX application files avoids this issue.

## Credit

Based on the open source library [qr-code-styling](https://github.com/kozakdenys/qr-code-styling) by Denys Kozak.

## License

MIT
