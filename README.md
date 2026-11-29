# Boardlist — ESP32 Board & Partition Presets

**Maintained by MD.Nirob · RootDeck**

`Boards_Lists.json` is a structured catalog of ESP32-family board profiles and their associated default partition-table CSV presets. It is designed to help firmware tools—particularly **Esp_Droid_Flash**—present board options consistently and provide a convenient starting point for partition-layout configuration.

---

## Catalog at a glance

| Property | Value |
|---|---|
| Profiles | **95** |
| Chip labels | **13** |
| Data format | JSON array |
| Encoding | UTF-8 |
| Profile fields | `BoardName`, `Chip`, `FlashSizeMB`, `fileLink` |

### Chip-family distribution

| Chip label | Profiles |
|---|---:|
| `ESP32` | 31 |
| `ESP32-C2 (ESP8684)` | 2 |
| `ESP32-C3` | 9 |
| `ESP32-C5` | 1 |
| `ESP32-C6` | 3 |
| `ESP32-C61` | 1 |
| `ESP32-H2` | 2 |
| `ESP32-H21` | 1 |
| `ESP32-H4` | 1 |
| `ESP32-P4` | 2 |
| `ESP32-S2` | 19 |
| `ESP32-S3` | 22 |
| `ESP32-S31` | 1 |

---

## Data schema

The root value is an array. Each element is one board/profile entry.

| Key | Type | Description |
|---|---|---|
| `BoardName` | String | Display name of the board or profile. |
| `Chip` | String | Chip-family label used for grouping and compatibility context. |
| `FlashSizeMB` | Number | Flash capacity for this profile, in megabytes. |
| `fileLink` | String (HTTPS URL) | Direct link to the profile's default partition CSV preset. |

### Example

```json
{
  "BoardName": "ESP-EYE",
  "Chip": "ESP32",
  "FlashSizeMB": 4,
  "fileLink": "https://raw.githubusercontent.com/espressif/arduino-esp32/master/tools/partitions/huge_app.csv"
}
```

---

## Suggested integration flow

1. Fetch `boardlist.json` from the repository endpoint configured by the consuming application.
2. Validate that the response is a JSON array and every entry contains the required fields.
3. Group entries by `Chip` for display.
4. Allow selection of a specific board/profile variant.
5. When requested, fetch the selected profile's `fileLink` and validate the CSV.
6. Display the resulting partition layout for review before using it to configure firmware addresses.

The catalog is intended as a preset source—not as a substitute for checking the actual board, firmware build, or flash layout.

## Data integrity and handling

Consumers should:

- Preserve entries with the same `BoardName` when their flash sizes or preset links differ. Do not deduplicate on `BoardName` alone.
- Validate `BoardName` and `Chip` as non-empty strings.
- Validate `FlashSizeMB` as a positive numeric value.
- Accept only valid HTTPS URLs for `fileLink`.
- Handle network errors, timeouts, rate limits, malformed responses, and offline operation gracefully.
- Cache only successfully validated catalog and CSV data, where appropriate.
- Validate CSV syntax, partition offsets, sizes, and flash-capacity bounds before presenting a layout as usable.
- Show the preset's source link and allow users to review or adjust the layout.

## Scope and limitations

This catalog maps board/profile entries to default partition CSV presets. It is **not a complete hardware database** and does not guarantee a preset matches every board or firmware build.

It does not provide USB VID/PID values, boot/reset wiring, flash mode, chip revision, or a guaranteed firmware image layout. A partition CSV is configuration data; it is not a firmware binary.

The JSON hosting URL is configured separately. The `fileLink` values are the individual CSV preset links.

## Contributing / updating

When adding or revising an entry:

1. Verify the board/profile name, chip label, and flash capacity.
2. Choose and verify an appropriate partition CSV preset.
3. Add a complete object using the exact key names and types in this README.
4. Keep profile variants distinct when relevant fields differ.
5. Validate JSON syntax and run the consuming application's catalog tests.
6. Update the catalog counts in this README when the list changes.

Contributions should preserve existing attribution and license notices.

---

## Author and contact

**Created and maintained by MD.Nirob**

- Email: [rootdeckdev01@gmail.com](mailto:rootdeckdev01@gmail.com)
- Instagram: [@virus.exe.isback](https://www.instagram.com/virus.exe.isback/)
- Project identity: **RootDeck**

If you reuse, redistribute, or publish a modified version of this catalog, retain the original author credit and copyright notice. Do not present the original catalog as your own work. Modified versions should clearly identify that they have been changed.

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [`LICENSE`](LICENSE) for the full license text.

**Attribution notice:** In addition to the GPL terms, redistributions must preserve the author attribution and copyright notices in this README or an equivalent prominent documentation file. Modified copies must retain this notice and clearly indicate that they have been modified. This attribution notice is intended as a reasonable additional notice under GPLv3 Section 7(b).

The catalog's partition CSV links point to third-party material. Their contents remain subject to their respective upstream licenses and terms; this repository does not claim ownership of those files.

---

*Boardlist maintained by MD.Nirob · RootDeck*
