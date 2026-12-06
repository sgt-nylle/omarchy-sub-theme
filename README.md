# Omarchy Sub Theme (`omarchy-sub-theme`) ⚓🇸🇪

**Swedish Navy (*Kungliga Flottan*) · HSwMS Gotland (A19) · Deep Baltic Navy Blue, Sonar Cyan & Swedish Gold.**

A dark [Omarchy](https://omarchy.org/) desktop theme inspired by [SubWrite](https://subwrite.se) and [TechTools](https://techtools.subwrite.se), paying tribute to Sweden's legendary **Gotland-class (A19) Stirling AIP submarine (`HSwMS Gotland`)**.

<p align="center">
  <img src="preview.png" alt="Omarchy Sub Theme preview — HSwMS Gotland sailing out at night through the Stockholm Archipelago" width="100%">
</p>

---

## Install

Install and apply directly with the Omarchy CLI:

```bash
omarchy theme install https://github.com/sgt-nylle/omarchy-sub-theme.git
```

### Theme & Wallpaper Commands

```bash
# Re-apply the theme at any time
omarchy theme set sub

# Cycle between the 6 included Swedish Navy backgrounds (or press Super + Ctrl + Space)
omarchy theme bg next

# Update all Git-installed Omarchy themes
omarchy theme update

# Remove the theme
omarchy theme remove sub
```

---

## Six Swedish Navy Backgrounds (`2736×1824`)

All six custom wallpapers are rendered at native `2736×1824` (3:2 Retina / Widescreen friendly) and free of distracting text boxes so your terminal and windows stay clean and readable:

<table>
  <tr>
    <td width="50%" align="center">
      <a href="backgrounds/01-stockholm-archipelago-night-patrol.png">
        <img src="backgrounds/01-stockholm-archipelago-night-patrol.png" alt="01 — Stockholm Archipelago Night Departure" width="100%">
      </a>
      <br><b>01 · Stockholm Archipelago Night Departure (Default)</b>
      <br><i>HSwMS Gotland</i> sailing out on the surface at night through <i>Stockholms skärgård</i> in deep Cold War bluedark steel &amp; anechoic tile detail — featuring lower-hull free-flooding limber slots, sculpted turtleback sail fairings, white escape-trunk deck rings, cold exhaust mist drifting past the bridge, a naval escort tug with lattice radar mast, distant Muskö shipyard cranes, and a silver-blue cratered moon.
    </td>
    <td width="50%" align="center">
      <a href="backgrounds/02-robotbat-vastervik-night-patrol.webp">
        <img src="backgrounds/02-robotbat-vastervik-night-patrol.webp" alt="02 — HMS Västervik (R136) Robotbåt Night Patrol" width="100%">
      </a>
      <br><b>02 · HMS Västervik (R136) Robotbåt Night Patrol</b>
      <br>Norrköping-class <i>robotbåt</i> <i>HMS Västervik</i> (R136) at full speed through <i>Stockholms skärgård</i> at night, with <i>HSwMS Gotland</i> surfaced alongside on joint patrol. Profile modelled on the museum ship R142 Ystad (<a href="https://www.robotbatar.se/">robotbatar.se</a>): long raked bow with anchor pocket, faceted Bofors 57 mm turret, 53 cm torpedo tubes on deck, boxy bridge with lattice mast and saucer search radar, forward-angled RBS-15 missile canisters aft, swallow-tailed naval ensign, splinter camouflage and a long gas-turbine wake under a silver-blue moon.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="backgrounds/03-hms-gotland-tactical-blueprint.png">
        <img src="backgrounds/03-hms-gotland-tactical-blueprint.png" alt="03 — HSwMS Gotland Naval Blueprint" width="100%">
      </a>
      <br><b>03 · HSwMS Gotland (A19) Naval Intelligence Blueprint</b>
      <br>Deep bluedark naval engineering &amp; intelligence plate with internal torpedo reload skids, battery &amp; Stirling AIP compartments, escape trunks, acoustic polar signature rose, a ghosted Cold War Project 941 Typhoon (175 m) scale comparison profile, and three cross-sections (<code>SECTION A–A</code>, <code>STERN · X-RUDDER</code>, and <code>BOW · TUBES</code>).
    </td>
    <td width="50%" align="center">
      <a href="backgrounds/04-baltic-sonar-silent-running.png">
        <img src="backgrounds/04-baltic-sonar-silent-running.png" alt="04 — Baltic Thermocline Silent Running" width="100%">
      </a>
      <br><b>04 · Baltic Thermocline — Silent Running (Clean Tactical Vibe)</b>
      <br>Deep abyssal bluedark cat-and-mouse scene below the halocline: <i>HSwMS Gotland</i> in full anechoic-tiled stealth trim with red-rigged conn windows and CSU 90-2 flank hydrophone staves pinging a massive Project 941 Typhoon-class submarine lurking in the distant sonar shadow above a sunken warship and tethered naval mine.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="backgrounds/05-dawn-torpedo-run.png">
        <img src="backgrounds/05-dawn-torpedo-run.png" alt="05 — Periscope Convoy Torpedo Run" width="100%">
      </a>
      <br><b>05 · Periscope Convoy Torpedo Salvo (Cold War Bluedark Twilight)</b>
      <br>Attack periscope view in moody Cold War bluedark twilight with optical lens condensation droplets and stadia rangefinding crosshairs locked onto a 4-ship naval surface group as a two-torpedo <i>Torped 62</i> salvo streaks submerged beneath the dark-blue swell.
    </td>
    <td width="50%" align="center">
      <a href="backgrounds/06-xmas-periscope-patrol.webp">
        <img src="backgrounds/06-xmas-periscope-patrol.webp" alt="06 — Baltic Xmas Periscope Patrol" width="100%">
      </a>
      <br><b>06 · Baltic Xmas Periscope Patrol (Holiday Edition)</b>
      <br><i>HSwMS Gotland</i> at periscope depth beneath the calm Baltic Sea on a snowy winter night, sporting a festive red-and-white Santa hat perched on the attack periscope against a starry sky, silver-blue moon, and distant archipelago cabin glow.
    </td>
  </tr>
</table>

---

## Color Palette (`colors.toml`)

Every Omarchy 4.5 surface (Hyprland borders, Quickshell bar, menus, launcher, lock screen, Alacritty/Ghostty/Kitty/Foot terminals, Neovim, VS Code, `btop`, and GTK/icons) is generated from `colors.toml`:

| Role | Token | Hex | Description |
| :--- | :--- | :--- | :--- |
| **Background** | `background` | `#07162c` | Deep Baltic Navy CIC Surface |
| **Dark Background** | `dark_background` | `#040e1d` | Abyssal Navy Trench |
| **Darker Background** | `darker_background` | `#020812` | Keel Black-Navy Scrim |
| **Elevated Surface** | `lighter_background` | `#0f2b52` | Elevated Navy Card / Cursor Line |
| **Foreground** | `foreground` | `#e2eeff` | Crisp Naval Readout White-Blue |
| **Bright Foreground** | `bright_foreground` | `#f8fbff` | Periscope Glint Peak White (Cursor) |
| **Muted / Hairline** | `muted` / `hairline` | `#5b82b8` / `#1b457d` | Steel-Navy Comments & Frame Borders |
| **Primary Accent** | `accent` / `cyan` | `#38bdf8` / `#67e8f9` | Periscope & Sonar Telemetry Cyan |
| **Selection** | `selection` | `#164682` | Tactical Navy Selection Highlight |
| **Yellow / Gold** | `yellow` / `bright_yellow` | `#fecc02` / `#fde047` | Swedish Naval Ensign Gold (*Örlogsflagga*) |
| **Blue** | `blue` / `bright_blue` | `#5494f7` / `#82b5ff` | Royal Swedish Navy Blue |
| **Green** | `green` / `bright_green` | `#34d399` / `#4ade80` | Passive Sonar Contact Green |
| **Red** | `red` / `bright_red` | `#ff5c5c` / `#ff8585` | SubWrite Torpedo / Red Alert |
| **Magenta** | `magenta` / `bright_magenta` | `#a78bfa` / `#c4b5fd` | ESM / Acoustic Intercept Violet |

### Included Theme Assets
- `colors.toml` — Complete Omarchy 4.5 semantic token & 16-slot ANSI palette
- `shell.bar.toml`, `shell.controls.toml`, `shell.lock.toml`, `shell.launcher.toml`, `shell.menu.toml`, `shell.popups.toml`, `shell.tooltip.toml` — Coordinated Navy Blue Quickshell bar, menus, and lock screen
- `icons.theme` — `Yaru-blue` icon theme selection
- `unlock.png` & `preview-unlock.png` — Custom `HSwMS Gotland (A19)` lock/unlock emblem
- `backgrounds/` — 6 original `2736×1824` wallpapers

---

## Community & Related Projects

- **Discord Community:** [https://discord.gg/9uXbaunJb](https://discord.gg/9uXbaunJb)
- **macOS Port:** [`sgt-nylle/macos-sub-theme`](https://github.com/sgt-nylle/macos-sub-theme)
- **Windows 11 Port:** [`sgt-nylle/windows-sub-theme`](https://github.com/sgt-nylle/windows-sub-theme)
- **SubWrite (Submarine Typing Game):** [https://subwrite.se](https://subwrite.se) ([`sgt-nylle/subwrite`](https://github.com/sgt-nylle/subwrite))
- **TechTools:** [https://techtools.subwrite.se](https://techtools.subwrite.se) ([`sgt-nylle/techtools`](https://github.com/sgt-nylle/techtools))

---

## License

Released under the [MIT License](LICENSE). Created by [sgt-nylle](https://github.com/sgt-nylle) ([subwrite.se](https://subwrite.se) / [techtools.subwrite.se](https://techtools.subwrite.se)).

---

### ⚓ Design & Aesthetic Notes
The visual identity, naming conventions, and UI themes across this project are inspired by vintage Swedish naval and maritime defense computing aesthetics (cold-war CRT telemetry, green/amber phosphors, sonar consoles). 

This is purely a stylistic and retro-computing design choice. The project has no official affiliation with the Swedish Armed Forces (Försvarsmakten) or any military organization.

