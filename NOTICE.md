# Third-Party Notice and Upstream Attribution

This package (`taffy` for Blood `v0.0.26`) is an independent, clean-room port written in Blood
derived from the design, layout algorithms, and Chrome-generated conformance fixtures of
**DioxusLabs/taffy**.

- **Upstream repository:** <https://github.com/DioxusLabs/taffy>
- **Upstream version / commit studied:** `v0.17.0` (`6552ae5054ca75803adb724dccb2df611c01de94`)
- **Upstream license:** MIT License
- **Original copyright holders:**
  - `Copyright (c) 2018 Visly Inc.` (original Stretch layout engine)
  - `Copyright (c) 2026 Taffy Authors` (Alice Cecile, Johnathan Kelley, Nico Burns, and contributors)
- **Conformance fixtures:** The 229 Chrome-verified layout test cases in `flex_tests.blood`,
  `grid_tests.blood`, and `block_tests.blood` are ported from upstream `tests/xml/{flex,grid,block,blockflex,gridflex,leaf}/`
  and remain under the MIT License.

This project is an independent Blood implementation and is not officially affiliated with or
endorsed by DioxusLabs or the Rust Taffy project.
