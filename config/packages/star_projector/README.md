# Star Projector (LocalTuyaIR)

This package adds Home Assistant control for an IR star projector through:

- `remote.umnyi_ik_pult`
- LocalTuyaIR Remote Control (`localtuya_rc`)

## What is included

- A control group: `group.star_projector_controls`
- A learning group: `group.star_projector_learning`
- Learn scripts: `script.star_projector_learn_*`
- Control scripts: `script.star_projector_*`

## First-time setup (required)

1. Run each script from `group.star_projector_learning`.
2. When Home Assistant asks for input, press the matching key on the physical projector remote.
3. Repeat until all required keys are learned.

Commands are saved for device name:

- `Star Projector`

## Daily use

Use scripts from `group.star_projector_controls`:

- Power
- Nebula/Stars/Rotation toggles
- Brightness up/down
- Speed up/down
- Timer 1H / 2H

## Notes

- If your physical remote uses different keys, keep the script names and relearn commands with the same command labels.
- If you want additional keys (for example, color or mode presets), duplicate an existing learn/send script pair and adjust the command label.
