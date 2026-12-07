# sms

The message centre, and SMS between operators.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: gsup-smsc-proto, sms-coding-utils.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/sms`), `make deb`, the PPA.

## Files (9)

| file | from osmo-operator |
|---|---|
| `configs/sms-routing.conf` | same path |
| `network/setup-wan-sms.sh` | same path |
| `operateur/run_modules/22-smsc.sh` | same path |
| `scripts/send-mt-sms.sh` | same path |
| `scripts/sms-interop-relay.py` | same path |
| `scripts/sms-routing-setup.sh` | same path |
| `scripts/sms-sip-vers-gsm.py` | same path |
| `scripts/sms_notify.py` | same path |
| `scripts/smsc-start.sh` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
