ChromeOS recovery images can be used to downgrade/upgrade your Chromebook. Reverse engineering the URLs used by the recovery servers allows for generating URLs that apply to a specific board, firmware version, and ChromeOS release.

dl.google.com link structure:

`https://dl.google.com/dl/edgedl/chromeos/recovery/chromeos_CHROMEOS.VERSION.ID_CODENAME_recovery_stable-channel_mp-vFIRMWARE-VERSION.bin.zip`

We can get all fields such as the chromeos version, codename, and firmware through scraping. Our scripts collect data from many Google services such as [CrOS Updates Serving](https://cros-updates-serving.appspot.com/) and [Google's blog](https://chromereleases.googleblog.com/search/label/Chrome%20OS?max-results=700).