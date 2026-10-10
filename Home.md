# Aurelia Browser

> A modern Chromium-based browser built for simplicity,
> focus, and productivity.

Welcome to the official documentation for **Aurelia Browser**,
an open-source browser project developed by AnkWorks.

Aurelia is built directly on Chromium, with a focus on
creating a clean, distraction-free browsing experience.

---

## ✨ Vision

We believe a browser should help you focus on what matters.

Aurelia aims to deliver:

- **Minimal by design** — A clean interface without unnecessary clutter.
- **Privacy-conscious** — No unnecessary tracking or sponsored content.
- **Performance-focused** — Built directly on Chromium.
- **Keyboard-first** — Navigate quickly using a Command Palette.
- **Open development** — Source code and development progress are public.

---

## 🚀 Project Status

Aurelia is currently under active development.

| Component | Status |
|-----------|--------|
| Chromium fork infrastructure | Implemented |
| Chromium version pinning | Implemented |
| Patch and overlay system | Implemented |
| Aurelia WebUI | Scaffolded |
| New Tab WebUI | Scaffolded |
| Command Palette | Scaffolded |
| Chromium compilation | Not yet verified |
| Browser runtime testing | Not yet verified |

> **Development notice**
>
> Aurelia is an experimental project.
> A production-ready browser is not available yet.

---

## 📖 Documentation

### Getting Started

New to Aurelia?

- [Introduction](Getting-Started)
- [Building Aurelia](Building-Aurelia)
- [Frequently Asked Questions](FAQ)

### Architecture

Learn how Aurelia integrates with Chromium.

- [Architecture Overview](Architecture)
- [Chromium Integration](Chromium-Integration)
- [New Tab WebUI](New-Tab-WebUI)
- [Command Palette](Command-Palette)

### Development

Want to contribute?

- [Development Roadmap](Development-Roadmap)
- [Contributing Guide](Contributing)
- [Troubleshooting](Troubleshooting)

---

## 🏗️ Architecture

Aurelia is a real Chromium-based project.

It does not use Electron, CEF, WebView2, or Tauri.

The project separates its implementation into
three primary layers:

### Chromium Core

The upstream Chromium browser engine provides:

- Blink rendering engine
- V8 JavaScript engine
- Network stack
- Browser process architecture
- Security sandbox

### Aurelia Integration

Aurelia extends Chromium through:

- C++ WebUI controllers
- Chromium patches
- GN build targets
- Resource registration
- TypeScript WebUI components

### Aurelia Interface

The interface is designed around:

- A minimal New Tab experience
- A keyboard-first Command Palette
- A consistent design system
- Responsive layouts
- Accessible interactions

Some components are currently scaffolded
and have not yet been validated in a
compiled Chromium browser.

---

## 🔧 Technology Stack

| Layer | Technology |
|-------|------------|
| Browser engine | Chromium |
| Native integration | C++ |
| WebUI | TypeScript |
| Styling | CSS |
| Build system | GN / Ninja |
| Automation | GitHub Actions |
| Documentation | Markdown / Astro Starlight |
| Documentation hosting | Cloudflare Workers |

### Chromium Version

Aurelia currently targets:

**Chromium 155.0.8059.40**

Pinned revision:

`cfaadc5a132d78e1828635aa8405a499f3e14864`

This revision is used to keep Chromium
integration reproducible.

---

## 🧪 Testing & Verification

The project uses automated checks for:

- Code formatting
- ESLint
- TypeScript type checking
- Unit tests
- Chromium revision verification
- Patch application verification
- GN/GRIT static consistency

Automated tests do not currently establish
that the complete Chromium browser builds
or runs successfully.

See [Building Aurelia](Building-Aurelia)
for build validation requirements.

---

## 🤝 Contributing

Aurelia is developed openly under AnkWorks.

Contributions, bug reports, and technical
feedback are welcome.

Before contributing, please read:

[Contributing Guide](Contributing)

You can explore the source code here:

**[GitHub Repository](https://github.com/ankworks/aurelia)**

---

## 🔗 Official Links

- **Source Code:** https://github.com/ankworks/aurelia
- **GitHub Organization:** https://github.com/ankworks
- **AnkWorks Website:** https://works.ankb.qzz.io
- **Documentation:** https://docs.ankb.qzz.io
- **GitHub Wiki:** https://github.com/ankworks/aurelia/wiki

---

## 💚 Built by AnkWorks

Aurelia is an independent open-source
browser development project.

**AnkWorks — Building things that matter.**