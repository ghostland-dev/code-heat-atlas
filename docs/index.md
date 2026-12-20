# Code Heat Atlas

Visualise code complexity and technical-debt hotspots in 3D. Each directory of a repository becomes a block: **size** shows how much code it holds, **colour** shows how complex it is.

[Open the live demo :material-open-in-new:](https://ghostland-dev.github.io/code-heat-atlas/demo/){ .md-button .md-button--primary }
[View on GitHub :material-github:](https://github.com/ghostland-dev/code-heat-atlas){ .md-button }

<div class="grid cards" markdown>

- **3D atlas**

    Spot hotspots at a glance: big red blocks are large, complex directories.

- **Health dashboard**

    Overall health, technical debt in days, critical issues and languages.

- **File-level metrics**

    Complexity, coverage, duplication, bugs and vulnerabilities per file.

- **Reports and projects**

    Generated reports and refactoring projects tracked by status.

</div>

!!! info "Status: UI prototype"
    The interface is complete, but the metrics come from sample data in `src/utils/mockData.ts`. See the [roadmap](roadmap.md) for the analysis engine.

## Reading the atlas

| Visual | Meaning |
|--------|---------|
| Block size | Lines of code in the directory |
| Blue | Complexity below 40 |
| Orange | Complexity from 40 to 69 |
| Red | Complexity of 70 or more: refactoring candidate |
