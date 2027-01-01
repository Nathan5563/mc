# Zoo Minecraft

Modded Minecraft server (Fabric 26.4.1) running on the Yale Zoo, plus the mod list it uses, managed with [packwiz](https://packwiz.infra.link/).
You don't need to touch the files in this repo: the Prism Launcher instance syncs mods from it automatically every time you launch.

**You need:** a Yale Zoo account (any Yale CS account) and the Yale VPN, unless you're on campus.

## 1. Set up the game (one time)

1. Install [Prism Launcher](https://prismlauncher.org/) and sign in with your Microsoft account.
2. Click **Add Instance → Import**, paste this URL, and click OK:
   `https://github.com/Nathan5563/mc/raw/main/zoo-minecraft.zip`
3. Press **Launch**. The first launch downloads the mods (you'll see a small "Updating modpack" window). After that, every launch picks up new mods automatically.
   If Prism asks about Java, let it download **Java 25**.

Want your own extras (minimap, shaders)? Add them to the instance in Prism (Edit → Mods → Download mods). The sync leaves them alone.

## 2. Connect (every time you play)

The server is at **`tick.zoo.cs.yale.edu`**, but the Zoo firewall only lets SSH through, so you connect through an SSH tunnel:

1. Turn on the Yale VPN, unless you're on campus.
2. Open a terminal (Windows: PowerShell; Mac: Terminal) and run this, with your own netid in place of `NETID`:
   ```
   ssh -N -L 25565:localhost:25565 NETID@tick.zoo.cs.yale.edu
   ```
   Log in with your Zoo password (and Duo if asked). After that it **looks frozen. That's normal.** Leave the window open while you play.
3. In Minecraft, go to **Multiplayer → Add Server** and enter the address **`localhost`**. Join.

When you're done, close the game and press **Ctrl-C** in the terminal.

If `tick` is acting up, you can tunnel through any Zoo machine instead:
```
ssh -N -L 25565:tick.zoo.cs.yale.edu:25565 NETID@node.zoo.cs.yale.edu
```

## Troubleshooting

| Problem | Fix |
|---|---|
| ssh: "Could not resolve hostname" / "No route to host" | The VPN is off (or dropped). Reconnect. |
| Minecraft: "Connection refused" | The tunnel window isn't open, or the server is down. Ask Nathan. |
| Minecraft: "Outdated client/server" | Launch through the **Zoo Minecraft** instance in Prism, not a different one. |
| "Updating modpack" fails | Check your internet connection and relaunch. If it keeps failing, send Nathan the error. |
