# Changelog

All notable changes to `taffy` (Blood) are documented in this file.

## [0.2.0] - 2026-12-30

### Performance

Deep layout engine optimization pass across cache, tree storage, Flexbox, CSS Grid, Block, and rounding while preserving 100% public API compatibility, Chrome/Taffy fixture parity (`< 0.1px`), `caps: []`, and `0 unsafe`:

- **Zero-allocation inline `LayoutCache` (`cache.blood`, `layout.blood`):**
  - Replaced heap-allocated `Vec<Option<MeasureCacheEntry>>` with an inline fixed-size `[MeasureCacheEntry; 9]` plus active count `measure_len: u8`, eliminating one heap allocation per node at construction.
  - Added O(1) `clear()`/`is_empty()` via `is_empty_flag`, bounded lookup/store loops to `0..measure_len`, and added `layout_cache_store_borrowed` + `layout_output_clone_fast` to avoid cloning `LayoutOutput` on `ComputeSize` and empty `oof_candidates` vectors.
- **Zero-clone `Style` and children traversal (`flexbox.blood`, `block.blood`, `grid.blood`, `compute.blood`, `oof.blood`):**
  - Eliminated repeated container and per-child `Style` clones (including `grid_template_columns`/`grid_template_rows` `Vec` clones) and `children` `Vec<NodeId>` clones across Flexbox, Block, Grid, OOF, and root layout passes using direct `view` borrows from `TaffyTree`.
  - Preallocated `Vec.with_capacity(...)` for `FlexItem`, `FlexLine`, `BlockItem`, `GridItem`, grid tracks (`columns`, `rows`), and `DetailedGridTracksInfo`.
  - Tracked `has_hidden`, `has_oof`, `has_baseline`, and `has_bubbled_oof` flags to skip baseline passes, OOF candidate collection, `compute_oof_layout_at`, and hidden-children scans whenever unused.
- **Direct slot indexing & zero-measure leaf fast path (`tree.blood`, `compute.blood`, `leaf.blood`):**
  - Replaced `SlotMap.update` closures and `try/catch` blocks on hot paths (`new_with_children`, `add_child`, `set_style`, `mark_dirty`, `tree_set_unrounded_layout`, `tree_push_hoisted_child`, `tree_set_detailed_grid_info`, `compute_hidden_layout`) with direct `index_of` + `values_mut()`.
  - Propagated dense slot indices (`at: u64`) through `compute_block_child_layout_at`, `compute_{flexbox,block,grid}_layout_at`, `FlexItem.node_at`, `tree_set_unrounded_layout_at`, and `round_layout_at`, cutting redundant generation-checked `SlotMap.index_of` lookups across layout and rounding.
  - Added `compute_leaf_layout_zero_measure` and a direct `!tree.has_custom_measure` leaf fast path in `compute_block_child_layout_at` that bypasses `LeafMeasure` service dispatch, cache key hashing, and OOF checks for pure zero-measure leaves while keeping `dirty()`/`mark_dirty()` cache invalidation intact.
  - Cached repeated `.round()` calls per node in `round_layout_at`.
- **CSS Grid track sizing & occupancy matrix optimizations (`grid_track_sizing.blood`, `grid_types.blood`, `grid_placement.blood`):**
  - Added a zero-allocation span-1 fast path in `resolve_intrinsic_track_sizes` (avoiding 3 `Vec<u64>` allocations per axis) and a single-`Vec` general path; added early exit in `expand_flexible_tracks` when no flexible tracks are present.
  - Added append-only O(width) row expansion fast path in `cell_matrix_expand_to_fit` and capacity hints in `cell_matrix_new`.
  - Tracked `has_sec_only` / `has_remaining` in `place_grid_items` to skip unneeded placement passes; computed single-axis padding/border/min/max in `grid_item_{min,max}_content_contribution`.
- **Inlining & lint cleanliness (`geometry.blood`, `style.blood`, `align.blood`, `layout.blood`, `flexbox.blood`):**
  - Added `@inline` on hot geometry, style, cache-key, flex-axis, grid, and alignment helpers.
  - Removed `@derive(Copy)` from large internal/layout structs (`Layout`, `AlgoConstants`) for zero `blood lint` findings.

### Infrastructure & Tests

- Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, `blood test --engine vm`, `blood test --engine native`, `blood lint`, and purity checks (`caps: []`, `0 unsafe`).
- Added `perf_fastpath_tests.blood` covering inline `LayoutCache` clock eviction and mode switching, zero-measure leaf dirty invalidation, Flex/Block OOF + hidden fast paths, and Grid auto-row expansion with mixed spans.

## [0.1.0] - 2026-12-30

- Initial pure-Blood (`caps: []`, `0 unsafe`) port of `DioxusLabs/taffy` for Blood `v0.0.26`: `SlotMap`-backed `TaffyTree`, full CSS Flexbox Level 1, CSS Grid Level 1/2, CSS Block layout with margin collapsing and out-of-flow positioning, `LayoutCache`, cumulative subpixel rounding (`round_layout`), `MeasureFunc`/`LeafMeasure` pure services, and 235 tests (including 229 Chrome/Taffy layout fixtures).
