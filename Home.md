**Pattern Governance Engine** sitting alongside Work Loop, a **Component Registry**, a living graph of interfaces, versions and dependencies—and an **Iteration Feedback Loop** that re‑steers primitives at every Validate phase.  

---

**1. Pattern Governance Engine**  
Think of this as the **board of elders** for every new pattern or primitive. Every proposal (a new layout token, a UI pattern, a semantic token) must go through a **“Propose → Review → Approve/Revise → Publish”** workflow. 
You encode this as metadata on each pattern:  

- `proposedBy` (who)  
- `proposedAt` (when)  
- `status` (draft, under‑review, approved, deprecated)  
- `reviewLog` (comments, decisions)  

This ensures **only vetted patterns** ever enter your system, and every change has an audit trail.

---

**2. Component Registry as a Dependency Graph**  
The registry entries expand from simple tokens into **Component Descriptors**:  
```
{
  "id": "Container",
  "version": "1.0.3",
  "interface": {
    "props": {
      "padding": "spacingToken",
      "maxWidth": "string"
    }
  },
  "dependencies": {
    "themeTokens": ">=1.2.0 <2.0.0",
    "Grid": "^2.0.0"
  },
  "lifecycle": "active",
  "lastValidated": "2025-04-17T20:00:00Z"
}
```
Each descriptor becomes a **node** in the graph. When you run your **Validation** phase, you traverse this graph to ensure no broken links (missing props, version conflicts), and you record `lastValidated`.  

---

**3. Iteration Feedback Loop**  
After **Validate**, you generate an **Iteration Report** that targets exactly which primitives failed or need refinement. Those primitives acquire an `iteration` entry:  
```
{
  "id": "Button",
  "version": "1.1.0",
  "iteration": {
    "cycle": 3,
    "issues": ["padding inconsistency", "hover transition too slow"],
    "actions": ["adjust --spacing-sm", "change --transition-fast to 0.15s"]
  }
}
```
Your **Application Layer** will consume these reports to auto‑bump versions, tag components as “needs‑revision,” and even open PRs if you integrate with Git.  

---

**4. Embedding into Your Work Loop**  
Your universal loop—**Analyze → Blueprint → Construct → Validate**—now becomes:  
1. **Analyze:** run static checks against your Component Registry (detect missing patterns, version drifts).  
2. **Blueprint:** select approved patterns (via Governance Engine) and inject them into your design tokens and component descriptors.  
3. **Construct:** generate code stubs or MDX pages based on these descriptors, wiring interfaces and dependencies automatically.  
4. **Validate:** execute your Validation Runner (graph traversal + UI tests + token consistency). Produce an **Iteration Report**.  

Then repeat.

---

**5. Folder Architecture**  
```plaintext
wiki/
└─ domain/
   ├─ patterns.json         # Pattern Registry with governance metadata
   ├─ components.json       # Component Registry as graph nodes
   └─ iterations.json       # Iteration reports per cycle
└─ application/
   ├─ governanceEngine.ts   # Propose/Review/Approve logic
   ├─ registryManager.ts    # CRUD + version conflict resolver
   ├─ validationRunner.ts   # Graph checker + UI token audits
   └─ iterationProcessor.ts # Consumes reports, bumps versions
└─ presentation/
   ├─ dashboard.tsx         # Shows pattern status, component graph, iteration history
   └─ reports/              # Rendered iteration reports
```

---
