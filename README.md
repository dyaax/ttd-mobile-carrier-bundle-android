# TTD Mobile – Android Carrier Config (Beta 1.0.0)

The Android counterpart of the [TTD Mobile iOS carrier bundle](https://github.com/dyaax/ttd-mobile-carrier-bundle-ios).
It is for **TTD Mobile**, an MVNO on
**Magenta Telekom AT** (232-03), and applies to SIMs whose SPN is **"TTD Mobile"**.

> **Unofficial draft.** Not made or distributed by Google, the Android Open Source Project or Magenta
> Telekom. Android has no single "carrier bundle" file like iOS. Carrier settings are spread over several
> parts of the system image, so these files take effect only when built into a ROM, or when Google and
> phone makers take them into their own carrier databases.

## Files

```
ttd-mobile-carrier-bundle-android/
├── README.md
├── CarrierConfig/assets/carrier_config_mccmnc_23203.xml    ← carrier settings (VoLTE, Wi-Fi Calling, 5G, MMS…)
├── apns/apns-conf_ttd.xml                                   ← APN entries
├── CarrierId/carrier_list_ttd.textpb                        ← proposed carrier ID entry
├── ecc/eccdata_at.txt                                       ← Austrian emergency numbers
└── overlays/
    ├── TTDMobileSystemUIOverlay/                            ← "5G UC" status bar icon
    └── TTDMobileCellBroadcastOverlay/                       ← AT-Alert channels and titles
```

| File | Goes into (AOSP) | What it does |
|---|---|---|
| `carrier_config_mccmnc_23203.xml` | `packages/apps/CarrierConfig/assets/` | Carrier settings. The `<carrier_config mcc="232" mnc="03" spn="TTD Mobile">` filter keeps it to TTD SIMs. |
| `apns-conf_ttd.xml` | merge into the device's `apns-conf.xml` | Data, hotspot and IMS APNs. `mvno_type="spn"` keeps them to TTD SIMs. |
| `carrier_list_ttd.textpb` | merge into `packages/providers/TelephonyProvider/assets/latest_carrier_id/carrier_list.textpb` | Gives TTD Mobile its own carrier ID. |
| `eccdata_at.txt` | merge into `packages/services/Telephony/ecc/input/eccdata.txt` | Emergency numbers for Austria. |
| `TTDMobileSystemUIOverlay` | add to the device's `PRODUCT_PACKAGES` | Replaces the "5G+" icon with **5G UC** on 232-03. |
| `TTDMobileCellBroadcastOverlay` | add to the device's `PRODUCT_PACKAGES` | AT-Alert channels and German titles for Austria (MCC 232). |

## iOS rule → Android, one by one

### Network type icon

| iOS rule (first match wins) | Android | Same? |
|---|---|---|
| **5G UC** on band n78 (3.5 GHz) | n78 is listed in `additional_nr_advanced_bands_int_array`, so it counts as "NR advanced" and shows the advanced icon. The SystemUI overlay redraws that icon as **5G UC**. | ✅ |
| **5G+** with 2+ NR carriers (NR-CA) on other bands | Android has only **two** 5G icons (normal and advanced). It can't show a third one. NR-CA on other bands shows **5G**. | ⚠️ not possible |
| **5G** on any other NR band | `5g_icon_configuration_string` = `connected_mmwave:5G_Plus,connected:5G` | ✅ |
| **LTE+** with 2+ LTE carriers | `hide_lte_plus_data_icon_bool` = false, `lte_plus_threshold_bandwidth_khz_int` = 0, so any LTE carrier aggregation shows **LTE+** (never 4G+) | ✅ |
| **LTE** | `show_4g_for_lte_data_icon_bool` = false shows **LTE** (never 4G) | ✅ |
| 5G icon only while 5G is actually connected | The icon config has no `not_restricted_rrc_*` entries, so a cell that only advertises 5G shows LTE | ✅ |

**LTE, not 4G:** `show_4g_for_lte_data_icon_bool` = false is the switch for this. On stock Android it decides both
icons: LTE instead of 4G, and LTE+ instead of 4G+. Some phone makers (for example Samsung or Xiaomi) draw the
status bar with their own software and pick "4G" by country. On those phones it only changes if the maker takes
over the setting. The `enhanced_4g_lte_*` keys are only the name of the VoLTE switch, not the icon.

The overlay uses `values-mcc232-mnc03` / `drawable-mcc232-mnc03` resources. Android can't filter
resources by SPN, so **Magenta's own SIMs would also see 5G UC** on a phone with this overlay. On dual-SIM
phones the icon follows the SIM that sets the phone's MCC/MNC.

### Everything else

| iOS | Android | Same? |
|---|---|---|
| Name "TTD Mobile" | `carrier_name_override_bool`, `carrier_name_string` | ✅ |
| Network time (NITZ) | Android uses NITZ by default | ✅ |
| 3 APNs, PAP, IPv4v6, editable | `apns-conf_ttd.xml`, `apn_expand_bool`, `allow_adding_apns_bool` | ✅ |
| Hotspot allowed | `dun` APN, `require_entitlement_checks_bool` = false | ✅ |
| MMS 300 KB, 1600 × 1600, group MMS | `maxMessageSize`, `maxImageWidth`, `maxImageHeight`, `enableGroupMms`; MMSC in the APN | ✅ |
| SMS over IMS | `imssms.sms_over_ims_supported_bool` | ✅ |
| VoLTE on by default, switch shown | `carrier_volte_available_bool`, `enhanced_4g_lte_on_by_default_bool`, `editable_enhanced_4g_lte_bool` | ✅ |
| Wi-Fi Calling off by default, switch shown | `carrier_wfc_ims_available_bool`, `carrier_default_wfc_ims_enabled_bool` = false | ✅ |
| Wi-Fi Calling abroad | `carrier_default_wfc_ims_roaming_enabled_bool` = true: works abroad once the user turns Wi-Fi Calling on | ✅ |
| ePDG `epdg.epc.mnc003.mcc232.pub.3gppnetwork.org` | `iwlan.epdg_static_address_string` + `iwlan.epdg_address_priority_int_array` (PLMN-based first, then static) | ✅ |
| No emergency address for Wi-Fi Calling | Android default (no address app set) | ✅ |
| Status bar "TTD Wi-Fi Call" | Android only allows fixed formats: "TTD Mobile Wi-Fi Calling" (`wfc_spn_format_idx_int` = 1) | ⚠️ close |
| 5G NSA + SA | `carrier_nr_availabilities_int_array` = 1, 2 | ✅ |
| 2G shown in Voice & Data | `prefer_2g_bool` = true | ✅ |
| 5G Standalone switch, "5G Auto" default | Android has no carrier setting for an SA switch; network mode options come from the phone maker | ⚠️ not possible |
| VoLTE abroad | No carrier config key; depends on Magenta's IMS roaming agreements | ⚠️ network side |
| No voicemail | `default_vm_number_string` and `vvm_type_string` empty | ✅ |
| Call forwarding, caller ID, call waiting shown | `call_forwarding_visibility_bool`, `additional_settings_*_visibility_bool` | ✅ |
| AT-Alert channels 4370–4397, national alert always on, test alerts off | CellBroadcast overlay: same channels (as hex), presidential level `always_on`, tests in the monthly-test / exercise lists, which are off by default | ✅ |
| AT-Alert titles (German) | CellBroadcast overlay strings | ✅ |
| Emergency numbers 112, 122, 133, 144, 140, 128 | `eccdata_at.txt` | ✅ |
| EU roam-like-at-home list | Not needed on Android: roaming charges are a tariff matter | – |
| RCS | Google Messages (Jibe), arranged through Magenta | – |
| eSIM only, Quick Transfer, SM-DP+, entitlement server | Handled by the phone's eSIM manager (LPA) and the activation QR code | – |
| Carrier services (USSD codes), "Mein TTD Mobile" link, help bookmark | No carrier config equivalent; use a carrier app or the website | – |

## Open items

| # | Item | Where |
|---|---|---|
| 1 | Request a carrier ID from Google and fill in `canonical_id` (now `0`) | `carrier_list_ttd.textpb` |
| 2 | Fill in Magenta AT's carrier ID as `parent_canonical_id` (now `0`) | `carrier_list_ttd.textpb` |
| 3 | With a carrier ID, rename the config to `carrier_config_carrierid_<id>_TTD_Mobile.xml` (see below) | CarrierConfig |
| 4 | Confirm APN auth type (PAP / CHAP / none) | `apns-conf_ttd.xml` |
| 5 | Check the 5G UC icon on a real phone (size, position) | SystemUI overlay |
| 6 | Check whether your AOSP version already ships AT-Alert settings for MCC 232; if so, compare instead of adding a second overlay | CellBroadcast overlay |
| 7 | Check the keys and resource names against your Android version (see below) | all |

### Why the file name matters
`DefaultCarrierConfigService` looks for carrier ID files (`carrier_config_carrierid_<id>_<name>.xml`) first and
only falls back to `carrier_config_mccmnc_<mcc><mnc>.xml` when none matched. Magenta AT already has a
carrier ID in AOSP, so on stock Android a TTD SIM would get Magenta's settings until TTD Mobile has its own
carrier ID. With an ID, rename the file and drop the `mcc`/`mnc`/`spn` filter.

## Verifying key names

**Checked against the AOSP source:** `carrier_volte_available_bool`, `carrier_wfc_ims_available_bool`,
`carrier_default_wfc_ims_mode_int`, `carrier_wfc_supports_wifi_only_bool`, `additional_nr_advanced_bands_int_array`,
`5g_icon_configuration_string` (and its format), `apn_expand_bool`, `hide_carrier_network_settings_bool`,
`call_forwarding_visibility_bool`, `additional_settings_caller_id_visibility_bool`,
`additional_settings_call_waiting_visibility_bool`, `default_vm_number_string`, `require_entitlement_checks_bool`,
`carrier_settings_enable_bool`, `show_ims_registration_status_bool`, `prefer_2g_bool`, the NR availability
values (1 = NSA, 2 = SA), and the file names and filters of `DefaultCarrierConfigService`.

**Not checked one by one:** all other carrier config keys, including the `iwlan.` and `imssms.` keys; the
SystemUI resource names `ic_5g_plus_mobiledata` and `data_connection_5g_plus`; the CellBroadcastReceiver
resource names and channel format; and the `eccdata` format. Unknown keys and resources are ignored, so a
wrong one simply has no effect.

Where to check:
- Carrier config: `frameworks/base/telephony/java/android/telephony/CarrierConfigManager.java`
- Icon: `frameworks/base/packages/SettingsLib/res/` and `SettingsLib/src/.../mobile/TelephonyIcons.java`
- AT-Alert: `packages/apps/CellBroadcastReceiver/res/values/config.xml` and `strings.xml`
- On a phone: `adb shell dumpsys carrier_config` shows the config that is actually applied

## Changelog

- **1.0.0 beta** – First Android version: carrier config, APNs, carrier ID entry, emergency numbers,
  5G UC icon overlay and AT-Alert overlay. Moved out of the iOS repo into its own repository.
