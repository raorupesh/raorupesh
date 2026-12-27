# raorupesh: engineering guide

## Business requirements

Recruiters and engineers need a short route from a profile claim to the project that demonstrates it.

**Required outcome**: Make each project identifiable even when images are disabled.

**Acceptance scenario**: Inspect the profile at phone width, disable image loading and verify that the three linked project names and the Resume destination remain understandable.

## Architecture

```mermaid
flowchart LR
    A["README links"] ==> B["GitHub Markdown renderer"] ==> C["Profile and SVG cards"] ==> D["Project repositories"]
```

**Implementation and design references**: [README.md](README.md) · [assets/header.svg](assets/header.svg) · [assets/incident.gif](assets/incident.gif)

**Design tradeoff**: GitHub caches images. A stale button can outlive a label change, so change the asset path when needed.

## Software development lifecycle

This is a proposed change and release process. The checks below are acceptance criteria, not a historical test report.

1. **Plan**: Record the affected user journey and a reproducible example of the current behavior. Use the acceptance scenario above as the starting point.
2. **Design**: Identify the boundary that changes in the diagram. Describe the input, expected result and failure behavior before changing the implementation.
3. **Build**: Keep the change and its fixture together. Update the linked reference if the observable behavior changes.
4. **Verify**: Review the rendered README in light and dark themes. Verify the live links and compare card order with the source.
5. **Release and maintain**: Record the revision, environment and observed results. Recheck the acceptance scenario after publication. If it regresses, restore the last verified revision and attach the failing example to the follow-up issue.

## Future enhancements

These proposals are outside the current release commitment.

* **Next**: Check local image references and link targets automatically when a card changes.
* **Later**: Add a compact text transcript of the incident replay.

## Reuse

The [MIT license](LICENSE) covers original contributions by Rupeshwar Rao. Other contributors retain their rights. Third-party code, course materials, datasets, media and dependencies remain subject to their respective terms.
