# Home Assistant blueprints

Choose a blueprint, import it once and create an automation for each room or light. Each guide includes the required helpers, example settings and a quick test.

## [Motion-Activated Light with Manual Override](motion-light/)

Walk through the hallway and the light switches off after you leave. Switch it on yourself and it stays on. If motion already turned it on, switch **OFF → ON** to keep it on. Works with a light or relay, a single motion sensor or a group, and an optional lux sensor.

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fandrazek%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fmotion-light%2Fmotion_light_manual_override.yaml)

[Setup and tests](motion-light/) · [View YAML](motion-light/motion_light_manual_override.yaml)

## [Aqara Cube T1 Pro + T1M](aqara-cube-t1-pro-t1m/)

Shake for power, slide for a preset and twist to dim. The six faces control the white centre, the colour ring or both through Zigbee2MQTT.

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fandrazek%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Faqara-cube-t1-pro-t1m%2Faqara_cube_t1_pro_t1m.yaml)

[Room setup and gestures](aqara-cube-t1-pro-t1m/) · [Printable stickers](aqara-cube-t1-pro-t1m/#print-the-stickers) · [View YAML](aqara-cube-t1-pro-t1m/aqara_cube_t1_pro_t1m.yaml)

<a href="aqara-cube-t1-pro-t1m/#print-the-stickers"><img src="aqara-cube-t1-pro-t1m/images/cube-stickers.png" width="330" alt="Six printable stickers for the Cube T1 Pro"></a>

**Already using the Cube blueprint?** Its folder has changed. [Refresh the saved source URL](aqara-cube-t1-pro-t1m/#readme) once to keep future updates working. Your existing automations can continue using their local copy.

## Import without the button

Open **Settings → Automations & scenes → Blueprints → Import blueprint**. Paste the GitHub address of the relevant YAML file linked above. Review it before importing. To update an existing copy from the same address, choose **⋮ → Re-import blueprint** and review the changes for all automations using it.
