# Sekem Farms Mapper — macOS

This is the macOS version of [farm-collect-ERP-Maps](https://github.com/Mohamedramadan33/farm-collect-ERP-Maps).

It builds `.dmg` installers for Apple Silicon and Intel Macs via the **Build macOS App (DMG)** GitHub Action.

Because the app is unsigned, macOS may block it on first launch. After copying the app to Applications, run:

```bash
xattr -cr "/Applications/Sekem Farms Mapper.app"
```

Then open the app normally.
