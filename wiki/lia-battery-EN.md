# lia battery — Battery Monitoring

> **Note:** You don't type these commands yourself. Just tell Claude what you need — Claude uses these tools automatically in the background. This page documents the technical reference.


`lia battery` monitors all battery entities automatically. No manual list needed — auto-discovery via `device_class: battery`.

---

## Subcommands

### lia battery status

Shows all batteries grouped by level.

```
lia battery status         Critical (<10%) | Low (<20%) | OK | Unknown
lia battery status --json  JSON for Claude
```

Shows per device: name, percentage, last change.

### lia battery card

Generates dashboard card YAML for Claude to insert directly.

```
lia battery card                       Native HA Markdown card
lia battery card --mushroom            Mushroom variant (HACS required in Home Assistant 2026.11)
lia battery card --exclude E1,E2       Exclude entities (phone, tablet etc.)
lia battery card --todo <entity>       Todo list for purchases (default: todo.batterien_einkaufsliste)
lia battery card --json                Card definition as JSON for Claude
```

---

## Todo List Integration

1. Tell Claude: *"Build a battery monitoring automation with a todo list"*
2. Claude creates the automation tailored to your system
3. The automation checks all batteries daily
4. Low batteries automatically appear on the todo list
5. After replacement (level back above threshold) they disappear automatically

Claude uses the canonical L0 template `l0_battery_low_alert` as a base and adapts it to your entities — no manual configuration needed.

### Exclude

Devices not to monitor (phones, tablets, laptops):
- When creating: tell Claude *"Exclude phone and tablet"*
- In dashboard card: `--exclude sensor.phone_battery,sensor.tablet_battery`

---

## Dashboard Card

Card automatically shows all batteries sorted by level. Claude inserts the card directly into the dashboard.

---

*lily-agent · smarthomelily · GPL v3*
