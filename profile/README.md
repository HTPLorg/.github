# HTPL

**HTPL is the Hyper Text Programming Language.** Write full-stack programs in HTML format, with a standalone binary, Halo UI, gadgets, and HTPL Studio for Windows, Linux and macOS.

[Website](https://htpl.hvcrealm.com) · [Documentation](https://htpl.hvcrealm.com) · [Playground](https://htpl.hvcrealm.com/#playground) · [HTPL Studio](https://github.com/HTPLorg/htpl-studio/releases/tag/v1.1.1) · [Gadget Registry](https://registry.htpl.hvcrealm.com)

## Start in one minute

Windows PowerShell:

```powershell
irm https://htpl.hvcrealm.com/install.ps1 | iex
```

Linux and macOS:

```sh
curl -fsSL https://htpl.hvcrealm.com/install | sh
```

Then check your install:

```sh
htpl --version
```

The HTPL binary is standalone, with SQLite bundled inside. No Python, Node.js or Rust install is needed to run HTPL programs.

## What is here

| Project | What it is |
| --- | --- |
| [HTPL](https://github.com/HTPLorg/htpl) | The language: standalone binary for Windows, Linux and macOS, installers, documentation and releases. Latest release: [HTPL v1.2.0](https://github.com/HTPLorg/htpl/releases/tag/v1.2.0). |
| [HTPL Studio](https://github.com/HTPLorg/htpl-studio) | The lightweight IDE for HTPL, with editor, Learn, run, preview, terminal, debugger, Git and gadgets. Installers for [Windows, Linux and macOS](https://github.com/HTPLorg/htpl-studio/releases/tag/v1.1.1). |
| [Gadget Registry](https://github.com/HTPLorg/registry) | The public index behind the [HTPL gadget registry](https://registry.htpl.hvcrealm.com). Gadgets are HTPL packages. |
| [Example Gadget](https://github.com/HTPLorg/example-gadget) | A template you can copy to build and publish your own gadget. |

## HTPL Studio

HTPL Studio is built for learning and building in one place:

- A VS Code class editor with syntax highlighting, autocomplete, diagnostics, formatting and search
- Integrated interactive Learn: 41 lessons from beginner to expert, with exercises you run and check inside the editor
- Run, build, preview, terminal and debugger built in
- Git integration and gadget management
- Sign in with your HVCREALM account, complete Learn, pass the proctored exam, and earn a verifiable HTPL certificate with QR verification
- Available for Windows, Linux and macOS: [download HTPL Studio 1.1.1](https://github.com/HTPLorg/htpl-studio/releases/tag/v1.1.1)

## Halo UI

Halo is the HTPL UI system: components, themes and effects for building interfaces in HTPL, with a live catalogue and documentation at [haloui.pages.dev](https://haloui.pages.dev).

## Learn HTPL

HTPL is designed to be learnable as a first language:

- Start in the browser with the [Playground](https://htpl.hvcrealm.com/#playground), no install needed
- Follow the beginner path in the [documentation](https://htpl.hvcrealm.com)
- Or learn inside HTPL Studio, lesson by lesson, with instant feedback
- Finish all 41 lessons for the HTPL Learn completion certificate, then take the proctored exam for the proctored certificate

## A taste of HTPL

```html
<htpl>
  <var name="name" type="string">World</var>

  <h1>Hello, {{name}}</h1>
  <p>The page and the API below live in the same file.</p>

  <server port="3000">
    <route path="/api/hello" method="GET">
      <return value="{message: 'Hello, ' + name}" />
    </route>
  </server>
</htpl>
```

## Maintainer and licence

HTPL is maintained by **Harshvardhan Chopra ([@hvcrealm](https://github.com/HVCrealm))**.

Copyright (c) 2026 Harshvardhan Chopra (@hvcrealm)

HTPL is licensed under [MITNC-1.0](https://github.com/HTPLorg/htpl/blob/main/LICENSE).

HTPL Studio is proprietary software under the [HTPL Studio License 1.0](https://github.com/HTPLorg/htpl-studio/blob/main/LICENSE). It is not open source and not source-available.
