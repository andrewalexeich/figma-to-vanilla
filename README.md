# Figma to Vanilla

<p align="center">
  <strong>From Figma designs to production-ready websites.</strong>
  <br>
  A modular AI agent skill for building responsive websites with HTML, CSS, and Vanilla JavaScript.
</p>

<p align="center">
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML">
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/CSS">
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="Vanilla JavaScript">
  </a>
  <a href="https://www.figma.com/">
    <img src="https://img.shields.io/badge/Figma-MCP-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma MCP">
  </a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#who-is-this-project-for">Who Is This Project For?</a> ·
  <a href="#features">Features</a> ·
  <a href="#technology-stack">Technology Stack</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#agent-compatibility">Agent Compatibility</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#workflow">Workflow</a> ·
  <a href="#limitations">Limitations</a>
</p>

---

## Overview

**Figma to Vanilla** is a modular AI agent skill designed to turn Figma designs into accurate, responsive, and maintainable websites using native web technologies.

It provides AI agents with a structured development methodology for building websites from Figma designs — from design analysis and layout implementation to responsive behavior, animations, visual verification, and production preparation.

Instead of relying on a single large prompt, the project uses a modular architecture with a main skill and dedicated technical references.

<blockquote>
  <p><strong>One design. One structured workflow. Clean, framework-free code.</strong></p>
</blockquote>

## Who Is This Project For?

**figma-to-vanilla** is designed for developers, web studios, and designers who need to turn Figma designs into high-quality, responsive, and functional web interfaces using native HTML, CSS, and JavaScript.

The project is intended for several audiences:

- **HTML/CSS developers and frontend engineers.** To quickly generate ready-to-use HTML/CSS/JS markup from Figma without being tied to React, Vue, or other frameworks.
- **Web studios and freelancers.** To speed up the development of landing pages, corporate websites, promotional pages, and other web projects.
- **CMS developers.** To prepare HTML/CSS/JS markup that can be integrated into WordPress, Laravel, PHP projects, and other CMS or backend systems.
- **Designers and product teams.** To quickly generate a responsive web version of a design that can be presented to clients and team members, used to discuss its structure and visual implementation, and serve as a starting point for further development.

**The main goal of the project** is to shorten the path from a Figma design to finished web markup while keeping the output technology-independent, easy to customize, and ready for integration into existing projects.

## Features


<table>
  <tr>
    <td width="33.33%" valign="top">
      <p><strong>🎨 Figma Integration</strong></p>
      <p>Retrieve and analyze design information through supported Figma MCP servers.</p>
    </td>
    <td width="33.33%" valign="top">
      <p><strong>📐 Layout Analysis</strong></p>
      <p>Understand Auto Layout, Layout Grid, spacing, dimensions, and positioning.</p>
    </td>
    <td width="33.33%" valign="top">
      <p><strong>🧩 Component Implementation</strong></p>
      <p>Translate Figma Components, Component Sets, and Variants into reusable structures.</p>
    </td>
  </tr>
  <tr>
    <td width="33.33%" valign="top">
      <p><strong>📱 Responsive Development</strong></p>
      <p>Build fluid layouts, responsive containers, and breakpoint-specific adjustments.</p>
    </td>
    <td width="33.33%" valign="top">
      <p><strong>🎯 CSS Architecture</strong></p>
      <p>Apply CSS variables, BEM methodology, and consistent styling conventions.</p>
    </td>
    <td width="33.33%" valign="top">
      <p><strong>🔤 Typography &amp; Assets</strong></p>
      <p>Implement fonts, typography, images, SVG files, and favicons.</p>
    </td>
  </tr>
  <tr>
    <td width="33.33%" valign="top">
      <p><strong>✨ Animations</strong></p>
      <p>Implement animations, transitions, and interactive states.</p>
    </td>
    <td width="33.33%" valign="top">
      <p><strong>🔍 Visual Verification</strong></p>
      <p>Compare browser renders with Figma exports using pixel-level image comparison and visual metrics when the required tools are available, then refine visual discrepancies.</p>
    </td>
    <td width="33.33%" valign="top">
      <p><strong>🚀 Production Preparation</strong></p>
      <p>Prepare production files, minify CSS and JavaScript, convert raster images to WebP, and organize the website for deployment.</p>
    </td>
  </tr>
  <tr>
    <td colspan="3" valign="top">
      <p><strong>🛠️ Environment Preflight</strong></p>
      <p>Check the development environment for required tools and dependencies before implementation.</p>
    </td>
  </tr>
