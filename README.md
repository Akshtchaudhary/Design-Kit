# Glass Kit

The one shared "Liquid Glass" look and feel for Akshat's apps:
**Claire**, **Island Pill**, **WA Reminders** and **Mac Island**.

## How it works

1. `tokens.json` decides everything: colours, glass blur and tint, corner sizes,
   spacing, text sizes, how springs bounce and which buzz plays when.
2. `python make_kit.py` turns that file into one code file per app:

| App | Generated file | Goes to |
|---|---|---|
| Claire | `glassKit.ts` | `ai-wallet/constants/glassKit.ts` |
| Island Pill | `GlassKit.kt` | `island-pill/app/src/main/java/io/github/islandpill/GlassKit.kt` |
| WA Reminders | `GlassKit.kt` | `whatsapp-reminders/app/src/main/java/io/github/wareminders/ui/GlassKit.kt` |
| Mac Island | `GlassKit.swift` | `mac-island/Sources/GlassKit.swift` |

3. Each app uses those values instead of typing its own numbers, so one change
   here reaches every app.

## Changing the look

```
# edit tokens.json, e.g. change "accent"
python make_kit.py            # writes out/ (to preview)
python make_kit.py --into ..  # copies into the app repos sitting next to this folder
python make_kit.py --check .. # tells you which apps are out of date
```

Then commit and push each app (with `[skip ci]` until you want a build).
Never edit the generated files by hand: they get overwritten.

Springs are written once (damping, stiffness, mass, like Claire) and converted
so they feel the same on Android (`SpringForce`) and on the Mac (SwiftUI `spring`).
