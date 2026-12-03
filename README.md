# apex-service-layer

Claude Code plugin with three generic Apex service layer skills:

| Skill | Purpose |
|---|---|
| `service-layer-best-practices` | Sharing, data-access mode, state, exceptions, naming |
| `new-service-layer-class` | `Api` + `InheritedSharing` + `WithSharing` + `WithoutSharing` package |
| `refactor-service-layer-class` | Extract-and-delegate refactoring of legacy static services |

## Install

```
/plugin marketplace add <owner>/apex-service-layer
/plugin install apex-service-layer@apex-service-layer-marketplace
```

### Install from a local clone (for testing changes)

```
git clone <repo-url> ~/Projects/apex-service-layer   # skip if you already have it
```

Then, inside Claude Code:

```
/plugin marketplace add ~/Projects/apex-service-layer
/plugin install apex-service-layer@apex-service-layer-marketplace
```

After editing a skill, reinstall or restart Claude Code to pick up the change.

Reference deck: [docs/service-layer-standards.html](docs/service-layer-standards.html).

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).

Copyright 2026 Alex Shekhter
