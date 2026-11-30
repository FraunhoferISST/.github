<!--
SPDX-FileCopyrightText: 2026 Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e.V.
SPDX-License-Identifier: Apache-2.0
-->

# License and Copyright Compliance

This composite action runs REUSE lint and optionally checks whether the LICENSE file matches the license file used by REUSE and whether changed files have current copyright years. It operates on the checked-out repository.

```yaml
name: License and Copyright Compliance
on: pull_request
jobs:
  compliance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
      - uses: FraunhoferISST/.github/.github/actions/license-and-copyright-compliance@main
        with:
          check-copyright-years: true
          check-license-text: true
          base-sha: ${{ github.event.pull_request.base.sha }}
          license-file: LICENSE
          reference-license-file: LICENSES/LicenseRef-Fraunhofer-Gesellschaft.txt
```

`fetch-depth: 0` ensures the base commit is available. The action needs Git, Python 3 and Docker on a Linux runner. REUSE runs in Docker; the year check uses the runner's Python.

| Input | Default | Description |
| --- | --- | --- |
| `base-sha` | empty | Base revision to compare directly with `HEAD`; required when the year check is enabled. |
| `check-copyright-years` | `false` | Set to `true` to enable the year check. |
| `check-license-text` | `false` | Set to `true` to enable license file comparison. |
| `license-file` | `LICENSE` | First file for the byte-for-byte comparison. |
| `reference-license-file` | empty | Second file for the comparison; required when the license text check is enabled. |

Boolean inputs must be `true` or `false`. File paths are relative to the checked-out repository. License comparison requires both files to exist; it does not check their contents against an authoritative license. REUSE lint always runs and accepts any valid REUSE metadata, including metadata supplied via `.license` files and `REUSE.toml`.

The year check considers added, copied, modified and type-changed files of any type, including renamed files with content changes. It skips unchanged renames and moved files detected by Git. In the first 2048 characters, excluding REUSE ignore blocks, it checks the first year or year range after each `SPDX-FileCopyrightText:` marker on the same line. It supports four-digit years, ranges with four- or two-digit end years, and comma-separated lists; the last year must be the current UTC year. It does not require copyright markers or years and does not check sidecar or global REUSE metadata. Its local REUSE-style file exclusions may differ if REUSE changes.