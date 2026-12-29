# Motion-Activated Light with Manual Override

Walk into the hallway and the light comes on. Leave and it switches off after the delay. For a party on the patio, **switch the light on yourself** and it stays on until someone switches it off.

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fandrazek%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fmotion-light%2Fmotion_light_manual_override.yaml)

[View YAML](motion_light_manual_override.yaml) · [All blueprints](../)

## Using the wall switch

| What you want | What to do |
| --- | --- |
| Keep an unlit light on | Switch it on at the wall, on the dashboard or by voice. |
| Keep a motion-activated light on | Switch it **OFF**, then **ON**. Home Assistant needs to see both changes. |
| End the override | Switch it **OFF**. The next clear-to-motion transition can switch it on again. |
| Leave it off while you are still in the room | Switch it **OFF**. It stays off until motion clears and starts again. |

**Only this automation's own switch-ons are timed.** If a sunset automation lights the patio first, motion leaves it alone. Any other automation can still explicitly turn the light off. Sending ON to an already lit light does not transfer control because there is no state change.

## Set up one area

1. Use Home Assistant 2025.4 or newer. Select one `light` or `switch` entity that reports wall-switch changes. For multiple PIRs, create a **Group → Binary sensor group** helper with **All entities** disabled. Use individual sensors as members. Any detection should make the group turn on.
2. Open **Settings → Devices & services → Helpers → Create helper**. Make two helpers dedicated to this automation.

   | Helper | Example | Setup |
   | --- | --- | --- |
   | Toggle | `input_boolean.hall_motion_controlled` | Start **off**. Let the automation manage it. |
   | Timer | `timer.hall_motion_off` | Enable **Restore**. Leave it idle. The automation sets the duration. |

3. Disable older motion rules for the same light. **Migrating from the context-based version?** Keep the old automation disabled for rollback. Create a fresh Toggle because the old override flag had the opposite meaning. Start with the light off and the PIR clear.
4. Use the import button above, or paste [this GitHub file URL](https://github.com/andrazek/home-assistant-blueprints/blob/main/motion-light/motion_light_manual_override.yaml) into **Settings → Automations & scenes → Blueprints → Import blueprint**. Review the preview and import.
5. Choose **Create automation**. Select the motion sensor or group, target, Toggle and Timer. Set a delay in seconds (default **300**, range **1–3600**) and save. Repeat with a separate helper pair for every additional target.

**Optional daylight control.** Select an illuminance sensor to allow automatic switch-on only below the threshold (default **30 lx**). At or above the threshold, or with a missing reading, motion cannot start a new lighting cycle. Manual operation and an existing cycle are unaffected. A change in lux alone never switches the light.

## Quick test

Set a temporary **10-second** delay. Watch the light, Toggle and Timer in Home Assistant. Use real motion and switch changes. **Run actions** skips the trigger information this blueprint needs.

| Test | Expected result |
| --- | --- |
| Walk in, then leave | Toggle turns on. The Timer starts once the PIR actually clears. After 10 seconds the light switches off and the Toggle clears. |
| Move again during the countdown | The Timer cancels. A fresh countdown starts when motion clears again. |
| Switch OFF then ON during the countdown | Toggle stays off, Timer cancels and the light stays on past the original deadline. |
| Switch on from the dashboard while the light is off | Walk in and leave. Motion leaves the light on. |
| Switch off while the PIR is active | The light stays off until the next clear-to-motion transition. |

Restore your preferred delay after testing. The sensor's own occupancy timeout comes **before** the configured delay.

## How it works and what to check

The Toggle records whether motion started the current lighting cycle. The automation sets it before sending ON and clears it on every observed OFF. A separate [Timer](https://www.home-assistant.io/integrations/timer/) handles the countdown. Short queued actions process switch changes while it runs. The automation never tests `context.parent_id` or `context.user_id`. See [Home Assistant Core issue #149110](https://github.com/home-assistant/core/issues/149110) for the original timing problem.

- **Override missed.** Check the target's history for both OFF and ON. If the relay combines reports, wait for the OFF state before switching back on. A switch that cuts power and only reports unavailable cannot reliably signal an override. Simultaneous commands from different controllers may also be indistinguishable.
- **A sensor is offline.** The selected sensor or group must report **off** to start the delay and again to switch off. A [standard binary sensor group](https://www.home-assistant.io/integrations/group/#binary-sensor-light-and-switch-groups) with **All entities disabled** can report off when one PIR is offline and the remaining PIRs are clear. A single offline member no longer blocks the timer. If the selected entity itself reports unknown or unavailable, switch-off is deferred.
- **Light stays on.** Open the automation trace for the group changing to off. In the first action, check `all_clear`, `motion_readings` and `control_readings`. With motion control on and the light on, the clear event should call `timer.start`. After the delay, look for a separate `elapsed` trace. If motion control is off, the light is being left on intentionally.
- **Restart or reload.** A restored active timer can continue. If the timer expired while Home Assistant was offline, an automatically controlled light that is still on and clear gets a fresh delay. An externally lit light with its Toggle off is left alone. Switch changes missed while offline cannot be reconstructed.
- **Device did not respond.** If the target still reports off after 30 seconds, the automation releases an unconfirmed ON. If an OFF fails and the light stays on, the periodic check can schedule a fresh delay. Check device availability and the automation trace. Avoid sharing or manually operating either helper.
- **Updating.** Open **Blueprints → ⋮ → Re-import blueprint** and review the change before applying it to every automation using this blueprint.
