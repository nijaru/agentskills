# agentskills

`agentskills` is a small Go implementation of the [Agent Skills
spec](https://agentskills.io/specification). It loads `SKILL.md` bundles,
validates skill names, and gives you a deterministic registry for discovery and
progressive disclosure.

It accepts the common frontmatter fields used in current skill ecosystems:
`name`, `description`, `license`, `compatibility`, `metadata`, and
`allowed-tools`. `allowed-tools` can be written as either the spec's
space-delimited string or a YAML list.

If you want the broader ecosystem context, start here:

- Spec: [agentskills.io/specification](https://agentskills.io/specification)
- Implementor guide: [agentskills.io/client-implementation/adding-skills-support](https://agentskills.io/client-implementation/adding-skills-support)
- Canonical reference repo: [github.com/agentskills/agentskills](https://github.com/agentskills/agentskills)

## Use It

```go
package main

import (
	"fmt"

	"github.com/nijaru/agentskills"
)

func main() {
	reg := agentskills.NewRegistry("skills")
	if err := reg.Discover(); err != nil {
		panic(err)
	}

	for _, skill := range reg.List() {
		fmt.Println(skill.Summary())
	}
}
```

## What It Exposes

- `Skill` for parsed `SKILL.md` metadata and body text, including `metadata.internal`
- `Load` for reading a single `SKILL.md` (accepts both `SKILL.md` and `skill.md`)
- `Registry` for discovery, lookup, and listing
- `NormalizeName` for NFKC normalization per the spec
- `ValidateName` for the skill-name rules used by the runtime tools

Skill names support Unicode lowercase alphanumeric characters (Chinese, Russian,
etc.) and are NFKC-normalized before validation. Unknown frontmatter fields are
rejected to catch typos.

The module stays intentionally small so other Go projects can depend on it
without pulling in a full agent framework.

## Install

Requires Go 1.26.1 or newer.

```bash
go get github.com/nijaru/agentskills
```

## Development

```bash
go test ./...
go vet ./...
```
