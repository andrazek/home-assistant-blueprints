# Aqara Cube T1 Pro + T1M

**Picture up, slide to choose, twist to dim.** This Home Assistant blueprint lets a [Cube T1 Pro](https://www.zigbee2mqtt.io/devices/CTP-R01.html) control the white centre and RGB ring of a T1M ceiling light through Zigbee2MQTT. Import it once and create one automation per room.

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fandrazek%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Faqara-cube-t1-pro-t1m%2Faqara_cube_t1_pro_t1m.yaml)  
[View the YAML](aqara_cube_t1_pro_t1m.yaml) · [Set up a room](#set-up-a-room) · [Print the stickers](#print-the-stickers)

**Already imported from the repository root?** The YAML and inputs are unchanged. Use the import button above once to update the source URL. If Home Assistant offers to replace `andrazek/aqara_cube_t1_pro_t1m.yaml`, confirm only if that is the path used by your automations and you have no local edits to keep. If you use a custom path, keep it and update just the local blueprint's `source_url` under `blueprint:` to the [new GitHub file URL](https://github.com/andrazek/home-assistant-blueprints/blob/main/aqara-cube-t1-pro-t1m/aqara_cube_t1_pro_t1m.yaml). Reload automations after a manual edit. Existing room settings and helpers can stay in place.

## How to use the cube

**Shake** to turn both lights off if either is on. Shake again for 65% white and a warm orange ring at 20%. You can twist straight away. The cube keeps the last selected face and defaults to white if there's no history.

**Roll** the cube 90° or 180° on the table to select what to dim without changing the preset. **Slide** it a short distance with your chosen picture on top to activate a preset. Slide again on the same face to try another colour, pattern or effect.

| Face up | Slide | Twist | Double-knock on the table |
| --- | --- | --- | --- |
| 1 ☀️ Sun | 100% white with adaptive colour temperature | White | Toggle white |
| 2 📖 Book | 100% warm white at 2900 K | White | Toggle white |
| 3 🎨 Paint | Shuffle 8 solid colours | Ring | Toggle ring |
| 4 🌈 Rainbow | Cycle through 12 static patterns | Ring | Toggle ring |
| 5 ✨ Magic | Cycle through 13 animated effects | Ring | Toggle ring |
| 6 🌙 Moon | Both at 50% from 06:00 to noon, 1% otherwise | Both | No light change |

**Twist** clockwise to brighten or anticlockwise to dim. A quarter turn changes brightness by 20 percentage points. Dimming stops at **1%**. Faces 1–5 adjust only a channel that's already on. Moon starts from the brighter lit channel and sets both to the same new level, so it can bring the other channel on. Twisting leaves a fully dark room dark.

**For a quiet bedtime**, slide Paint until you like the colour, then slide Moon once. Moon requests brightness only, keeping the ring colour and white tone. It uses Home Assistant's local time and never runs on a schedule. Shake to turn everything off.

## Print the stickers

<p align="center">
  <img src="images/cube-stickers.png" width="510" alt="Sticker layout. Top row from left to right: 1 Sun, 2 Book, 3 Paint. Bottom row: 4 Rainbow, 5 Magic, 6 Moon.">
</p>

**[Download the vector SVG](https://raw.githubusercontent.com/andrazek/home-assistant-blueprints/main/aqara-cube-t1-pro-t1m/images/cube-stickers.svg)** · **[Download the 600 dpi PNG](https://raw.githubusercontent.com/andrazek/home-assistant-blueprints/main/aqara-cube-t1-pro-t1m/images/cube-stickers.png)**

Print one sheet per cube on adhesive paper at **actual size (100%)**. If your print app ignores the scale, set the full image width to **120 mm** and height to **80 mm**. Each circle should measure **36 mm** across. Cut along the grey outlines.

Before covering the numbers, check the top face using the cube's **Side** sensor or the `side` value in a Zigbee2MQTT slide message. Match the top row to faces **1, 2, 3** and the bottom row to **4, 5, 6**. Keep the battery-cover seam clear.

## Set up a room

1. **Check the devices.** Use Home Assistant 2025.4 or newer with MQTT and Zigbee2MQTT. Set the cube to **Action mode** (`action_mode`). Check that the T1M has separate white and RGB light entities. For Rainbow and Magic, configure the ring in [Aqara Advanced Lighting](https://github.com/absent42/Aqara-Advanced-Lighting). The blueprint uses its segment and dynamic effect actions directly.
2. **Import once.** Click the import badge above, then **Preview → Import blueprint**. Alternatively, open **Settings → Automations & scenes → Blueprints → Import blueprint** and paste the [GitHub file URL](https://github.com/andrazek/home-assistant-blueprints/blob/main/aqara-cube-t1-pro-t1m/aqara_cube_t1_pro_t1m.yaml).
3. **Create one memory helper per cube.** Go to **Settings → Devices & services → Helpers → Create helper → Text**. Set minimum length to **0**, maximum length to **100** or more and leave the initial value empty. An existing v4 or v5 helper can be reused for the same cube.
4. **Disable older automations for this cube** to avoid duplicate actions. Open **Blueprints**, find **Aqara Cube T1 Pro + T1M • Six faces (Zigbee2MQTT)** and choose **Create automation**.
5. **Fill in the room settings** using your own values. The examples below are placeholders.

| Field | Example | What to select |
| --- | --- | --- |
| Cube MQTT topic | `zigbee2mqtt/MyCube` | Exact, case-sensitive JSON topic. Omit `/action` and wildcards. |
| T1M white centre | `light.ceiling_white` | The tunable white light |
| T1M RGB ring | `light.ceiling_rgb` | The colour light on the same fixture |
| Text helper | `input_text.mycube_memory` | A dedicated helper for this cube |
| Cube side sensor (optional) | `sensor.mycube_side` | The cube's numeric Side sensor, if available |

**Before saving**, open **Sun and Book**. If you don't use Adaptive Lighting, disable it here. Sun will use a fixed 4200 K. Otherwise, check the profile below. Save the automation, then try sliding Sun and turning left a quarter turn. White should drop to about 80% while the ring stays unchanged.

For another room, repeat steps 3–5 with a **different topic, helper and pair of lights**. Each room remembers its own face, brightness levels and preset positions.

### Adaptive Lighting

Use one active [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) profile for the white centre. Leave the RGB ring out. To keep the white tone following the sun while the cube controls brightness, use these settings on a dedicated profile.

| Setting | Recommended value |
| --- | --- |
| Adapt Color / Adapt Brightness | On / Off |
| `take_over_control` / `take_over_control_mode` | `true` / `pause_changed` |
| `adapt_only_on_bare_turn_on` / `only_once` | `true` / `false` |
| `autoreset_control_seconds` | `0` |

Book holds a fixed warm tone. Slide Sun to resume adaptation even when the light is already on. Changes to a shared profile affect its other lights too.

## Customise each room

- **Power, dimming and colours** sets the two shake-on brightness levels, twist sensitivity and Paint order. Shuffling uses all eight colours before repeating and avoids consecutive duplicates. Turn it off for pink, red, orange, yellow, green, turquoise, blue and purple in order.
- **Sun and Book** sets the fixed white temperatures and controls whether the automation calls Adaptive Lighting.
- **Moon** sets the two brightness levels and the morning start and end hours. The end hour is excluded. The window can cross midnight. Equal hours always use the night level.

Paint, Rainbow and Magic leave white alone and keep the ring's brightness if it's already lit. From off, Paint and Rainbow start at 60% and Magic at 35%. Each face remembers its place independently.

<details>
<summary>Magic effect order and flashing-light option</summary>

Galaxy, Daydream, Little Fluffy Clouds, Sunset, Dinner, Autumn, Tangerine Dream, Holiday, Meteor, Party, Ride the Lightning, Warehouse and Alert.

**Alert flashes red rapidly.** Disable **Include the rapid red Alert effect** to skip it. For steady light, choose Paint or Rainbow.

</details>

## Troubleshooting and updates

- **A twist adjusts the wrong light.** A rotation may report only an angle. A change in mid-air can go unreported. Roll the cube onto the desired face on the table or slide once to confirm the face and activate its preset.
- **Nothing happens.** Test with the physical cube. **Run actions** has no MQTT gesture. Check that the exact topic receives JSON with `action` and that slides include `side` from 1 to 6. Check Home Assistant notifications for helper or light selection errors.
- **Presets repeat or skip.** Check that each room has a separate helper and only one automation listens to that cube. Pause briefly between gestures. Repeat slides within 350 ms and knocks within 650 ms on the same face are ignored.
- **Patterns or effects fail.** Check the ring target and test `aqara_advanced_lighting.set_segment_pattern` with `segment_1` or `aqara_advanced_lighting.set_dynamic_effect` with `t1m_galaxy` in **Developer Tools → Actions**. See the [service examples](https://github.com/absent42/Aqara-Advanced-Lighting/blob/main/docs/services.md).
- **Update all rooms.** In **Blueprints**, open the blueprint's **⋮ → Re-import blueprint** menu. Review changes first. All automations using the imported copy will use the new version.
