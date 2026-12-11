# Whitelist External Image Sources

### How to Whitelist external image sources?

Starting with VitaraCharts version 5.4.1, a new configuration option, enforceMarkerWhitelist, has been introduced to enhance security by controlling the usage of external image sources in charts.

When enabled, this configuration validates external image URLs, including SVG, JPG, JPEG, and PNG formats, used in the following areas:

When enabled, this configuration validates external image URLs, including SVG, JPG, JPEG, and PNG formats, used in the following areas:

* Markers
* Tooltips
* Data Labels
* Threshold Data Labels
* Background Images
* Series Data Markers link For bar/column charts
* Series Marker
* Grid chart – Insert Image feature using the Custom Editor

The enforceMarkerWhitelist configuration is available in the Customization Tool and controls which external image sources are permitted in charts, including Grid visualizations and data-point markers.

#### Configuration Options

1\. **enforceMarkerWhitelist – Disabled (Default)**

* By default, the enforceMarkerWhitelist configuration is disabled.
* External image links (SVG, JPG, JPEG, PNG, etc.) are allowed without whitelist validation.

2\. **enforceMarkerWhitelist – Enabled**

* External image files are allowed only from domains specified in the whitelist.txt file, located in the following directories:
* For **MSTR Web**:\
  `webapps\MicroStrategy\plugins\Vitaracharts\custom\whitelist.txt`
* For **MSTR Library**:\
  `webapps\MicroStrategyLibrary\plugins\Vitaracharts\custom\whitelist.txt`

For **Export:** To ensure external images are displayed correctly in exported charts, users must whitelist the image source URL in both of the following locations:

1. **MSTR Security Settings**: Add the URL under Allow URLs for Export.
2. **Export** **Custom Folder**: Add the image source domain to the whitelist.txt file in the custom folder used for export.

`\MicroStrategy\install\Export\resources\plugins\VitaraCharts\custom\whitelist.txt`

* External image links from approved domains are accepted and displayed in charts.
* If a user applies an image link from a domain that is not included in the whitelist, the following error message is displayed: "**SVG source domain is not approved."**

<figure><img src="../.gitbook/assets/security2.png" alt=""><figcaption></figcaption></figure>

This enhancement strengthens security by restricting external image resources to approved domains and preventing charts from loading content from untrusted or unauthorized sources.\
**Note**: Previously saved markers referencing image files from unapproved domains will be blocked and will not be displayed. To display these markers, users must add the corresponding image source domains to the whitelist.txt file by following the steps mentioned above.\
**Reference Screenshot:**

<img src="../.gitbook/assets/Pasted image 2026-12-11 07.00.27.png" alt="" height="317" width="624">
