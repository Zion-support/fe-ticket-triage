# Ticket triage

Step 1 of the [FS-90 field visit](https://ziontechgroup.com/zion-app-network/app-network-batch49-sept26.html).

[English](https://ziontechgroup.com/fe-ticket-triage/) · [Português](https://ziontechgroup.com/fe-ticket-triage/pt/) · [Español](https://ziontechgroup.com/fe-ticket-triage/es/) · [Français](https://ziontechgroup.com/fe-ticket-triage/fr/) · [Deutsch](https://ziontechgroup.com/fe-ticket-triage/de/)

A scanner stopped charging at 08:40. There is a spare at the counter. Does shipping have to stop?

Review three checks, open the suggested decision, or reset the exercise. The page works locally in the browser. It sends no answers and makes no service booking, purchase or dispatch. Direct links connect all six steps in the selected language.

## Maintenance

The [shared renderer](https://github.com/Zion-support/zion-app-network/blob/main/scripts/render_field_visit.py) uses [localized cases](https://github.com/Zion-support/zion-app-network/blob/main/_data/field-visit.json). From the network repository, run `python3 scripts/render_field_visit.py --projects /path/to/staging` and copy the generated `fe-ticket-triage` files here. Repeat with `--check` to verify the staged files.

[Network links](ZION_APP_NETWORK.md) · [Zion Tech Group](https://ziontechgroup.com/en/) · [Plans](https://ziontechgroup.com/en/plans/) · [Free Discovery](https://ziontechgroup.com/en/discovery/#dq)