</table>

### Figma Design Support

The skill supports the analysis and implementation of the following Figma design features:

| Figma Feature | Implementation |
|:---|:---|
| Auto Layout | CSS Flexbox layouts |
| Layout Grid | CSS Grid and responsive containers |
| Components | Reusable HTML structures |
| Component Sets & Variants | Component states and variations |
| Styles | Typography, colors, and effects (shadows, blurs, etc.) |
| Variables | Reusable design tokens for colors, spacing, dimensions, and other design properties |
| Assets | Images, SVG files, and fonts |
| Interactive States | CSS transitions, animations, and JavaScript interactions |

The implementation approach is selected according to the structure and properties of the original Figma design.

## Technology Stack

The project focuses on native web technologies without frontend frameworks or component libraries.

| Technology | Application |
|:---|:---|
| HTML5 | Semantic markup and website structure |
| CSS3 | Layout, styling, and responsive behavior |
| Vanilla JavaScript | Interactions and dynamic functionality |
| Figma MCP | Design data retrieval and analysis |
| BEM | CSS naming methodology |

<p align="center">
  <strong>No framework dependencies.</strong>
  <br>
  Just native web technologies.
</p>

## Architecture

Figma to Vanilla follows a modular skill architecture.

The main `SKILL.md` defines the overall workflow and determines which technical references are relevant to the current task. Each reference focuses on a specific area of implementation.

### Generated Website Structure

The skill supports two project structures: single-page and multi-page websites. The following examples show how source files are organized during development and how the corresponding production files are arranged after the build.

**Single-page**

```text
project/
├── build/
│   ├── index.html
│   ├── styles/
│   │   ├── global.min.css
│   │   ├── components.min.css
│   │   └── page.min.css
│   ├── scripts/
│   │   └── scripts.min.js
│   ├── fonts/
│   └── images/
│       └── favicons/
│
└── src/
    ├── index.html
    ├── styles/
    │   ├── global.css
    │   ├── components.css
    │   └── page.css
    ├── scripts/
    │   └── scripts.js
    ├── fonts/
    └── images/
        └── favicons/
```

**Multi-page**

```text
project/
├── build/
│   ├── index.html
│   ├── about.html
│   ├── contacts.html
│   ├── styles/
│   │   ├── global.min.css
│   │   ├── components.min.css
│   │   ├── page-index.min.css
│   │   ├── page-about.min.css
│   │   └── page-contacts.min.css
│   ├── scripts/
│   │   ├── global.min.js
│   │   ├── page-index.min.js
│   │   ├── page-about.min.js
│   │   └── page-contacts.min.js
│   ├── fonts/
│   └── images/
│       └── favicons/
│
└── src/
    ├── index.html
    ├── pages/
    │   ├── about.html
    │   └── contacts.html
    ├── styles/
    │   ├── global.css
    │   ├── components.css
    │   ├── page-index.css
    │   ├── page-about.css
    │   └── page-contacts.css
    ├── scripts/
    │   ├── global.js
    │   ├── page-index.js
    │   ├── page-about.js
    │   └── page-contacts.js
    ├── fonts/
    └── images/
        └── favicons/
```

In the multi-page architecture, additional source pages are stored in `src/pages/`, while all production HTML documents are placed directly in `build/`.

