# CMHK 5G SA

A reusable skill for diagnosing CMHK eSIM roaming and 5G SA on iPhone. It guides read-only checks first and requires clear user authorization before changing carrier settings.

## Install in Codex

Run these commands in Terminal:

```sh
mkdir -p ~/.codex/skills
git clone https://github.com/mrleimatt-design/cmhk-5g-sa.git ~/.codex/skills/cmhk-5g-sa
```

Then start a new Codex conversation and invoke `$cmhk-5g-sa`, or describe a CMHK eSIM roaming/5G SA troubleshooting task.

Other AI tools that support the `SKILL.md` convention can use the repository's `SKILL.md` and adapt the installation location to that tool.

## Scope

The skill helps separate cellular registration, data connectivity, and the displayed 5G indicator. It does not prove SA registration or guarantee that a carrier bundle change will enable SA. It identifies the CMHK line by its live carrier identity rather than assuming a SIM slot number, and instructs the agent to leave other lines unchanged.

CarrierSelector changes, APN profile installation, and other device modifications require explicit user direction. CarrierSwitch and AltStore are not part of this skill.
