<p align="center">
  <img src="https://raw.githubusercontent.com/hoopsmc/hoi4-engine-accelerator/main/docs/images/logo.png" width="96" height="96" alt="HOI4 Engine Accelerator">
</p>

<h1 align="center">HOI4 Engine Accelerator</h1>

<p align="center">
  A project to speed up long <em>Hearts of Iron IV</em> campaigns and mod tests on Windows, macOS and Linux.
</p>

<p align="center">
  <a href="https://hoi4factory.app"><img src="https://hoi4factory.app/img/workshop/cards/website.gif" width="100%" alt="HOI4 Factory website"></a>
  <a href="https://hoi4factory.app/wiki/tools/accelerator"><img src="https://hoi4factory.app/img/workshop/cards/docs.gif" width="100%" alt="Documentation"></a>
  <a href="https://discord.gg/rAXesGcT2t"><img src="https://hoi4factory.app/img/workshop/cards/discord.gif" width="100%" alt="HOI4 Factory Discord"></a>
  <a href="https://www.youtube.com/@ChaosRedux"><img src="https://hoi4factory.app/img/workshop/cards/youtube.gif" width="100%" alt="Chaos Redux on YouTube"></a>
</p>

<p align="center">
  <a href="https://github.com/hoopsmc/hoi4-engine-accelerator#readme"><img alt="Status" src="https://img.shields.io/badge/Status-in%20testing%2C%20no%20release%20yet-d29922"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/hoopsmc/hoi4-engine-accelerator"></a>
  <a href="https://ko-fi.com/hoopsmccann"><img alt="Ko-fi" src="https://img.shields.io/badge/Ko--fi-Support%20the%20Project-ff5e5b?logo=kofi&logoColor=white"></a>
  <a href="https://github.com/hoopsmc/hoi4-engine-accelerator/issues"><img alt="Issues" src="https://img.shields.io/badge/Bugs%20%26%20Ideas-Issues-24292f?logo=github&logoColor=white"></a>
</p>

> [!IMPORTANT]
> **In testing.** This repository contains the design and test plan. The source code and a downloadable release are not available yet.

<p align="center">
  <img src="docs/images/banner.webp" width="100%" alt="HOI4 Engine Accelerator: a gauge in a gold gear, with eight module groups and their switches in the safe profile">
</p>

## What it is for

After changing a supply rule, you might run a campaign for a year to see where the front settles. To trust a faster simulation, you need to know whether the same armies end up in the same places.

The [test plan](docs/CORRECTNESS-CRITERIA.md) calls for four runs of 365 days each, two without the accelerator and two with it. Comparing monthly saves shows when the runs first differ. The diagrams below describe the design.