- `src/` contains the original source files used during development.
- `build/` contains optimized files prepared for production.
- CSS and JavaScript files are minified during production preparation.

### Skill References

| Reference | Responsibility |
|:---|:---|
| `mcp-rules.md` | Figma MCP integration and usage rules |
| `structure.md` | Project structure, HTML, JavaScript, and favicons |
| `fluid-responsive.md` | Responsive layouts and fluid containers |
| `css-conventions.md` | CSS variables, BEM, and typography |
| `design-system.md` | Design tokens and reusable design system rules |
| `figma-components.md` | Figma Components, Component Sets, and Variants |
| `figma-layout.md` | Figma layout analysis and implementation |
| `assets.md` | Fonts, images, and SVG assets |
| `animations.md` | Animation analysis, timing, and interactive states |
| `verification.md` | Local HTTP server setup and iterative visual verification |
| `preflight.md` | Development environment checks and required tool setup |
| `production-git.md` | Minification, WebP, production, Git, and GitHub |

This separation keeps the main skill concise while allowing detailed technical instructions to be loaded when needed.

### Bundled Scripts

The skill includes three alternative implementations of the same environment preflight check:

| Script | Runtime | Purpose |
|:---|:---|:---|
| `preflight.sh` | POSIX shell | Primary runner for Linux, macOS, Git Bash, and WSL. |
| `preflight.py` | Python 3 | Alternative for environments without a compatible shell. |
| `preflight.mjs` | Node.js | Alternative for environments where neither a compatible shell nor Python is available. |

All three scripts check the availability of tools used throughout the skill's workflow, including dependencies for visual verification, image processing, local website preview, CSS and JavaScript minification, and Git/GitHub operations.

The scripts provide human-readable output by default and support `--json` for machine-readable results.

All three implementations generate the same `config.env` file in the skill's root directory. It stores detected executable paths and environment information for use by subsequent workflow steps.

The scripts do not install dependencies automatically. Missing tools are reported with installation guidance so the AI agent can explain their purpose and ask for the user's approval before installing anything.

Only one script needs to be executed. The recommended selection order is `preflight.sh`, then `preflight.py`, and finally `preflight.mjs`, depending on which runtime is available.

## Agent Compatibility

Figma to Vanilla follows the open Agent Skills format and is compatible with AI agents that support this standard.

The repository maintains a single canonical copy of the skill in the `figma-to-vanilla/` directory. The Skills CLI handles installation into the appropriate agent-specific directories.

## Installation

### Requirements

- Node.js (includes npm and npx).
- An AI agent that supports the Agent Skills format.
- For tasks that retrieve or analyze Figma designs, a connected Figma MCP server and access to the relevant Figma files. Required tools, accounts, and connection methods depend on the selected provider and setup.

### Install the Skill

Run:

```bash
npx skills add andrewalexeich/figma-to-vanilla -g
```

Select the AI agent(s) where you want to install the skill.

The Skills CLI installs the skill into the directory used by the selected agent:

| AI agent | Global Installation Path |
|:---|:---|
| **Claude Code** | `~/.claude/skills/` |
| **Codex**, **OpenCode**, and other compatible AI agents | `~/.agents/skills/` |
| **Hermes Agent** | `~/.hermes/skills/` |

The CLI supports additional agents and automatically detects their installation directories.

Installing the skill does not connect or configure Figma MCP.

### Connect and Configure Figma MCP

Figma MCP is required for tasks that retrieve or analyze Figma designs. The skill is provider-independent: it does not require a specific MCP implementation.

The official Remote MCP connects directly to Figma without requiring the desktop app and is the recommended starting point. The official Desktop MCP runs locally through the Figma desktop app and is an alternative for workflows that require it. Availability and capabilities depend on the MCP client and server implementation. Check the provider's documentation for compatibility and setup requirements.

Use the following commands to connect to an MCP server. Replace the placeholder server names as needed; CLI options may vary by version.

