---
name: web-screenshots
description: Screenshot and inspect a web page in a headless browser with playwright-cli. Use to check UI changes visually.
---

# Web screenshots

Run from a scratch folder in the temp directory, because it writes `.playwright-cli/` and screenshots into the current folder.

```powershell
playwright-cli -s=<name> open <url> --config=<this-skill-folder>/hidpi.json   # desktop: 1400x1000, 2x density. phone.json: 390x844, touch
playwright-cli -s=<name> run-code --filename=<this-skill-folder>/ready.js     # repeat after each navigation
playwright-cli -s=<name> resize 1904 940                          # only for another window size
playwright-cli -s=<name> screenshot --filename=page.png
playwright-cli -s=<name> screenshot "<selector>" --hires --filename=part.png
playwright-cli -s=<name> console error
playwright-cli -s=<name> close
```

- Pick your own session `<name>`: other agents share the machine.
- Local `file:///` pages open only with one of these configs.
- Screenshots are 1x unless you pass `--hires`.
- `ready.js` waits for network, fonts and images, not for animations. Wait on the element or state you expect.
- For anything beyond these commands: `playwright-cli --help`.
- Close the session and delete the scratch folder when done.
