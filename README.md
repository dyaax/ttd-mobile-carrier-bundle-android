# TTD Mobile – Android Carrier Config (Beta 1.0.0)

The Android counterpart of the iOS carrier bundle in this repo. It is for **TTD Mobile**, an MVNO on
**Magenta Telekom AT** (232-03), and applies only to SIMs whose SPN is **"TTD Mobile"**.

> **Unofficial draft.** Not made or distributed by Google, the Android Open Source Project or Magenta
> Telekom. Android has no single "carrier bundle" file like iOS. Carrier settings are split over three
> places in the system image, so these files take effect only when built into a ROM, or when Google and
> phone makers take them into their own carrier databases.

## Files

```
android/
├── README.md
├── CarrierConfig/assets/carrier_config_mccmnc_23203.xml   ← carrier settings (VoLTE, Wi-Fi Calling, 5G, MMS…)
├── apns/apns-conf_ttd.xml                                  ← APN entries
└── CarrierId/carrier_list_ttd.textpb                       ← proposed carrier ID entry
```

| File | Goes into (AOSP) | What it does |
|---|---|---|
| `carrier_config_mccmnc_23203.xml` | `packages/apps/CarrierConfig/assets/` | Carrier settings, read by `DefaultCarrierConfigService`. The `<carrier_config mcc="232" mnc="03" spn="TTD Mobile">` filter keeps it to TTD SIMs. |
| `apns-conf_ttd.xml` | merge into the device's `apns-conf.xml` | Data, hotspot and IMS APNs. `mvno_type="spn"` keeps them to TTD SIMs. |
| `carrier_list_ttd.textpb` | `packages/providers/TelephonyProvider/assets/latest_carrier_id/carrier_list.textpb` | Gives TTD Mobile its own carrier ID, separate from Magenta. |

## Settings (same as the iOS bundle)

**Name:** "TTD Mobile" replaces the network name (`carrier_name_override_bool`, `carrier_name_string`).

**APNs** (`authtype` 1 = PAP):

| APN | Type | Login |
|---|---|---|
| `ttd-internet.net` | default, supl, mms | `TTD Mobile` / `TTD` |
| `ttd-hotspot.net` | dun (hotspot) | `TTD Mobile` / `TTD` |
| `ims` | ims (hidden from users) | – |

APNs can be viewed, edited and added by users (`apn_expand_bool`, `allow_adding_apns_bool`).

**MMS:** MMSC `https://mms.ttd-mobile.net/` (in the APN), 300 KB max., images 1600 × 1600, group MMS on.

**VoLTE:** available, on by default, user can switch it off. SMS over IMS on.

**Wi-Fi Calling:** available, **off until the user enables it** (at home and abroad).
Preference: "prefer mobile network" at home, "prefer Wi-Fi" when roaming; the user can change both.
Status bar: "TTD Mobile Wi-Fi Calling" (`wfc_spn_format_idx_int` = 1).

**5G:** NSA and SA (`carrier_nr_availabilities_int_array` = 1, 2). Band **n78** counts as "NR advanced"
and shows **5G+**; other 5G shows **5G**. LTE carrier aggregation shows **LTE+**. The 2G option is shown.

**Voicemail:** none. **Call settings:** call forwarding, caller ID and call waiting are shown.

## Differences from iOS

| iOS bundle | Android |
|---|---|
| "5G UC" icon on n78 | Android has no "5G UC" icon: n78 shows **5G+** instead |
| 5G+ when 2+ NR carriers are combined | Android decides "5G+" by band or total bandwidth, not by carrier count. Only the n78 rule is set. |
| "TTD Wi-Fi Call" status-bar text | Android uses fixed formats: "TTD Mobile Wi-Fi Calling" |
| VoLTE / Wi-Fi Calling roaming switches | Android has no carrier config key for VoLTE roaming. It depends on the network and IMS roaming agreements. |
| AT-Alert channels | Set per country by Android's Cell Broadcast module (MCC 232), not by carrier config |
| Emergency numbers | Come from Android's built-in emergency number database, the SIM and the network |
| eSIM (SM-DP+, Quick Transfer) | Handled by the phone's eSIM manager (LPA) and the activation QR code, not by carrier config |
| RCS | Provided by Google Messages (Jibe), arranged through Magenta |
| Carrier services (USSD codes), account links | No carrier config equivalent; use a carrier app or the website |
| EU roam-like-at-home list | Not needed: roaming charges are a tariff matter, Android shows roaming as normal |

## Open items

| # | Item | Where |
|---|---|---|
| 1 | Request a carrier ID from Google and fill in `canonical_id` | `carrier_list_ttd.textpb` |
| 2 | Fill in Magenta AT's carrier ID as `parent_canonical_id` | `carrier_list_ttd.textpb` |
| 3 | Once you have a carrier ID, rename the config to `carrier_config_carrierid_<id>_TTD_Mobile.xml` (see below) | CarrierConfig |
| 4 | Confirm APN auth type (PAP / CHAP / none) | `apns-conf_ttd.xml` |
| 5 | Check the keys against the CarrierConfigManager of your target Android version | carrier config |

### Why the file name matters
`DefaultCarrierConfigService` looks for files in this order: carrier ID files
(`carrier_config_carrierid_<id>_<name>.xml`), then `carrier_config_mccmnc_<mcc><mnc>.xml`. The MCC/MNC
file is only used when no carrier ID file matched. Magenta AT already has a carrier ID file in AOSP,
so on stock Android a TTD SIM would get Magenta's settings until TTD Mobile has its own carrier ID.
With an ID, rename the file and drop the `mcc`/`mnc`/`spn` filter.

## Verifying key names

The keys come from AOSP's `CarrierConfigManager`. Checked against the AOSP source: `carrier_volte_available_bool`,
`carrier_wfc_ims_available_bool`, `carrier_default_wfc_ims_mode_int`, `carrier_wfc_supports_wifi_only_bool`,
`additional_nr_advanced_bands_int_array`, `5g_icon_configuration_string`, `apn_expand_bool`,
`hide_carrier_network_settings_bool`, `call_forwarding_visibility_bool`,
`additional_settings_caller_id_visibility_bool`, `additional_settings_call_waiting_visibility_bool`,
`default_vm_number_string`, `carrier_settings_enable_bool`, `show_ims_registration_status_bool`, plus the
filter attributes and file names of `DefaultCarrierConfigService`.

All other keys are from the public `CarrierConfigManager` constant list but their exact string values were not
checked one by one. Unknown keys are ignored, so a wrong one simply has no effect. Check them in
`frameworks/base/telephony/java/android/telephony/CarrierConfigManager.java` for your Android version.
On a device: `adb shell dumpsys carrier_config` shows the config that is actually applied.