| AI agent | Official Remote (recommended) | Official Desktop (alternative) |
| --- | --- | --- |
| **Claude Code** | `claude mcp add --transport http figma-remote https://mcp.figma.com/mcp` | `claude mcp add --transport http figma-desktop http://127.0.0.1:3845/mcp` |
| **Codex** | `codex mcp add figma-remote --url https://mcp.figma.com/mcp` | `codex mcp add figma-desktop --url http://127.0.0.1:3845/mcp` |
| **OpenCode** | `opencode mcp add figma-remote --url https://mcp.figma.com/mcp` | `opencode mcp add figma-desktop --url http://127.0.0.1:3845/mcp` |
| **Hermes Agent** | `hermes mcp add figma-remote --url https://mcp.figma.com/mcp --auth oauth` | `hermes mcp add figma-desktop --url http://127.0.0.1:3845/mcp` |

Other compatible agents can use their own MCP CLI/configuration; not all options may be supported.

In addition to the official options above, third-party Figma MCP implementations are also available. One such option is [Figma Console MCP](https://github.com/southleft/figma-console-mcp), which provides additional capabilities. See its repository for setup instructions.

Documentation:

- [Official Figma MCP documentation](https://developers.figma.com/docs/figma-mcp-server/)
- [Remote MCP setup](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)
- [Figma Console MCP setup guide](https://docs.figma-console-mcp.southleft.com/setup)

Connect the chosen server and configure it in the agent; the exact steps depend on the provider and client. Do not store tokens in the skill or shared project configuration.

### Verify the Connection

Restart the AI agent or reload its MCP connections if necessary. Verify that the chosen Figma MCP server is connected and exposes the tools required for the task. If the server is unavailable or lacks a required tool, check the provider's documentation and explain what is missing. Do not switch implementations without approval.

### Start Building

Open your project in the AI agent and provide a task involving a Figma design.

The agent will analyze the design through Figma MCP, select the appropriate single-page or multi-page architecture, and follow the relevant implementation instructions. For Figma-based tasks, the server must be available; if it is not, the agent should ask for the design data or explain what is missing rather than inventing it.

## Workflow

The development process follows a structured sequence:

```mermaid
flowchart TD
    A["Figma Design"] --> B["Figma MCP"]
    B --> C["Design Analysis"]
    C --> D["Design System Analysis"]
    D --> E["Layout & Component Analysis"]
    E --> F["HTML Structure"]
    F --> G["CSS Implementation"]
    G --> H["JavaScript & Animations"]
    H --> I["Responsive Development"]
    I --> J["Visual Verification"]
    J --> K{"Matches Figma?"}
    K -->|No| C
    K -->|Yes| L["Production Preparation"]
    L --> M["Finished Website"]
```

Visual verification is an iterative part of the process. If discrepancies are found, the relevant implementation is reviewed and corrected before proceeding.

## Development Principles

The project is built around the following principles:

| Principle | Description |
|:---|:---|
| **Figma as the Source of Truth** | Use the original design as the primary source of layout and visual information. |
| **Native Web Technologies** | Implement websites with HTML, CSS, and Vanilla JavaScript. |
| **Design Accuracy** | Preserve the original layout, proportions, typography, colors, and spacing. |
| **Responsive by Design** | Maintain the design intent across different screen sizes. |
| **Modular Instructions** | Keep technical rules organized in specialized reference files. |
| **Maintainable Code** | Use consistent naming conventions and avoid unnecessary complexity. |

## Limitations

The accuracy and completeness of the generated website depend on several factors:

- **Figma Design Quality:** Missing, inconsistent, or incomplete design information may require additional interpretation.
- **MCP Capabilities:** Available design data and operations depend on the installed Figma MCP server and its supported functionality.
- **Visual Verification:** Some visual discrepancies may require manual inspection and adjustment.
- **Responsive Behavior:** Responsive layouts may require additional decisions when the original Figma file does not include designs for all screen sizes.

## License

Distributed under the [MIT License](LICENSE).