# Kueue Plugin for Headlamp — Implementation Plan
**Applicant:** Manthan Nimodiya | **Email:** manthannimodiya989898@gmail.com

**GitHub:** https://github.com/ManthanNimodiya | **Term:** June–August 2026 (12 weeks)

---

## Contributions

**kubernetes-sigs/headlamp** · CNCF / Kubernetes SIGs · React · TypeScript

- **#5491** *(merged, May 2026)* — charts: Clarify pinned `image.tag` behavior on upgrades. Added warning in `NOTES.txt` and `README.md` explaining that a pinned tag silently blocks image updates during `helm upgrade`.
- **#5524** *(open, under review)* — frontend: Add ValidatingAdmissionPolicy and ValidatingAdmissionPolicyBinding views. 144 files · 5,001 additions · 15 commits. Covers KubeObject models, list/detail views, route and sidebar registration, Storybook stories with MSW mocks, storyshot snapshots, and i18n across 12 locales.

**kubernetes-sigs/kueue** · CNCF / Kubernetes SIGs · Go

- **#6613** *(issue, closed)* — Diagnosed `fetchLocalQueueWorkloads()` using `spec.queueName` as a field selector, which fails because the field is not registered as selectable in the Workload CRD. Proposed label-based filtering via `kueue.x-k8s.io/queue-name` in the issue thread. No PR submitted; the issue has since been closed.

**openwallet-foundation-labs/tsp** · Linux Foundation / LFDT · Rust

- **#313, #315, #317** — Fixed silent data corruption in the CESR decode path, an off-by-one tunnel route guard, and transport logging that bypassed the tracing subscriber.
- **#309, #310, #314** — Migrated error types to `thiserror`; documented 10 undocumented public API methods; fixed unreachable panic arms in the fuzz harness.

---

## Project Understanding

**Current state of Kueue's UI story**

Kueue ships with a standalone UI called kueueviz (`cmd/kueueviz`). It works independently but has gaps:

- `fetchLocalQueueWorkloads()` uses `spec.queueName` as a field selector, which the Workload CRD does not register as selectable — so the local queue workload view fails silently (issue #6613). The correct approach is label-based filtering via `kueue.x-k8s.io/queue-name`, which Kueue sets automatically on every Workload.
- kueueviz is a separate deployment. Teams already running Headlamp have to maintain a second dashboard to see Kueue resources.
- No cross-resource navigation — there is no drill-down from ClusterQueue to its LocalQueues to their Workloads.
- No mutating actions — operators cannot pause or resume Workloads from the UI.

**What this plugin addresses**

A Headlamp plugin integrates directly into an existing dashboard operators already have open, adds the missing cross-resource navigation, and exposes pause/resume actions — without requiring a separate deployment.

**Data model**

- **ClusterQueue** — cluster-scoped. Holds resource groups (CPU, memory, GPU quotas per ResourceFlavor), cohort membership, and preemption policy.
- **LocalQueue** — namespace-scoped. Points to a ClusterQueue. Workloads are submitted here.
- **Workload** — namespace-scoped. Has pod sets, admission status, and queue placement. Label `kueue.x-k8s.io/queue-name` is set on every Workload.
- **ResourceFlavor** — defines node characteristics (labels, taints, tolerations) that ClusterQueues reference.
- **AdmissionCheck** — a gate Workloads must pass before being admitted, separate from quota.
- Relational chain: `ClusterQueue ← LocalQueue ← Workload`. Navigation needs to work in both directions.

---

## Week-by-Week Delivery Plan

| Week | Milestone | PR / Output |
|------|-----------|-------------|
| 1 | Plugin scaffold: headlamp-plugin boilerplate, dev environment with Kueue, sidebar "Kueue" section stub | Draft PR opened |
| 2 | Audit Kueue CRD schemas vs plugin API; define shared types, humanized status helpers, collapsible section component | Issues filed for gaps |
| 3 | ClusterQueue `KubeObject` model + list view (name, cohort, pending/admitted/reserved, status chip) | PR: ClusterQueue list |
| 4 | ClusterQueue detail page (resource groups, flavors, conditions, quota bars) | PR: ClusterQueue detail |
| 5 | LocalQueue model + list view (name, namespace, parent ClusterQueue link, pending, status) + detail page | PR: LocalQueue list+detail |
| 6 | Workload model + list view (name, namespace, queue, priority, resources, status) | PR: Workload list |
| 7 | Workload detail page (pod sets, admission, conditions, owning queue link); YAML toggle on all detail pages | PR: Workload detail |
| 8 | Relational navigation: ClusterQueue → LocalQueues → Workloads; Workload → LocalQueue → ClusterQueue; bidirectional links | PR: cross-resource nav |
| 9 | Mutating actions: pause/resume Workload with validated confirmation dialog; inspect queue state | PR: actions |
| 10 | ResourceFlavor list+detail; AdmissionCheck detail sub-section; blog post drafted while features are still fresh | PR: supporting resources |
| 11 | Map view enhancements (queue topology); full i18n pass (all locales); accessibility audit | Polish PR |
| 12 | End-to-end test on real cluster; README finalized; blog post published; final LFX report | Docs |

The goal is one mergeable PR per week.

---

## Lessons from PR #5524

1. **Storybook snapshot drift**: Running `npm run test -- -u` globally updates all snapshots and breaks unrelated ones. Correct approach: `npm run test -- -u src/storybook.test.tsx -t "Kueue"`. I learned this the hard way.

2. **MSW URL mismatch in tests**: MSW handlers must match the exact URL the component requests — including the `/clusters/:cluster/` prefix. If they don't match, components render error states and storyshots capture the wrong thing. I'll validate MSW handlers against real Kueue API responses in week 2 before any component is built.

3. **i18n locale gaps**: The first pass of PR #5524 missed `ar`, `he`, `ru`, `ur` — found only after Copilot review. For this plugin I'll add a locale-completeness check script before any PR is opened.

4. **Link crashes on undefined params**: `Link` calls `generatePath()` internally. If a required param is `undefined` (e.g., `spec.queueName` via optional chaining), it throws at render time. Every link must guard for nullability.

5. **Empty-object hide checks**: `hide: !resource.spec.resourceGroups` passes for `[]` (an empty array is truthy). Use `hide: !resource.spec.resourceGroups?.length` consistently.

6. **Copilot's i18n comment will always fire**: Every new translation key must be propagated to all locales in the same commit as the English key — not as a follow-up.

---

## Core Deliverables

1. Standalone plugin package (`@kinvolk/headlamp-kueue`) with its own `src/` tree — `KubeObject` models for ClusterQueue, LocalQueue, Workload, ResourceFlavor, AdmissionCheck registered via the headlamp-plugin API
2. List + detail views for all three primary resources (ClusterQueue, LocalQueue, Workload)
3. Relational navigation in both directions across the ClusterQueue → LocalQueue → Workload chain
4. Mutating actions: pause/resume Workload with validated confirmation forms
5. Humanized status chips, collapsible config sections, YAML toggle on all detail pages
6. Resource utilization bars on ClusterQueue detail (borrowed/nominal/reserved quotas)
7. Map view enhancements showing queue topology
8. Full i18n coverage across all locales
9. Storybook stories + MSW mocks + storyshot snapshots for every component
10. README with Kueue version requirements, Kubernetes version requirements, install steps, known limitations
11. Blog post with screenshots
12. Final LFX project report

## Stretch Goals

- AdmissionCheck dedicated list + detail views (beyond sub-section)
- Cohort view: aggregate resource usage across member ClusterQueues
- MultiKueue (federated queue) resource views
- Real-time queue depth using Headlamp's metrics infrastructure