<table>
  <tr>
    <td>
      <a href="docs/images/card-loop.webp"><img src="docs/images/card-loop.webp" width="312" align="left" alt="A round of testing a mod: change the mod, play months, read the result"></a>
      <b>Faster test runs</b><br>
      Autonomous play, mod testing, balancing, regression tests and long campaign simulation, where waiting for game days is the slow part.
    </td>
  </tr>
  <tr>
    <td>
      <a href="docs/images/card-systems.webp"><img src="docs/images/card-systems.webp" width="312" align="left" alt="Windows, macOS and Linux above the accelerator, with Live Tools, the kit and Setup below"></a>
      <b>One project, three systems</b><br>
      The plan covers Windows, macOS and Linux. [Setup](https://github.com/hoopsmc/HOI4-Mod-Setup) would install the accelerator separately so [Live Tools](https://github.com/hoopsmc/HOI4-Live-Tools) could use it for selected tests.
    </td>
  </tr>
  <tr>
    <td>
      <a href="docs/images/card-correct.webp"><img src="docs/images/card-correct.webp" width="312" align="left" alt="The saves of a plain and an accelerated run are compared"></a>
      <b>Correct before fast</b><br>
      Campaigns and published results stay unaccelerated until equal saves are shown for that game build. <a href="docs/CORRECTNESS-CRITERIA.md">Criteria</a>.
    </td>
  </tr>
  <tr>
    <td>
      <a href="docs/images/card-switches.webp"><img src="docs/images/card-switches.webp" width="312" align="left" alt="Six switches and their positions in the safe and the fast profile"></a>
      <b>A switch for every part</b><br>
      Each optimization is a module of its own, so a changed result can be traced to one module and that module turned off. The picture shows six switches of the two <a href="docs/PROFILES.md">profiles</a>.
    </td>
  </tr>
  <tr>
    <td>
      <a href="docs/images/card-build.webp"><img src="docs/images/card-build.webp" width="312" align="left" alt="A verified game build runs the modules, any other build runs the plain game"></a>
      <b>Per game build</b><br>
      A game build that is not verified runs the plain game, and the reason is recorded.
    </td>
  </tr>
  <tr>
    <td>
      <a href="docs/images/card-upstream.webp"><img src="docs/images/card-upstream.webp" width="312" align="left" alt="HOI4-Perf-Accelerator with its four SDKs and the macOS shim lead into the accelerator"></a>
      <b>Built on existing work</b><br>
      The Windows side starts from <a href="https://github.com/nsYW/HOI4-Perf-Accelerator">HOI4-Perf-Accelerator</a> and its SDKs, the macOS side from a fork of it. <a href="ARCHITECTURE.md#upstream">Pinned sources</a>.
    </td>
  </tr>
</table>

## Game licence

The accelerator changes the code of the running game in memory. Hearts of Iron IV is used under the Paradox end user licence agreement. Whether that agreement permits such a plugin has not been assessed by this project. Each user decides whether to use it.

## Documents

- [Direction and milestones](docs/DIRECTION.md)
- [Architecture](ARCHITECTURE.md)
- [What the upstream plugin changes in the game](docs/CHANGES.md)
- [Profiles](docs/PROFILES.md): the safe profile for agents and the fast profile for throwaway runs
- [Correctness criteria](docs/CORRECTNESS-CRITERIA.md)
- [Release format](docs/RELEASE-FORMAT.md): planned layout for [Setup](https://github.com/hoopsmc/HOI4-Mod-Setup) and [Live Tools](https://github.com/hoopsmc/HOI4-Live-Tools)
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md)

## HOI4 Factory tools

The wiki has a guide to [this tool](https://hoi4factory.app/wiki/tools/accelerator) and to [all the others](https://hoi4factory.app/wiki/tools).

| Tool | What it does | How to get it |
| --- | --- | --- |
| [HOI4 Agentic Setup](https://github.com/hoopsmc/HOI4-Mod-Setup) | Prepares a new or existing mod for AI agents, installs the tools and keeps them updated. | [Desktop app](https://hoi4factory.app/downloads) or [browser ZIP export](https://hoi4factory.app/setup/) |
| [Agentic HOI4 Modding](https://github.com/hoopsmc/Agentic-HOI4-Modding) | Teaches a coding agent to plan, build and test a whole mod, with skills, specialist agents, an offline wiki and checks. | [Desktop](https://hoi4factory.app/downloads) or [browser Setup](https://hoi4factory.app/setup/) |
| [HOI4 Agent Tools](https://github.com/hoopsmc/hoi4-agent-tools) | Looks up script, finds errors, edits and draws maps, focus trees, technologies, windows and events, and tests mechanics. | [Desktop Setup](https://hoi4factory.app/downloads) |
| [HOI4 Imagegen](https://github.com/hoopsmc/hoi4-imagegen-mcp) | Makes all the art of a mod: icons, portraits, flags, event pictures, unit counters, buildings, interface skins and animated sprites. | [Desktop Setup](https://hoi4factory.app/downloads) |
| [HOI4 Portrait Workflow](https://github.com/hoopsmc/comfyui-hoi4-portraits) | Makes painted leader portraits from photos or descriptions with ComfyUI, restores old photos and exports single pictures or whole folders. | [Desktop Setup](https://hoi4factory.app/downloads) with ComfyUI or RunPod |
| [HOI4 Blender Tools](https://github.com/hoopsmc/hoi4-blender-tools) | Opens, edits, checks, previews and exports the game’s 3D models and animations. | [Desktop Setup](https://hoi4factory.app/downloads)’s 3D workflow or separate add-on |
| [HOI4 Live Tools](https://github.com/hoopsmc/HOI4-Live-Tools) | Lets an agent use the running game: test a mod, read the campaign, give orders like a player and play whole campaigns. | [Desktop Setup](https://hoi4factory.app/downloads) on Windows and macOS. Separate Linux reader |
| [HOI4 Script Extender](https://github.com/hoopsmc/hoi4-script-extender) | Gives mods abilities the game’s own script does not have: new moments to react to, map changes, light and weather, camera scenes, windows and rules. | [Downloads and supported platforms](https://github.com/hoopsmc/hoi4-script-extender/releases/latest) |
| [HOI4 Engine Accelerator](https://github.com/hoopsmc/hoi4-engine-accelerator) | Explores a faster game simulation for test campaigns with the same outcome. | Experimental, no release yet |
| [ChaosX Bot](https://github.com/hoopsmc/chaosx-discord-bot) | Answers questions about Chaos Redux and Factory tools in Discord. | Separate Discord bot |

## License

[MIT](LICENSE). See [NOTICE](NOTICE). Hearts of Iron IV is a trademark of Paradox Interactive AB. This is an independent project, not affiliated with or endorsed by Paradox Interactive.
