<!--
  Coretsia

  Project: Coretsia Website
  Authors: Vladyslav Mudrichenko and contributors
  Copyright (c) 2026 Vladyslav Mudrichenko

  SPDX-FileCopyrightText: 2026 Vladyslav Mudrichenko
  SPDX-License-Identifier: Apache-2.0

  For contributors list, see git history.
  See LICENSE and NOTICE in this repository for full license information.
-->

# 0001. Website Repository Model

Status: Accepted

Date: 2026-05-21

## Context

Coretsia needs a dedicated repository for the public website, visual implementation, brand assets, deployment configuration, and accepted website decision records.

Coretsia already uses the monorepo discussions as the canonical place for open Design RFC conversations.

## Decision

The `coretsia/website` repository is the implementation repository for the public Coretsia website.

The canonical open design-governance process remains in:

```text
coretsia/monorepo Discussions / Design RFC
```

The repository ownership model is:

```text
coretsia/monorepo
= framework source, canonical framework documentation, roadmap, SSoT, architecture

coretsia/monorepo Discussions / Design RFC
= open design proposals, visual direction, community feedback, consensus, decision-making

coretsia/website
= website implementation, accepted visual decisions, brand assets, preview/deploy, website issues and pull requests

coretsia/website/docs/decisions
= accepted website and visual implementation decisions
```

## Consequences

- Website implementation work happens through issues and pull requests in `coretsia/website`.
- Broad design debates remain in the monorepo Design RFC discussions.
- This repository does not replace the monorepo as the canonical source for framework architecture.
- Decision records in this repository must link back to the relevant discussion, RFC, issue, or accepted source when applicable.
