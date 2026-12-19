# Visual Documentation Assets

Place visual assets by who maintains them and how they are used.

## Place content and procedures separately

- **Domain and architecture:** Document external facts in `docs/domain/` and
  product design in `docs/architecture/`. Link to diagrams as illustrations,
  not as a second source of truth.
- **Assets:** Keep documentation-only assets in the owning section's
  `assets/` directory (for example, `docs/operations/assets/`). Use
  repository-level `assets/` for materials included in release packages and
  for shared assets with no single section.
- **Operations:** Put shared procedures in `docs/operations/`, such as renderer invocation, image
  conversion policy, capture environment, or validation matrix. An asset-specific guide may stay beside its
  source and link to this shared operation instead of duplicating it.

Document screenshot capture only when it requires recurring maintenance, such
as redaction, conversion, or compatibility checks.

## Package-facing usage

Treat a package host's Markdown renderer as a distinct release consumer. Verify its URL or archive-path behavior and
asset availability separately from the repository README. A package README may reference a stable repository-hosted
fallback when the host supports it; package a copied image only when the host contract requires it. This choice must
not create a second editable source.

## Rollout rule

Use `rollout-workflow` only after the primary repository has validated each asset's responsibility-based placement.
Copy a directory, source/derivative procedure, or package fallback to a peer only when it has the same responsibility
and lifecycle. Do not create empty categories, relocate a peer's existing assets, or duplicate a fallback merely to
look uniform. Record each different host, renderer, package layout, asset lifecycle, or existing repository convention
as the concrete reason for a narrow peer-specific variation.
