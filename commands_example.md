# ORRH CLI quick start

Support Launching Player, Hosting and rendering characters.

For general help, run:
    `.\OnlyRetroRobloxHere.exe --help`

Notes
- The same executable supports both GUI and CLI. When using CLI, the app runs as a console process and the shell waits for completion.
- Map paths may be absolute or relative to the maps directory.
- Render base64 output is wrapped between markers:
    `CLISTARTDATA{ "data": "<base64>" }CLIENDDATA`

Examples

1) Launch a 2013L client to connect to localhost:53640

    `.\OnlyRetroRobloxHere.exe --play --client 2013L --ip 127.0.0.1 --port 53640`

2) Launch a 2013L server without render:

    `.\OnlyRetroRobloxHere.exe --host --client 2013L --port 53640 --map "StarterPlace.rbxlx"`
    > Tip: If your “no render” mode requires disabling 3D, omit any rendering flags. (Rendering is enabled unless you explicitly configure a headless/no-3D host in settings.)

3) Launch a 2008M server with rendering and autosave enabled:

    `.\OnlyRetroRobloxHere.exe --host --client 2008M --port 53640 --map "StarterPlace.rbxlx" --enable-rendering --enable-autosave`
    > Optional autosave tuning:
    > --autosave-changes-per-player 200 --autosave-check-interval 1200 --autosave-cooldown 600

4) Make a render using a character.json and output PNG as base64:

    `.\OnlyRetroRobloxHere.exe --render --client 2012M --character ".\player.json" --out64`
    > Output appears as:
    > CLISTARTDATA{ "data": "<base64>" }CLIENDDATA

5) Make a render using a character.json and save PNG to the desktop:

    `.\OnlyRetroRobloxHere.exe --render --client 2012M --character ".\player.json" --out "$env:USERPROFILE\Desktop\ORRH_Render.png"`

6) Host with an explicit map path (absolute):

    `.\OnlyRetroRobloxHere.exe --host --client 2010M --port 53640 --map "C:\ORRH\maps\StarterPlace.rbxlx"`



---


Advanced (optional)

- Use base64-encoded character JSON for render:
    `.\OnlyRetroRobloxHere.exe --render --client 2012M --charb64 "<base64-of-character.json>" --out64`
- Render to a specific file without base64:
    `.\OnlyRetroRobloxHere.exe --render --client 2012M --character ".\character.json" --out ".\render.png"`

character_example.json
- A minimal `character_example.json` is included in the readme folder.
- Colors accept either BrickColor IDs (recommended) or hex (“#RRGGBB” / “0xRRGGBB”). Hex values are mapped to the nearest BrickColor.

Troubleshooting

- “Prompt appears before base64”: ensure you’re running from a console and using the CLI flags; the app prints only after the render output is stable.
- “Map not found”: use an absolute path or a path relative to your configured maps directory.
- “Client missing”: verify the client folder exists and matches the name you pass in --client.
