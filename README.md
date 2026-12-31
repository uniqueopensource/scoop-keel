# Keel for Scoop

<img src="https://raw.githubusercontent.com/uniqueopensource/Keel/68284005531f112a9b2dedffa42fe09479dd474f/assets/keel-logo.svg" alt="Keel logo" width="112" height="112" />

Official UniqueOSS bucket for [Keel](https://github.com/uniqueopensource/Keel) on Windows.

```powershell
# Add the Versions bucket if it is not already configured.
scoop bucket add versions
scoop bucket add keel https://github.com/uniqueopensource/scoop-keel
scoop install keel/keel
keel --help
```

Requires an existing supported Scoop installation and the Versions bucket. Scoop installs Node.js 24; Keel requires Node.js 24.24 or newer in the 24.x line. Native installation, CLI checks, local metadata drift detection and uninstall were tested on Windows x64 and ARM64. Do not change your execution policy solely for Keel.

- [Release and checksums](https://github.com/uniqueopensource/Keel/releases/tag/v0.1.0)
- [Windows qualification](https://github.com/uniqueopensource/Keel/actions/runs/51513310130)

Keel provides bounded, local metadata inspection; this release is a pre-release, not an audited production system. Apache-2.0.

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/scoop-keel/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/scoop-keel/main/.github/contributors/count.svg" alt="1" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/scoop-keel/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
</p>
<!-- CONTRIBUTORS:END -->
