
# TypeScript Monorepos: Complete Course Notes

> **Course Project:** A Svelte app (`@seeds/ui`) with an Express server (`@seeds/server`) and a shared models library (`@seeds/models`), built as a pnpm workspace monorepo.
>
> **Repository:** `ts-monorepos-v2`

---

//////////////////////////////////////
## Section 1: Introduction to Monorepos
//////////////////////////////////////

### **What is a Monorepo?**

A **monorepo** is a single Git repository that houses multiple distinct packages. Instead of scattering related projects across dozens of separate repositories, you consolidate them under one roof.

**Real-world examples:**
- **Stripe** uses language-specific monorepos (one for Ruby, one for Java, etc.)
- **Babel** stores the core compiler and every plugin in a single repo
- **Google** famously runs one massive monorepo for most of their codebase

A monorepo is **not** a monolith. Each package inside can be independently versioned, published, and deployed. The repository is simply the container.

---

### **Simplified Dependency Management**

In a traditional "polyrepo" setup, updating a low-level library requires a tedious process:
1. Open a PR in the library repo to bump the version
2. Wait for that to merge and publish
3. Open PRs in every consuming repo to update the version number
4. Hope that nothing breaks across the chain

In contrast, a monorepo allows developers to reference packages locally. This enables **"atomic" updates** where a single pull request can modify multiple packages simultaneously, ensuring the entire ecosystem evolves together without anyone falling years behind on dependencies.

**Example:** In this repo, both `@seeds/server` and `@seeds/ui` depend on `@seeds/models`. If you add a new field to the `SeedPacketModel` interface, you can update all three packages in a single commit:

```typescript
// packages/models/src/seed-packet.model.ts  -- add a field
export interface SeedPacketModel {
  name: string
  newField: string  // <-- Added here
  // ...
}

// packages/server/src/routes.ts  -- use the new field immediately
router.get('/seeds', (req, res) => {
  cfg.logger.info('Responding with seed list')
  res.json(seeds) // seeds now includes newField
})

// packages/ui/src/lib/SeedPacket.svelte  -- render the new field
// No need to wait for a published version -- it's already linked
```

---

### **Comprehensive Testing and Validation**

Monorepos make it significantly easier to validate changes across a complex dependency graph. When a change is made to a base library, developers can easily run the entire test suite for every package that depends on it.

**In this repo**, running `pnpm test` from the root triggers tests across all three packages:

```bash
# Root package.json script
"test": "pnpm --color run -r test"
```

This ensures that the project works **when composed together**, providing a level of confidence and integration testing that is difficult to achieve when code is spread across multiple separate repositories.

---

//////////////////////////////////////
## Section 2: Course Overview
//////////////////////////////////////

### **Course Architecture: Building a TypeScript Monorepo**

The course uses a practical project -- a **Svelte app with a Node.js server** -- and factors it from a monolith into a layered monorepo. The goal is to maintain the "monolith feel" (where changes take effect immediately across the project) while gaining the organizational benefits of multiple packages.

**The final architecture looks like this:**

```
ts-monorepos-v2/              <-- Root workspace
  packages/
    models/                   <-- @seeds/models (shared types)
      src/
        index.ts
        seed-packet.model.ts
        seed-packet-collection.model.ts
      tests/
      dist/                   <-- compiled output
      package.json
      tsconfig.json
      tsconfig.build.json
    server/                   <-- @seeds/server (Express API)
      src/
        index.ts
        app.ts
        routes.ts
        load-data.ts
        config.ts
      data/
        seeds.yml
      tests/
      package.json
    ui/                       <-- @seeds/ui (Svelte frontend)
      src/
        App.svelte
        lib/
          SeedPacket.svelte
          seed-packets.state.ts
        utils/
          color.ts
          formatting.ts
      tests/
      package.json
  scripts/
    dev.sh                    <-- concurrent dev runner
  package.json                <-- root orchestrator
  pnpm-workspace.yaml
  tsconfig.json               <-- shared TS baseline
  eslint.config.mts           <-- shared linting
  .prettierrc                 <-- shared formatting
  lerna.json
  nx.json
  knip.json
```

### **Dependency Graph (DAG)**

```
@seeds/ui -----> @seeds/models
                      ^
@seeds/server --------/
```

Both the UI and Server depend on Models. Models has zero internal dependencies. This forms a **Directed Acyclic Graph (DAG)** that build tools use to determine execution order.

---

### **Dependency-Aware Task Execution**

One of the primary technical goals is optimizing the development workflow:
- **Targeted Testing/Linting:** Instead of running tests for the whole repo, the system identifies which packages are affected by a change.
- **Impact Analysis:** If you touch `@seeds/models`, the tool will run tests/builds for models **and** both `@seeds/server` and `@seeds/ui` (since they depend on it).

---

### **Core Tooling Stack**

| Tool | Purpose | Config File |
|:-----|:--------|:------------|
| **pnpm** | Package manager with workspace support | `pnpm-workspace.yaml` |
| **Lerna** | High-level monorepo task runner (uses Nx) | `lerna.json` |
| **Nx** | Low-level build orchestrator with caching | `nx.json` |
| **TypeScript** | Type checking and compilation | `tsconfig.json` (root + per-package) |
| **Vitest** | Test runner | Per-package `vite.config.ts` |
| **ESLint** | Linting (hoisted to root) | `eslint.config.mts` |
| **Prettier** | Formatting (hoisted to root) | `.prettierrc` |
| **API Extractor** | Public API management for libraries | `packages/models/api-extractor.json` |
| **API Documenter** | Auto-generated docs from types | Runs against `.api.json` output |
| **Syncpack** | Dependency version consistency | CLI tool |
| **Manypkg** | Manifest linting and metadata | CLI tool |
| **Knip** | Dead dependency/export detection | `knip.json` |

---

### **API Boundaries and Documentation**
- **Encapsulation:** Tools are provided to create boundaries between packages, allowing for "private APIs" between closely coupled packages while maintaining strict public interfaces for others.
- **Auto-Docs:** Documentation is automatically generated from TypeScript types and code comments, ensuring they never fall out of sync with the actual code.

**Example from this repo** -- the models package uses `@public` and `@beta` JSDoc tags:

```typescript
// packages/models/src/seed-packet.model.ts

/** @public */
export type DateTime = string // ISO 8601

/** @beta */
export interface Distance {
  value: number
  unit: RawDistanceUnit
}
```

API Extractor then generates a report at `packages/models/etc/models.api.md` that shows the full public surface:

```markdown
## API Report File for "@seeds/models"

// @public
export type DateTime = string;

// @public (undocumented)
export interface SeedPacketCollectionModel {
    seedPackets: SeedPacketModel[];
    version?: number;
}
```

---

### **Governance and Collaboration**
- **Distributed CODEOWNERS:** Instead of one massive root-level file, ownership is defined within individual packages. A build step then synchronizes these into a root `CODEOWNERS` file for GitHub PR routing.
- **Infrastructure Control:** This allows specific teams (like Infrastructure) to automatically be assigned reviews for critical packages.

---

### **Optimization and Maintenance Tools**

To avoid "monorepo rot," the course covers several specialized tools:
- **Syncpack:** Consolidates dependency versions across the entire workspace (e.g., ensuring all packages use `typescript: ~5.8.3`).
- **Knip:** Identifies "dead weight" by finding unused exports and unnecessary dependencies in `package.json`.
- **Manypkg:** Ensures every `package.json` has correct homepages, README links, and repository pointers.

**Example from this repo** -- every package has a proper `repository` field:

```json
// packages/models/package.json
{
  "repository": "https://github.com/mike-north/ts-monorepos-v2/tree/main/packages/models"
}

// packages/server/package.json
{
  "repository": "https://github.com/mike-north/ts-monorepos-v2/tree/main/packages/server"
}
```

---

//////////////////////////////////////
## Section 3: Monorepos, Micro Frontends & Decision Criteria
//////////////////////////////////////

### **Monorepos and Micro Frontend Architecture**

Monorepos and micro frontends (MFE) are highly interrelated. A micro frontend approach involves composing a UI from various sub-parts rather than a single monolith. Modeling each micro frontend as a distinct package within a monorepo provides:
- **Strong Encapsulation:** High control over the "contracts" (interfaces) between different micro frontends.
- **Horizontal Integration:** Easier management of core UI components that need to be shared across all micro frontends.

---

### **Structuring Libraries and CLI Tools**

When building a project that serves multiple purposes (e.g., a core library and a companion CLI tool), a monorepo is ideal.
- **Synchronization:** It allows you to evolve the core logic and the consumer (CLI) simultaneously.
- **Atomic Commits:** You can update a data structure in the library and reflect that change in the CLI in a single Git commit, ensuring they never fall out of sync.

**Example from this repo:** The `@seeds/models` package defines data structures, and both the server and UI consume them simultaneously:

```typescript
// packages/models/src/seed-packet-collection.model.ts
import type { SeedPacketModel } from './seed-packet.model.js'

/** @public */
export interface SeedPacketCollectionModel {
  seedPackets: SeedPacketModel[]
  version?: number
}
```

```typescript
// packages/server/src/load-data.ts -- Server uses the same model
import type { SeedPacketCollectionModel } from '@seeds/models'

export function loadData(): SeedPacketCollectionModel {
  return yaml.parse(data) as SeedPacketCollectionModel
}
```

```typescript
// packages/ui/src/lib/seed-packets.state.ts -- UI uses the same model
import { type SeedPacketCollectionModel, type SeedPacketModel } from '@seeds/models'

const data = (await response.json()) as SeedPacketCollectionModel
```

---

### **TurboRepo vs. NX: Task Caching and Speed**

Both tools are highly recommended and function similarly, primarily focusing on **Cached Build Steps**.

- **Pure Function Logic:** Tools treat tasks like linting or testing as "pure functions." If the inputs (source code and tool versions) haven't changed, the tool skips the execution and returns the cached output (logs/files) instantly.
- **Remote/Cloud Caching:** Both platforms allow teams to share these caches via the cloud. If one developer or a CI server runs a build, everyone else on the team can pull that cached result instead of re-running the task locally.

**This repo uses Nx** (with Lerna as a high-level wrapper):

```json
// nx.json -- caching configuration
{
  "targetDefaults": {
    "build": {
      "outputs": ["{projectRoot}/dist"],
      "cache": true
    },
    "test": {
      "dependsOn": ["^build", "^test"],
      "cache": true
    },
    "lint": { "cache": true },
    "check": { "cache": true },
    "format": { "cache": true }
  }
}
```

---

### **Decision Criteria: Monorepo vs. Polyrepo**

While monorepos offer many benefits, they aren't always the right choice.

**When to choose a Monorepo:**
- **High Interrelatedness:** When packages are "entangled" and changing one frequently requires updates to others (e.g., Babel and its plugins).
- **Tooling Consistency:** When you need to enforce sophisticated conventions or tooling across many projects.
- **Update Friction:** When the manual labor of "floating" versions across multiple separate repositories becomes a significant bottleneck.

**When to avoid a Monorepo:**
- **Self-Contained Libraries:** A small Node library with a single, clear purpose and no internal dependencies.
- **Simple Monoliths:** A single CLI tool where internal encapsulation can be handled within one package without the overhead of a monorepo setup.

---

//////////////////////////////////////
## Section 4: Course Setup & Initial Architecture
//////////////////////////////////////

### **Course Setup and Tooling**

To follow this course, using **pnpm** is mandatory as the workflow relies on pnpm-specific concepts.

#### Steps:
1. **Install pnpm:** Use [pnpm.io](https://pnpm.io) or **Volta** (`volta install pnpm`)
2. **Clone the repo:** `git clone https://github.com/mike-north/ts-monorepos-v2`
3. **Install dependencies:**
   ```bash
   pnpm i
   ```
4. **Verify core tasks:**
   ```bash
   pnpm build    # Compile all packages
   pnpm lint     # Lint all packages
   pnpm test     # Run all test suites
   ```
5. **Start the dev environment:**
   ```bash
   pnpm dev      # Starts the backend at /api/seeds and the Svelte UI
   ```

**This repo uses Volta to pin the Node version at the root level:**

```json
// Root package.json
{
  "volta": {
    "node": "22.16.0"
  }
}
```

This ensures every contributor uses the exact same Node version regardless of their local setup.

---

### **Handling Polyglot Monorepos**

When a monorepo contains multiple languages (e.g., Ruby, Python, and Java alongside TypeScript), Mike North recommends using **Bazel**.
- **Why Bazel?** It is a language-agnostic build tool designed for speed and "hermetic" (isolated/reproducible) build artifacts, making it the standard choice for complex, multi-language environments.

---

### **Initial Project Architecture (The Monolith)**

Before transitioning to a monorepo, it is critical to identify logically separable components within the existing monolith. The starter project consists of:

| Component | Description | Final Package |
|:----------|:------------|:--------------|
| **UI Components** | Svelte components and UI state management | `@seeds/ui` |
| **Server** | Express-based backend including middleware and data-loading logic | `@seeds/server` |
| **Models** | Shared TypeScript interfaces defining data structures (e.g., `SeedPacketModel`) | `@seeds/models` |
| **Data** | A large YAML file (5,000+ items) serving as the source of truth | Lives inside `@seeds/server` |
| **Utilities** | Helper functions (e.g., color formatting) currently used by the UI | Stays in `@seeds/ui` |

---

### **The Migration Strategy**

The goal is to move from a single root `package.json` to a **pnpm workspace**.

#### Steps:
1. **Restructuring:** Move the code into a workspace structure where the project acts as a container for multiple packages.
2. **Maintaining Functionality:** Reach a state where the project is technically a workspace (even if it only contains one package initially) while ensuring all scripts (`build`, `lint`, `test`, `check`) still function correctly.
3. **Factoring Out:** Once the workspace is established, peel individual pieces (Models, Utilities, etc.) into their own packages.

---

//////////////////////////////////////
## Section 5: Creating the Workspace Structure
//////////////////////////////////////

### **Step 1: Initialize the Workspace Structure**

The first move is to transition from a single project to a folder structure that supports multiple packages.

- **Organizational Tip:** Some prefer separate `apps/` and `libs/` folders, but using a single `packages/` folder is a simple, effective starting point.

```bash
mkdir -p packages/ui
```

---

### **Step 2: Reorganize Files**

Move the bulk of the project into the new sub-package while keeping global configuration files at the root.

**Files to KEEP in the Root:**
| File | Why |
|:-----|:----|
| `.gitignore` | Global ignore rules |
| `.nvmrc` or Volta config | Shared Node version |
| `prettier.config.js` / `.prettierrc` | Shared formatting rules |
| `pnpm-lock.yaml` | **Crucial** -- unified lockfile for the whole workspace |
| `README.md` | Project documentation |

**Files to MOVE to `packages/ui`:** Everything else (source code, the original `package.json`, Vite configs, etc.).

> **Warning:** If VS Code asks to "update imports" during the move, select **No**. Updating imports to point inside `node_modules` will cause issues.

---

### **Step 3: Define the Workspace**

Create a `pnpm-workspace.yaml` file in the root. This tells pnpm where to look for packages.

**From this repo:**

```yaml
# pnpm-workspace.yaml
packages:
  - packages/*

onlyBuiltDependencies:
  - '@tailwindcss/oxide'
  - esbuild
  - nx
```

The `packages: - packages/*` glob tells pnpm that every subfolder inside `packages/` is a workspace member. The `onlyBuiltDependencies` section whitelists specific post-install scripts to run securely.

---

### **Step 4: Configure the Root `package.json`**

The root `package.json` should be minimal. It acts as the orchestrator for the entire monorepo.

**From this repo:**

```json
{
  "name": "seeds",
  "version": "0.0.1",
  "repository": "https://github.com/mike-north/ts-monorepos-v2",
  "private": true,
  "volta": {
    "node": "22.16.0"
  }
}
```

Key points:
- **`"private": true`** prevents accidental publishing of the root package to npm.
- The **`volta`** object is moved here from the UI `package.json` so the entire monorepo uses the same Node.js version.
- There is **no application code** at the root -- it is purely an orchestrator.

---

### **Step 5: Configure the UI Sub-package**

Modify the `package.json` now located inside `packages/ui`.

- **Rename the package** using an **NPM Scope** to identify it as part of your project/organization.

**From this repo:**

```json
// packages/ui/package.json
{
  "name": "@seeds/ui",
  "private": true,
  "version": "0.0.0",
  "type": "module"
}
```

The `@seeds/` scope groups all packages in this monorepo under one namespace.

---

### **Step 6: Recursive Scripts ("The Fan Out")**

To run commands from the root that affect all sub-packages, add recursive scripts to your **root** `package.json`.

**From this repo:**

```json
// Root package.json
"scripts": {
  "build": "pnpm --color run -r build",
  "lint": "pnpm --color run -r lint",
  "test": "pnpm --color run -r test",
  "dev": "scripts/dev.sh",
  "format": "prettier --write packages/*/{src,tests}/**/*.ts packages/*/{tailwind.config.js,postcss.config.cjs,vite.config.ts,svelte.config.js}",
  "check": "pnpm --color run -r check"
}
```

- **`-r` (Recursive):** Tells pnpm to search every package in the workspace and run the script if it exists there.
- **`--color`:** Ensures the terminal output remains readable and color-coded.
- **`dev`** uses a shell script (covered later) because `pnpm -r dev` runs tasks sequentially, which doesn't work for long-running watch tasks.

---

### **Step 7: Installation and Verification**

Run `pnpm i` from the root. You will notice `node_modules` appearing at the root (shared dependencies) and potentially within packages (package-specific links).

```bash
pnpm i       # Install and link all workspace dependencies
pnpm build   # Verify build works across all packages
pnpm test    # Verify tests pass
```

---

### **Important: Preserving Git History**

When moving files, ensure Git recognizes the move as a **Rename** rather than a "Delete and Add."
- **Why?** This preserves your `git blame` history. If you delete and re-add, you lose the record of who wrote which line of code.
- **Strategy:** Do the file moves and the workspace setup in one commit **without** making substantive code changes. Perform refactors only *after* the move is committed and verified.

```bash
# After moving files, Git should detect renames:
git add .
git status
# You should see: renamed: src/models/... -> packages/models/src/...
```

---

//////////////////////////////////////
## Section 6: Extracting the "Models" Package
//////////////////////////////////////

### **Phase 2: Extracting the "Models" Package**

When factoring out a monorepo, start with the **lowest-level modules** -- those that many things depend on but have few dependencies themselves. In this project, that is the `Models`.

#### **Step 1: Create the Package Structure**

```bash
mkdir -p packages/models/src
mkdir -p packages/models/tests
```

#### **Step 2: Move the Files**

Move the model definitions and their tests from the UI package to the new models package.

```bash
# Move source files
mv packages/ui/src/models/*.ts packages/models/src/

# Move test files
mv packages/ui/tests/models/*.ts packages/models/tests/
```

**Git Tip:** After moving, run `git add .`. Git will then recognize these as **renames** rather than "delete/add," preserving your file history.

#### **Step 3: Create a Public Entry Point (`index.ts`)**

Create `packages/models/src/index.ts`. This acts as a "curated API surface" so consumers don't have to reach into the internal folder structure of your library.

**From this repo:**

```typescript
// packages/models/src/index.ts
export * from './seed-packet-collection.model.js'
export * from './seed-packet.model.js'
```

> **Important:** Use the `.js` extension even in `.ts` files when using `NodeNext` module resolution. This is because:
> 1. **Native ESM Enforcement:** When Node.js runs ESM, it requires explicit file extensions. It does not guess extensions (like trying `.js`, then `.json`) because doing so slows down startup times.
> 2. **Matching Output:** TypeScript compiled with `NodeNext` assumes you are building for this strict environment. The import must match the *future* filename (`.js`), not the current one (`.ts`).

#### **Step 4: Initialize the Package JSON**

Create `packages/models/package.json`. Use the project scope (`@seeds`) to identify it.

**From this repo:**

```json
{
  "name": "@seeds/models",
  "private": true,
  "version": "0.0.2",
  "type": "module",
  "types": "dist/index.d.ts",
  "module": "dist/index.js",
  "repository": "https://github.com/mike-north/ts-monorepos-v2/tree/main/packages/models",
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest run --coverage",
    "lint": "eslint .",
    "build": "tsc -p tsconfig.build.json",
    "dev": "tsc -p tsconfig.build.json --watch --preserveWatchOutput"
  },
  "devDependencies": {
    "@microsoft/api-documenter": "^7.26.27",
    "@microsoft/api-extractor": "^7.52.8",
    "@types/node": "^24.0.0",
    "@vitest/coverage-v8": "^3.2.3",
    "@vitest/ui": "^3.2.3",
    "typescript": "~5.8.3",
    "vitest": "^3.2.3"
  }
}
```

Key points:
- **`"type": "module"`** tells Node to treat `.js` files as ESM.
- **`"types"` and `"module"`** fields point to the compiled output in `dist/`. These are essential for consumers to find your types and code.
- No runtime `dependencies` -- this is a pure types/interfaces package.

#### **Step 5: Manage Dependencies**

Copy the dependencies from the UI `package.json` and remove everything UI-specific.
- **Keep:** `vitest`, `eslint`, `typescript`, and any data-related libraries.
- **Remove:** `svelte`, `postcss`, `sass`, `vite`, `tailwindcss`.

#### **Step 6: Understanding pnpm's Symlinks**

After running `pnpm i`, notice that `packages/models/node_modules` contains **symbolic links**.
- **Efficiency:** Instead of having 50 copies of `express` across 50 packages, pnpm stores one version in a global content-addressable store and creates symlinks.
- **Flat Structure:** Unlike standard npm, pnpm keeps the structure flat, making it easier to see exactly what versions of what packages are in use.

#### **Step 7: Developer Experience -- The `--preserveWatchOutput` Flag**

When defining the `dev` script, the `--preserveWatchOutput` flag is critical:

```json
"dev": "tsc -p tsconfig.build.json --watch --preserveWatchOutput"
```

- **Why?** By default, TSC clears the terminal on every change. This flag keeps the history visible, allowing you to scroll up and see previous error logs while you are fixing code.

#### **Next Step:**

The package is structured, but it won't compile yet because it lacks a `tsconfig.json`. This will be the next step in wiring up the monorepo.

---

### **Understanding `"type": "module"` and `.js` Extensions**

When you see imports like `'./seed-packet.model.js'` in a `.ts` file, this is not a mistake:

1. **Native ESM Enforcement:** Node.js ESM requires explicit file extensions. It does not guess extensions because doing so slows down startup times.
2. **Matching Output:** TypeScript compiled with `NodeNext` assumes you are building for this strict environment. The code you write in `.ts` files compiles to `.js` files. The import must match the *future* filename.

- **`"type": "module"`** in `package.json` tells Node to treat `.js` files as ESM (required alongside `NodeNext`).
- **Alternative (Bundlers):** If you are using a bundler (Webpack, Vite, Rollup), you don't need `.js` extensions. Use `"moduleResolution": "Bundler"` instead, which allows you to omit extensions.

---

//////////////////////////////////////
## Section 7: TypeScript Configuration Strategy
//////////////////////////////////////

### **TypeScript Configuration Strategy**

In a monorepo, you need a multi-layered `tsconfig` strategy to satisfy both the **Language Server** (IDE feedback/red squiggles) and the **Compiler** (producing production-ready code).

#### **Step 1: The Root `tsconfig.json`**

Move the project's main `tsconfig.json` to the root. This acts as a "baseline" for the entire monorepo.

**From this repo:**

```json
// tsconfig.json (root)
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "noEmit": true,
    "noImplicitAny": true,
    "allowJs": true,
    "strict": true,
    "allowSyntheticDefaultImports": true,
    "noUncheckedSideEffectImports": true
  },
  "include": [
    "packages/**/src/**/*.ts",
    "packages/**/src/**/*.js",
    "packages/**/src/**/*.svelte",
    "packages/**/tests/**/*.ts",
    "packages/**/tests/**/*.js",
    "packages/**/tests/*/*.svelte",
    "**/tailwind.config.js",
    "**/postcss.config.cjs",
    "**/vite.config.ts",
    "**/svelte.config.js"
  ],
  "exclude": ["**/assets/**/*", "node_modules", "dist"]
}
```

Key points:
- **`"noEmit": true`** is the default at the root -- the root config is for IDE type-checking only, not for producing output files. Individual packages override this in their build configs.
- **`"strict": true`** and **`"noImplicitAny": true`** set global strictness so you don't have to manage these per package.
- The **`include`** array covers all packages' source and test files, plus config files like `vite.config.ts`.
- **`"exclude"`** prevents type-checking build artifacts (`dist`) and installed dependencies (`node_modules`).

#### **Step 2: Package-Specific Configs**

Each package extends the root config and adds its own overrides.

**Models package (`packages/models/tsconfig.json`):**

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "noFallthroughCasesInSwitch": true
  }
}
```

This is the **authoring config** -- used by the IDE. It inherits everything from root and adds one extra strictness rule.

**UI package (`packages/ui/tsconfig.json`):**

```json
{
  "extends": "../../tsconfig.json",
  "includes": [
    "tailwind.config.js",
    "postcss.config.cjs",
    "vite.config.ts",
    "svelte.config.js"
  ],
  "compilerOptions": {
    "composite": true
  },
  "references": [
    { "path": "../models/tsconfig.build.json" }
  ]
}
```

Note the `references` array -- this tells TypeScript that the UI depends on the models package for project references (covered in a later section).

#### **Step 3: The "Dual Config" Pattern (Library Packages)**

For libraries like `@seeds/models`, two distinct tsconfig files are used:

**A. `tsconfig.json` (The Authoring Config)**
Used by your IDE. It includes **everything** (source + tests) so you get type-checking while writing tests.

**B. `tsconfig.build.json` (The Compiler Config)**
Used only for the production build. It extends the authoring config but restricts the scope.

**From this repo (`packages/models/tsconfig.build.json`):**

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "declarationMap": true,
    "composite": true
  },
  "include": ["src"]
}
```

| Option | Purpose |
|:-------|:--------|
| `"noEmit": false` | Override the root setting -- we *do* want TSC to generate files for this library |
| `"outDir": "dist"` | Compiled output goes to the `dist/` folder |
| `"rootDir": "src"` | Treats `src` as the root, so you get `dist/index.js` instead of `dist/src/index.js` |
| `"declaration": true` | Generate `.d.ts` type declaration files |
| `"declarationMap": true` | Generate source maps for declarations (enables "Go to Source" in IDE) |
| `"composite": true` | Enable project references and incremental builds |
| `"include": ["src"]` | **Excludes tests** from the production build |

**Server package (`packages/server/tsconfig.build.json`):**

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "composite": true
  },
  "include": ["src"],
  "references": [
    { "path": "../models/tsconfig.build.json" }
  ]
}
```

Note the server's build config also declares a **reference** to models, telling TypeScript about the dependency graph.

#### **Step 4: Wiring the Build to `package.json`**

Once the build config is ready, update `package.json` to point to the build output:

```json
// packages/models/package.json (relevant fields)
{
  "types": "dist/index.d.ts",
  "module": "dist/index.js",
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "dev": "tsc -p tsconfig.build.json --watch --preserveWatchOutput"
  }
}
```

### **Key Takeaways**

- **`outDir` vs `rootDir`:** By setting `rootDir` to `src`, your `dist` folder stays clean. Instead of `dist/src/index.js`, you get `dist/index.js`.
- **`noEmit: false`:** Many base configs (like Vite's) set `noEmit: true` because they use Vite to transpile, not TSC. When you want TSC to actually generate files for a library, you must explicitly set this to `false`.
- **Watch Mode Tip:** Use `tsc --watch --preserveWatchOutput`. This prevents the terminal from clearing your scroll history.
- **Template your configs:** In a large monorepo, these `tsconfig.build.json` files become "commoditized." Copy-paste them between libraries, as they rarely change.

---

//////////////////////////////////////
## Section 8: Connecting Packages via pnpm Workspaces
//////////////////////////////////////

### **Connecting Packages via pnpm Workspaces**

To resolve the "red squiggles" (type errors) in the UI package after moving the models, you must explicitly define the internal dependency.

#### **Step 1: Add the `workspace:*` Dependency**

In `packages/ui/package.json`, add the dependency using the pnpm workspace protocol:

**From this repo:**

```json
// packages/ui/package.json
{
  "dependencies": {
    "@seeds/models": "workspace:*"
  }
}
```

```json
// packages/server/package.json
{
  "dependencies": {
    "@seeds/models": "workspace:*",
    "cors": "^2.8.5",
    "express": "^5.1.0",
    "winston": "^3.17.0",
    "yaml": "^2.8.0"
  }
}
```

- **How it Works:** This tells pnpm to resolve the package locally within the monorepo. The `*` indicates that the consumer will tolerate any version of the models package found in the workspace.
- **Build Order:** pnpm/Lerna/Nx understands this dependency graph. When you run `pnpm build` from the root, it will automatically build `@seeds/models` **before** building the UI and server.

#### **Step 2: Refactor Imports**

Once the dependency is linked, update source code to use package imports instead of relative file paths.

- **From Relative to Package Imports:**
  - *Old:* `import { SeedPacket } from "../../models/seed-packet.model.js"`
  - *New:* `import { SeedPacket } from "@seeds/models"`

**From this repo -- server using package imports:**

```typescript
// packages/server/src/load-data.ts
import type { SeedPacketCollectionModel } from '@seeds/models'

export function loadData(): SeedPacketCollectionModel {
  return yaml.parse(data) as SeedPacketCollectionModel
}
```

**From this repo -- UI using package imports:**

```typescript
// packages/ui/src/lib/seed-packets.state.ts
import { type SeedPacketCollectionModel, type SeedPacketModel } from '@seeds/models'
```

- **Consolidation:** Because we created an `index.ts` in the models package, multiple imports from different files can now be combined into a single import statement from `@seeds/models`.
- **Optimization Tip:** Use `import type` when only bringing in interfaces. This helps build tools with **tree-shaking**, as it signals that the dependency is not needed at runtime.

#### **Step 3: Run `pnpm i` to Sync**

After changing any `package.json`, always run `pnpm i` to update the symlinks and workspace state.

---

### **The Importance of Package Entry Points**

A common question is whether the `types` and `module` fields in `package.json` are strictly necessary. They are **essential**.

- **The "Building" Analogy:** Finding the package in `node_modules` is like finding the right building. The `types` and `module` fields are the instructions telling the compiler which specific room to enter to find the code.

```json
// packages/models/package.json
{
  "types": "dist/index.d.ts",
  "module": "dist/index.js"
}
```

- **`types`:** Tells TypeScript where to find the `.d.ts` declaration files for type checking.
- **`module`:** Tells the runtime/bundler where to find the compiled JavaScript (ESM).
- **Result of Missing Fields:** Even if the dependency is installed, the build will fail because it won't know where the compiled JavaScript or the type definitions reside.

---

### **Managing TypeScript Performance (LSP)**

As a monorepo grows (e.g., Stripe's 3.7+ million lines of code), the TypeScript Language Service Provider (LSP) can become a memory and performance bottleneck.

- **Project References:** Use TypeScript **Project References** (covered in Section 14). This generates `.tsbuildinfo` files, allowing TypeScript to perform incremental type-checking.
- **Hardware Limits:** Large TypeScript projects are memory-intensive. It is common for the language server to consume gigabytes of RAM.
- **The Future:** The TypeScript team is exploring performance rewrites (and tools like SWC/Go-based alternatives) because the current compiler is hitting performance ceilings.

---

//////////////////////////////////////
## Section 9: Extracting the "Server" Package
//////////////////////////////////////

### **Phase 3: Extracting the "Server" Package**

The goal is to move the Express server and its associated data out of the UI package. This creates a three-package monorepo where both the **Server** and **UI** depend on the **Models**.

#### **Step 1: Create the Package Structure**

```bash
mkdir -p packages/server/src
mkdir -p packages/server/tests
```

#### **Step 2: Move Files from UI to Server**

- **Source:** `packages/ui/src/server/*` -> `packages/server/src/`
- **Tests:** `packages/ui/tests/server/*` -> `packages/server/tests/`
- **Data:** `packages/ui/data/` -> `packages/server/data/` (Contains the large YAML data file)

#### **Step 3: Reuse Configuration Files**

Since the server is a Node-based project similar to models, copy the configuration files from models to save time:

Copy `package.json`, `tsconfig.json`, and `tsconfig.build.json` into `packages/server/`.

**Adjustments to `packages/server/package.json`:**

**From this repo:**

```json
{
  "name": "@seeds/server",
  "private": true,
  "version": "0.0.2",
  "type": "module",
  "repository": "https://github.com/mike-north/ts-monorepos-v2/tree/main/packages/server",
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest run --coverage",
    "lint": "eslint .",
    "build": "tsc -p tsconfig.build.json",
    "dev": "tsx --watch --watch-preserve-output src/index.ts"
  },
  "devDependencies": {
    "@types/cors": "^2.8.19",
    "@types/express": "^5.0.3",
    "@types/node": "^24.0.0",
    "tsx": "^4.20.0",
    "typescript": "~5.8.3",
    "vitest": "^3.2.3"
  },
  "dependencies": {
    "@seeds/models": "workspace:*",
    "cors": "^2.8.5",
    "express": "^5.1.0",
    "winston": "^3.17.0",
    "yaml": "^2.8.0"
  }
}
```

Key differences from the models package:
- Has **runtime dependencies** (`express`, `cors`, `winston`, `yaml`, and `@seeds/models` via `workspace:*`)
- Uses **TSX** for the dev script instead of `tsc --watch`
- Includes type definition packages (`@types/cors`, `@types/express`)

#### **Step 4: Updated Server Scripts (Introducing TSX)**

Mike recommends using **TSX** instead of `ts-node` for running TypeScript files directly in development. It has better support for modern ESM modules.

```json
"dev": "tsx --watch --watch-preserve-output src/index.ts"
```

**The server entry point (`packages/server/src/index.ts`):**

```typescript
import { initApp } from './app.js'

async function main() {
  const { app, cfg } = initApp()

  app.listen(cfg.port, () => {
    console.log(`Server listening - http://localhost:${cfg.port}`)
  })
}

main().catch(console.error)
```

**The app setup (`packages/server/src/app.ts`):**

```typescript
import express from 'express'
import cors from 'cors'
import { createRouter } from './routes.js'
import { ServerConfig, type ServerConfigParams } from './config.js'

const createRequestLoggingMiddleware = (cfg: ServerConfig): express.RequestHandler => {
  return (req, res, next) => {
    cfg.logger.info(`${req.method} ${req.url}`)
    next()
  }
}

export function initApp(config: ServerConfigParams = {}): {
  app: express.Application
  cfg: ServerConfig
} {
  const cfg = new ServerConfig(config)
  const app = express()
  app.use(cors({ origin: '*' }))
  app.use(createRequestLoggingMiddleware(cfg))
  app.use('/api', createRouter(cfg))
  return { app, cfg }
}
```

**The routes (`packages/server/src/routes.ts`):**

```typescript
import { Router } from 'express'
import { ServerConfig } from './config.js'
import { loadData } from './load-data.js'

export function createRouter(cfg: ServerConfig): Router {
  const router = Router()
  const seeds = loadData()
  router.get('/seeds', (req, res) => {
    cfg.logger.info('Responding with seed list')
    res.json(seeds)
  })
  return router
}
```

#### **Step 5: Path Verification (The Data File)**

If the server fails to load data, check the relative path in your `load-data.ts` file.

**From this repo:**

```typescript
// packages/server/src/load-data.ts
import * as yaml from 'yaml'
import * as fs from 'fs'
import path from 'path'
import type { SeedPacketCollectionModel } from '@seeds/models'

const DATA_FILE_PATH = path.join(process.cwd(), 'data', 'seeds.yml')
const data = fs.readFileSync(DATA_FILE_PATH, 'utf8')

export function loadData(): SeedPacketCollectionModel {
  return yaml.parse(data) as SeedPacketCollectionModel
}
```

Note: The path uses `process.cwd()` which resolves relative to where the process is started from (the `packages/server` directory when run with `pnpm --filter`).

#### **Step 6: Understanding the Build Graph (DAG)**

When you run `pnpm build` from the root, pnpm calculates the **Directed Acyclic Graph (DAG)**:
1. It sees UI and Server both depend on Models.
2. It builds **Models** first.
3. It then builds **UI** and **Server** (potentially in parallel since they are independent of each other).

#### **Step 7: Final Verification**

Run the following from the root to ensure everything is wired correctly:

```bash
pnpm i       # Link the new workspace dependency
pnpm check   # Type-checking across all packages
pnpm build   # Compile all packages (Models first, then Server + UI)
pnpm test    # Run the full test suite
```

**Result:** You now have a clean separation of concerns:
- `@seeds/models`: Shared types/interfaces (zero runtime dependencies)
- `@seeds/server`: Backend API and data loading
- `@seeds/ui`: Frontend Svelte application

---

//////////////////////////////////////
## Section 10: Monorepo Maintenance and Manifest Tooling
//////////////////////////////////////

### **Monorepo Maintenance and Manifest Tooling**

As a monorepo grows, keeping `package.json` files consistent across all packages becomes difficult. Mike introduces a suite of standalone tools designed to detect version mismatches, trim unused dependencies, and enforce manifest standards.

---

### **1. Manypkg: The Manifest Linter**

**Manypkg** acts like "Prettier for your `package.json` files." It doesn't just format JSON; it enforces logical rules and keeps the manifest metadata clean and standardized.

#### Steps:

1. **Install at workspace root:**
   ```bash
   pnpm add -D -w @manypkg/cli
   ```

2. **Check for violations:**
   ```bash
   pnpm manypkg check
   ```

3. **Auto-fix detected issues:**
   ```bash
   pnpm manypkg fix
   ```

#### **Key Rules & Detections**

| Rule | What it Checks |
|:-----|:---------------|
| **Production deps in root** | Discourages putting `dependencies` (runtime) in the root of a private monorepo. Since the root isn't published, these should be `devDependencies`. |
| **Repository metadata** | Ensures every sub-package points to the correct subdirectory in Git (e.g., `github.com/user/repo/tree/main/packages/ui`). |
| **Invalid package names** | Flags names using illegal characters or formats that npm would reject. |
| **Alphabetization** | Keeps dependencies sorted, minimizing Git diffs. |

**This repo** has Manypkg installed at the root:

```json
// Root package.json
{
  "devDependencies": {
    "@manypkg/cli": "^0.24.0"
  }
}
```

---

### **2. Syncpack: Version Consistency**

**Syncpack** handles "dependency drift" -- such as having 16 different versions of TypeScript across 20 packages. It helps consolidate the entire workspace onto a single, consistent version.

**This repo** uses Syncpack:

```json
// Root package.json
{
  "devDependencies": {
    "syncpack": "14.0.0-alpha.13"
  }
}
```

---

### **3. Knip: Pruning Dead Weight**

**Knip** is used for cleaning up the project by identifying:
- **Unused Exports:** Functions or types exported from a library that no other package is consuming.
- **Extraneous Dependencies:** Packages listed in your `package.json` that are never actually imported in your code.

---

### **Mike's Recommendation: Use the Right Tool for the Job**

Many monorepo tools have overlapping features. Mike advises a specialized approach:

| Task | Tool |
|:-----|:-----|
| Linting and fixing `package.json` metadata | **Manypkg** |
| Running tasks (build, test, lint) | **pnpm, Lerna, or Nx** |
| Dependency version consistency | **Syncpack** |
| Dead dependency/export detection | **Knip** |

**Why not use Manypkg for running tasks?** Tools like Lerna and Nx are **Graph Aware**. They understand which packages depend on others and can execute tasks in the correct order or skip them using caches. Manypkg's script runner is a simple "run this everywhere" tool.

---

//////////////////////////////////////
## Section 11: Syncpack Deep-Dive
//////////////////////////////////////

### **Syncpack: Managing Dependency Drift**

**Syncpack** detects and resolves version inconsistencies across external dependencies in a monorepo. It prevents "dependency drift" where different packages depend on slightly different versions of the same library.

#### **Benefits of Synchronization**
- **Faster Installs:** Deduplicating versions reduces the amount of code the package manager needs to download and link.
- **Repo Health:** Ensures the entire project advances together, reducing "it works in package A but breaks in package B" scenarios.

#### **Core Workflow**

1. **Install at workspace root:**
   ```bash
   pnpm add -D -w syncpack
   ```

2. **Lint for mismatches:**
   ```bash
   pnpm syncpack lint
   ```

3. **Fix mismatches (consolidate to highest version):**
   ```bash
   pnpm syncpack fix
   ```

#### **Mike's Advice for Large Projects**
- **Manual Control:** In complex projects, use `fix` with caution. Resolve mismatches one at a time or run reports periodically.
- **CI Integration:** Use Syncpack in your CI pipeline to "hold the line":
  ```bash
  pnpm syncpack lint --filter "react"
  ```
  This fails the build if a developer accidentally introduces a different version.
- **Scale:** Essential once a monorepo reaches 200+ packages, where manual version checking is impossible.

#### **Key Command Options**
Syncpack allows narrowing searches by dependency type:
- Runtime dependencies (`dependencies`)
- Development dependencies (`devDependencies`)
- Peer dependencies (`peerDependencies`)
- Specific package filters (using `--filter`)

---

//////////////////////////////////////
## Section 12: Hoisting Formatting & ESLint
//////////////////////////////////////

### **Hoisting Formatting (Prettier) to the Root**

When you move to a monorepo, "project-wide" concerns like linting and code formatting should be hoisted from individual packages to the root. This ensures a consistent code style across the entire repository.

#### Steps:

1. **Identify the Problem:** Running Prettier at the root fails if plugins (like `prettier-plugin-svelte`) are only installed inside a sub-package.

2. **Move Dependencies:** Remove `prettier` and `prettier-plugin-svelte` from `packages/ui/package.json` and add them to the **root** `package.json` under `devDependencies`.

3. **Sync:** Run `pnpm i` at the root.

4. **Configure Prettier at the root:**

   **From this repo (`.prettierrc`):**

   ```json
   {
     "plugins": ["prettier-plugin-svelte"],
     "overrides": [{ "files": "*.svelte", "options": { "parser": "svelte" } }],
     "svelteAllowShorthand": false,
     "svelteIndentScriptAndStyle": false,
     "svelteSortOrder": "options-scripts-styles-markup",
     "semi": false,
     "singleQuote": true,
     "trailingComma": "all",
     "arrowParens": "always",
     "printWidth": 90,
     "tabWidth": 2,
     "useTabs": true,
     "bracketSpacing": true,
     "bracketSameLine": false,
     "quoteProps": "as-needed"
   }
   ```

5. **Create a root format script:**

   **From this repo:**

   ```json
   "format": "prettier --write packages/*/{src,tests}/**/*.ts packages/*/{tailwind.config.js,postcss.config.cjs,vite.config.ts,svelte.config.js}"
   ```

---

### **Hoisting ESLint to the Workspace Root**

To achieve a consistent linting standard and improve performance, ESLint is hoisted from individual packages to the monorepo root.

#### Steps:

1. **Hoist Dependencies:** Move linting-related dependencies to the root `package.json`:

   ```json
   // Root package.json
   {
     "devDependencies": {
       "@eslint/js": "^9.28.0",
       "eslint": "^9.28.0",
       "typescript-eslint": "^8.34.0",
       "@types/node": "^24.0.0"
     }
   }
   ```

2. **Create ESLint config at the root:**

   **From this repo (`eslint.config.mts`):**

   ```typescript
   // @ts-check
   import eslint from '@eslint/js'
   import tseslint from 'typescript-eslint'

   export default tseslint.config(
     eslint.configs.recommended,
     tseslint.configs.strictTypeChecked,
     {
       languageOptions: {
         parserOptions: {
           projectService: true,
           tsconfigRootDir: process.cwd(),
         },
       },
     },
     {
       files: ['packages/**/src/**/*.ts', 'packages/**/tests/**/*.ts'],
       rules: {
         '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
         '@typescript-eslint/restrict-template-expressions': [
           'error',
           { allowNumber: true, allowBoolean: true },
         ],
       },
     },
     {
       ignores: ['**/assets/**/*', '**/dist/**/*'],
     },
   )
   ```

   Key points:
   - **`process.cwd()`** is used instead of `__dirname` to ensure linting always anchors to the project root.
   - **`ignores: ['**/dist/**/*']`** prevents linting compiled build artifacts.
   - The `files` pattern targets all packages: `packages/**/src/**/*.ts`.

3. **Run `pnpm i` to sync.**

---

### **Improving DX: Jump to Source Definition**

By default, command-clicking an import from another package takes you to the compiled `.d.ts` file in the `dist` folder, not the original `.ts` source.

**The Fix:** In `tsconfig.build.json`, add `declarationMap`:

**From this repo (`packages/models/tsconfig.build.json`):**

```json
{
  "compilerOptions": {
    "declaration": true,
    "declarationMap": true
  }
}
```

This creates "source maps" for your types. The IDE uses these to bridge the gap between the compiled library and the source code. This prevents the "developer hazard" of accidentally editing a file in `dist` that will be overwritten on the next build.

---

### **The "Patch" Workflow: Fixing Dependency Bugs**

When you find a bug in an external dependency, you can fix it locally without forking the repo and publishing a custom version to npm.

#### Steps:

1. **Identify the Bug:** Find a bug in an external dependency within `node_modules`.

2. **Edit Locally:** Fix the code/types directly in `node_modules`.

3. **Generate the Patch:**
   ```bash
   pnpm patch <package-name>
   # Make your fix
   pnpm patch-commit <path-to-patched-package>
   ```
   This generates a `.patch` file checked into your Git repository.

4. **Persistence:** Whenever anyone runs `pnpm i`, the package manager installs the official library and then **immediately applies your local patch** on top of it.

#### **Why include source code in published libraries?**
Mike advises including your `src` folder when publishing libraries to npm:
- **Better Spelunking:** Users can understand the library better.
- **Easier Patching:** Users can fix `src`, run your build script within `node_modules`, and generate a clean patch.
- **Ecosystem Citizenship:** While patches "get the job done," also open a PR to the original library to fix the bug for everyone.

#### **Monorepo Advantage**
In a monorepo, a single patch applied at the root will fix the dependency for **every package** that uses that specific version. This "fix once, apply everywhere" capability is a major maintenance win.

---

//////////////////////////////////////
## Section 13: Knip Deep-Dive
//////////////////////////////////////

### **Introduction to Knip**

**Knip** is a tool used to "garden" your monorepo by identifying two main types of waste:
1. **Unused Dependencies:** Packages listed in your `package.json` that aren't actually imported anywhere.
2. **Unused Exports:** Functions, variables, or types exported from a module that no other part of the monorepo is consuming.

**Knip vs. Tree Shaking:** While tree shaking eliminates dead code during the build process, Knip helps you clean up your source files and manifests *before* building. This results in faster install times, smaller build footprints, and a more deliberate API surface.

---

### **Setup and Configuration**

#### Steps:

1. **Install at the workspace root:**
   ```bash
   pnpm add -D knip
   ```

2. **Create `knip.json` in the root:**

   **From this repo:**

   ```json
   {
     "workspaces": {
       "packages/*": {
         "entry": ["src/{index,main}.ts"],
         "project": "src/**/*.{ts,svelte}"
       }
     },
     "ignoreDependencies": [
       "@manypkg/cli",
       "syncpack",
       "@vitest/coverage-v8",
       "@testing-library/svelte",
       "@tsconfig/svelte"
     ]
   }
   ```

   Key points:
   - **`entry`** tells Knip where to start walking the import graph (supports glob patterns like `{index,main}.ts`).
   - **`project`** tells Knip which files belong to the project (includes `.svelte` files for the UI package).
   - **`ignoreDependencies`** lists packages that are used by CLI tools or configs but never imported in code.

3. **Run Knip:**
   ```bash
   pnpm knip
   ```

---

### **Cleaning Up Dependencies**

Running `pnpm knip` will likely reveal "sloppy" copy-pasted dependencies:
- **Unused Runtime Dependencies:** Packages like `express` or `yaml` that might have been left over in the UI package after refactoring. Remove these from the relevant `package.json`.
- **Unused Dev Dependencies:** Tooling like `prettier` or `eslint` that you hoisted to the root should be removed from individual package manifests.

---

### **Handling Tooling & "Invisible" Dependencies**

Some dependencies are used by CLI tasks but never imported in code. Knip will flag these as unused.

**The Fix:** Add them to `ignoreDependencies` in `knip.json`:

```json
{
  "ignoreDependencies": [
    "@manypkg/cli",
    "syncpack",
    "@vitest/coverage-v8",
    "@testing-library/svelte",
    "@tsconfig/svelte"
  ]
}
```

---

### **Refactoring Unused Exports**

Knip identifies exports that have no consumers:
- **Duplicate Exports:** If a class is exported both as a `default` and a `named` export, Knip flags the unused one.
  - *Mike's Advice:* Bias toward **named exports**. They make refactoring and finding references much easier.
- **Dead Code:** Functions that were built but never used or are no longer needed can be safely deleted.

---

### **Summary of Benefits**
- **Deliberate APIs:** Prevents accidentally exposing internal guts to the rest of the monorepo.
- **Performance:** Slimmer `package.json` files lead to faster `pnpm install` cycles and cleaner build artifacts.
- **Automation:** Incorporating Knip into CI ensures that whenever a developer adds a dependency, they must actually use it or explicitly ignore it.

---

//////////////////////////////////////
## Section 14: Restoring the "Monolith" Dev Experience
//////////////////////////////////////

### **Restoring the "Monolith" Dev Experience**

In a monolith, `pnpm dev` is simple. In a monorepo, a standard recursive command like `pnpm run -r dev` fails because it runs tasks **sequentially**. Since the first task (usually `@seeds/models` in watch mode) never "finishes," the package manager never starts the server or the UI.

To get the "immediate feedback loop" back, we need to run these processes **concurrently**.

---

### **Using `concurrently` for Multi-Tasking**

#### Steps:

1. **Install at the workspace root:**
   ```bash
   pnpm add -D -w concurrently
   ```

2. **Create a shell script (`scripts/dev.sh`):**

   **From this repo:**

   ```bash
   #!/bin/bash
   pnpm dlx concurrently -n "Server,Models,Client" \
                -c "yellow,green,blue" \
                "pnpm --filter=@seeds/server run dev" \
                "pnpm --filter=models run dev" \
                "pnpm --filter=ui run dev"
   ```

   | Flag | Purpose |
   |:-----|:--------|
   | `-n "Server,Models,Client"` | Labels for each process in terminal output |
   | `-c "yellow,green,blue"` | Color-coding to keep interleaved logs readable |
   | `--filter=@seeds/server` | Target specific packages by name |

3. **Make it executable:**
   ```bash
   chmod +x scripts/dev.sh
   ```

4. **Update root `package.json`:**

   **From this repo:**

   ```json
   "scripts": {
     "dev": "scripts/dev.sh"
   }
   ```

---

### **Why Move to a Shell Script?**

As the number of packages grows, putting the `concurrently` command directly in `package.json` becomes unreadable. A dedicated shell script is easier to maintain, comment, and version control.

---

### **Verification: The Feedback Loop**

With this setup, the monorepo acts like a single application:

| Change | What Happens |
|:-------|:-------------|
| **Edit a Svelte component** | **Vite** hot-reloads the browser instantly |
| **Edit `server/src/index.ts`** | **TSX** detects the change and restarts Express immediately |
| **Edit `models/src/seed-packet.model.ts`** | **TSC** incrementally rebuilds into `dist/`. Because UI and Server depend on `dist/`, they detect the change and reload/rebuild accordingly. |

---

### **Key Takeaway: Filter Logic**

When using `pnpm --filter`, you can use:
- The **package name** from `package.json` (e.g., `@seeds/ui`)
- The **directory name** (e.g., `ui` or `./packages/ui`)

**Note from this repo:** The dev script uses both styles -- `@seeds/server` (full package name) and `models` / `ui` (short directory names). Using directory names is often safer if you are prone to typos in package naming.

---

//////////////////////////////////////
## Section 15: TypeScript Project References & Composite Projects
//////////////////////////////////////

### **TypeScript Project References & Composite Projects**

TypeScript **Project References** are specifically designed to speed up builds and language server (LSP) performance in monorepos. While standard monorepo linking allows packages to talk to each other, Project References allow TypeScript to perform **module-level incremental compilation**.

#### **Step 1: Enable Composite Mode**

Add `"composite": true` to every package's build configuration. This allows the compiler to generate `.tsbuildinfo` files that track the state of the build.

**From this repo (`packages/models/tsconfig.build.json`):**

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "declarationMap": true,
    "composite": true
  },
  "include": ["src"]
}
```

#### **Step 2: Establish References (Map the Graph)**

Project references represent the "edges" of your dependency graph. Every `workspace:*` dependency in `package.json` should have a matching `references` entry in the consuming package's tsconfig.

**From this repo (`packages/server/tsconfig.build.json`):**

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "composite": true
  },
  "include": ["src"],
  "references": [
    { "path": "../models/tsconfig.build.json" }
  ]
}
```

**From this repo (`packages/ui/tsconfig.json`):**

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "composite": true
  },
  "references": [
    { "path": "../models/tsconfig.build.json" }
  ]
}
```

**Rule of Thumb:** If `package.json` has `"@seeds/models": "workspace:*"`, then `tsconfig` should have `{ "path": "../models/tsconfig.build.json" }`.

#### **Step 3: Understand the Benefits ("Edit vs. Recreate")**

| Feature | Without Project References | With Project References |
|:--------|:---------------------------|:------------------------|
| **Rebuild Scope** | Entire Package | Individual Modules |
| **Build Strategy** | Throw away and recreate | Incremental "edit" |
| **Artifacts** | `.js`, `.d.ts` | `.js`, `.d.ts`, `.tsbuildinfo` |
| **Performance** | O(N) where N is package size | O(delta) where delta is scope of change |

- **Without Project References:** Every save treats the package as if built for the first time. TypeScript "throws away" the old build and recreates `dist/` from scratch.
- **With Project References:** TypeScript uses `.tsbuildinfo` to identify only the changed modules and "edits" the existing build output.

#### **Step 4: Impact on Language Server (LSP)**

Project references also tighten the feedback loop in your editor:
- **Faster Squiggles:** Type resolution is much faster when you change a type in a low-level package.
- **Memory Efficiency:** The LSP only loads the current project's AST plus the `.d.ts` declarations of its references, rather than the entire codebase.

#### **Step 5: Git Maintenance**

The `.tsbuildinfo` files are binary artifacts meant for the compiler, not humans. They should never be committed.

**From this repo (`.gitignore`):**

```gitignore
**/tsconfig.build.tsbuildinfo
```

---

### **Advanced Use Cases for Composite Projects**

Beyond build speed and LSP performance, Project References serve several critical architectural purposes:

#### **1. Enforcing Architectural Boundaries**
When you use Project References, TypeScript enforces a strict "No Reference, No Import" rule. If Package A tries to import from Package B but hasn't listed it in its `references` array, the compiler throws an error -- **even if the file exists.**

This allows architects to enforce a "Layered Architecture" (e.g., ensuring the `database` layer never accidentally imports a `UI` component).

#### **2. Managing Memory in Massive Projects**
The TypeScript Language Service normally keeps an entire project's AST in memory. For projects with millions of lines of code, this causes the editor to lag or crash.

By breaking the codebase into multiple referenced projects, the Language Server only loads the "current" project and the **declarations (`.d.ts`)** of its references, significantly reducing memory footprint.

#### **3. Safe Multi-Environment Projects (Node + Browser)**
If you have a shared `utils` package used by both a Svelte frontend (Browser) and an Express backend (Node), you can use targeted typings:
- `@seeds/models`: Uses generic `ESNext` library.
- `@seeds/server`: References `models` and includes `@types/node`.
- `@seeds/ui`: References `models` and includes `dom` libraries.

This prevents "type leakage" -- you won't accidentally use a Node.js-only API in your browser code.

#### **4. Orchestrating Build Orders via `tsc --build`**
TypeScript has a built-in orchestrator called "Build Mode" (`tsc -b`). When you run `tsc -b` at the root, TypeScript reads the references and **automatically calculates the build order**, no external tools needed.

#### **5. Shipping Source-Linked Libraries**
Using `composite` with `declarationMap` allows consumers of your library to jump directly into your `.ts` source files from their IDE instead of reading unreadable `.d.ts` files.

#### **6. Separating Tests without Sacrificing Safety**
You can have a `src` project and a `test` project. The `test` project references the `src` project. When you build for production, only `src` is compiled. Tests are never touched by the production compiler, but they remain type-checked against the source while coding.

---

//////////////////////////////////////
## Section 16: API Extractor
//////////////////////////////////////

### **API Extractor: Managing Public API Surfaces**

**API Extractor** is a tool by Microsoft that analyzes your library's declaration files (`.d.ts`) to provide a single, unified view of your public API. It is designed to work in tandem with **API Documenter**.

#### **Core Functions**

| Function | Description |
|:---------|:------------|
| **DTS Rollup** | Consolidates multiple scattered `.d.ts` files into one single file |
| **API Report** | Generates a Markdown file representing your public API (commit to Git for PR reviews) |
| **Release Maturity Levels** | Uses JSDoc tags to "trim" your API for different audiences |

**Release maturity tags:**
- `@internal`: Stripped from all but "untrimmed" rollups
- `@alpha`: Only in alpha, beta, and untrimmed rollups
- `@beta`: Only in beta and untrimmed rollups
- `@public`: Included in all rollups (the most mature)

---

### **Setup and Configuration**

#### Steps:

1. **Install:**
   ```bash
   pnpm add -D -w @microsoft/api-extractor
   ```

2. **Initialize inside your library package:**
   ```bash
   cd packages/models
   pnpm api-extractor init
   ```
   This generates `api-extractor.json`.

3. **Configure `api-extractor.json`:**

   **From this repo (`packages/models/api-extractor.json`) -- key sections:**

   ```json
   {
     "mainEntryPointFilePath": "<projectFolder>/dist/index.d.ts",

     "apiReport": {
       "enabled": true
     },

     "docModel": {
       "enabled": true
     },

     "dtsRollup": {
       "enabled": true,
       "untrimmedFilePath": "<projectFolder>/dist/<unscopedPackageName>-untrimmed.d.ts",
       "alphaTrimmedFilePath": "<projectFolder>/dist/<unscopedPackageName>-alpha.d.ts",
       "betaTrimmedFilePath": "<projectFolder>/dist/<unscopedPackageName>-beta.d.ts",
       "publicTrimmedFilePath": "<projectFolder>/dist/<unscopedPackageName>.d.ts"
     },

     "messages": {
       "extractorMessageReporting": {
         "default": { "logLevel": "warning" },
         "ae-missing-release-tag": { "logLevel": "warning" }
       }
     }
   }
   ```

   | Setting | Value | Purpose |
   |:--------|:------|:--------|
   | `mainEntryPointFilePath` | `dist/index.d.ts` | The compiled declaration file to analyze |
   | `untrimmedFilePath` | `dist/models-untrimmed.d.ts` | Everything including `@internal` |
   | `publicTrimmedFilePath` | `dist/models.d.ts` | Only `@public` exports -- the "safe" version |
   | `ae-missing-release-tag` | `warning` | Nags developers to tag every export |

---

### **The Workflow**

#### Steps:

1. **Add JSDoc tags to your exports:**

   **From this repo (`packages/models/src/seed-packet.model.ts`):**

   ```typescript
   /** @public */
   export type DateTime = string // ISO 8601

   /** @beta */
   export interface Distance {
     value: number
     unit: RawDistanceUnit
   }

   /** @public */
   export interface SeedPacketCollectionModel {
     seedPackets: SeedPacketModel[]
     version?: number
   }
   ```

2. **Build first (API Extractor needs compiled `.d.ts` files):**
   ```bash
   pnpm --filter @seeds/models build
   ```

3. **Run the extractor:**
   ```bash
   cd packages/models
   pnpm api-extractor run --local --verbose
   ```
   - `--local`: Development mode -- doesn't fail if the API report hasn't been updated yet.

4. **Review the generated API report:**

   **From this repo (`packages/models/etc/models.api.md`):**

   ```markdown
   ## API Report File for "@seeds/models"

   > Do not edit this file. It is a report generated by API Extractor.

   // @public
   export type DateTime = string;

   // @public (undocumented)
   export interface SeedPacketCollectionModel {
       seedPackets: SeedPacketModel[];
       version?: number;
   }
   ```

   This file shows warnings like `ae-forgotten-export` when you export a function but forgot to export the types it uses.

---

### **What API Extractor Solves**

#### 1. The "Too Much Information" Problem (Encapsulation)
- **Without API Extractor:** If you use `export`, it's public. Everyone sees it.
- **With API Extractor:** Tag a function as `@internal`. API Extractor creates a "clean" version for the public that **completely removes** it, while keeping an "untrimmed" version for internal use.

#### 2. The "Hidden Breaking Change" Problem (API Reports)
The API report committed to Git makes breaking changes **impossible to miss** during code review. Any change to a public function signature shows up clearly in a diff.

#### 3. The "Messy Types" Problem (DTS Rollup)
Instead of navigating `node_modules/your-lib/dist/models/interfaces/users/types.d.ts`, consumers get **one single `.d.ts` file**.

#### 4. The "Orphaned Types" Problem
If you export a function that returns a `User` object but forgot to export the `User` interface, **API Extractor throws an error** and refuses to build.

---

### **What You Get in `dist/`**

| File | Purpose |
|:-----|:--------|
| `models.d.ts` | Clean "safe" version for public consumers |
| `models-beta.d.ts` | Includes experimental features |
| `models-alpha.d.ts` | Includes alpha + beta + public |
| `models-untrimmed.d.ts` | Everything, including `@internal` for your own tests |

---

### **Git Strategy**

The API report is stored in `packages/models/etc/` and committed to Git. The `temp/` folder (intermediate JSON files) should be in `.gitignore`.

**From this repo (`.gitignore`):**

```gitignore
**/temp
```

---

### **The API Report for PR Reviews**

The API Extractor generates a Markdown file (the "API Report") inside the `temp` folder, then compares it with the committed version in `etc/`.

- **Visibility:** Because it is Markdown, it renders clearly on GitHub.
- **PR Impact:** Reviewers can see a clear diff of exactly what has changed in the exposed API surface.
- **Ripple Effects:** Makes it "clear as day" whether a code change has ripple effects that might break downstream users.

**Automated API Governance:**
- Bake report generation into your standard build process.
- Consider using a bot that automatically comments on Pull Requests with the updated API report.

---

//////////////////////////////////////
## Section 17: API Documenter
//////////////////////////////////////

### **API Documenter: Turning Code into Documentation**

**API Documenter** takes the machine-readable output from API Extractor (`.api.json`) and converts it into structured, human-readable documentation.

#### Steps:

1. **Install:**
   ```bash
   pnpm add -D -w @microsoft/api-documenter
   ```

2. **Run the generation command:**
   ```bash
   cd packages/models
   pnpm api-documenter markdown -i temp -o docs
   ```
   - `-i temp`: Input directory where the `.api.json` file resides.
   - `-o docs`: Destination folder for generated files.
   - **Formats:** Mike focuses on **Markdown** (renders natively in VS Code and GitHub), but the tool also supports **YAML** for Docusaurus.

3. **Review the generated docs:**
   - **Index Page:** Lists all packages.
   - **Package Page:** Lists classes, interfaces, and functions.
   - **Detail Pages:** Individual files for every model/function with full type signatures and descriptions.

---

### **Content Source: "Docs as Code"**

The content is automatically derived from:
- **TypeScript Types:** Interfaces, return types, parameter types extracted from code.
- **TSDoc Comments:** Descriptions and tags (`@param`, `@returns`) percolate through to documentation.

**From this repo (`packages/models/src/seed-packet.model.ts`):**

```typescript
/**
 * Plant and Seed Packet Data Model
 *
 * This file defines the complete data structure for representing plants, seeds, and their
 * characteristics for garden planning and plant placement optimization.
 *
 * Key Concepts for Non-Gardeners:
 * - Annual: Lives one growing season (e.g., tomatoes, lettuce)
 * - Perennial: Lives multiple years (e.g., fruit trees, asparagus)
 * - Companion Planting: Some plants grow better together, others inhibit each other
 */

/** @public */
export type DateTime = string // ISO 8601

/**
 * Plant lifespan determines how long a plant lives and when it reproduces
 */
enum PlantLifespan {
  annual = 'annual',     // Lives one growing season
  biennial = 'biennial', // Lives two years
  perennial = 'perennial', // Lives multiple years
}
```

These comments become the documentation content automatically.

---

### **Key Benefits & Use Cases**
- **Internal Browsing:** Developers can browse full API documentation within VS Code or GitHub without leaving their development environment.
- **Historical Tracking ("Time Machine"):** Committing the `docs/` folder to Git allows you to view the history of your API documentation over time.
- **Zero Maintenance:** Because the docs are generated from code, they can't "drift" from the actual implementation.

---

### **Maintenance Notes**
- **GitIgnore:** Ensure the `temp/` folder (intermediate JSON files) is in `.gitignore`.
- **Workspace Integration:** If you have multiple libraries, API Documenter can combine them into a single documentation site, providing a centralized "Table of Contents" for your entire monorepo.

---

//////////////////////////////////////
## Section 18: Lerna & Nx -- Build Orchestration
//////////////////////////////////////

### **Advanced Build Orchestration: Lerna**

**Lerna** is the original monorepo tool for JavaScript. Today, Lerna is maintained by the **Nx** team and essentially acts as a simplified, user-friendly wrapper around the Nx engine.

#### **Step 1: Initialize Lerna**

Lerna integrates seamlessly with pnpm, detecting `pnpm-workspace.yaml` and respecting `workspace:*` conventions automatically.

```bash
pnpm dlx lerna init
pnpm add -D -w lerna
```

**From this repo (`lerna.json`):**

```json
{
  "$schema": "node_modules/lerna/schemas/lerna-schema.json",
  "version": "0.0.0",
  "npmClient": "pnpm"
}
```

#### **Step 2: Running Tasks at Scale**

```bash
pnpm lerna run build       # Build all packages (graph-aware order)
pnpm lerna run test        # Test all packages
pnpm lerna run build,lint  # Run multiple tasks simultaneously
```

When you run Lerna, you will see "Powered by Nx" -- it uses Nx's core for the heavy lifting.

#### **Step 3: Advanced Execution Flags**

| Flag | Purpose | Example |
|:-----|:--------|:--------|
| `--stream` | Show live logs from all packages as they run | `pnpm lerna run build --stream` |
| `--concurrency <n>` | Limit parallel tasks (save CPU) | `pnpm lerna run test --concurrency 2` |
| `--scope <name>` | Limit to specific package(s) | `pnpm lerna run build --scope @seeds/ui` |

#### **Step 4: Deterministic Tasks and Caching**

Lerna (via Nx) treats tasks as **pure functions** -- same inputs should equal same outputs.
- **Flaky Task Detection:** Nx detects if a task's output changes even though inputs stayed the same.
- **Caching:** Nx caches successful task results. Unchanged code means instant results.

---

### **Dependency-Aware Task Execution (`--since`)**

The `--since` flag runs tasks only on changed packages -- and crucially, on anything **downstream** in the dependency graph.

#### Scenarios:

**Change `@seeds/models` (low-level):**
```bash
pnpm lerna run test --since=HEAD~1
# Runs tests for: models, server, AND ui (all three depend on models)
```

**Change `@seeds/server` only:**
```bash
pnpm lerna run test --since=HEAD~1
# Runs tests for: server ONLY (models and ui are not downstream)
```

**This repo** also has a pre-configured script for this:

```json
// Root package.json
"test-changed": "lerna run test --since=course-progress"
```

#### **Avoiding the "Unit Test Trap"**
- **The Trap:** Change a library, run tests for *just that library*, they pass. Assume everything is fine.
- **The Reality:** Your change broke a consumer three layers up the dependency graph.
- **The Solution:** Lerna/Nx validates the **whole project as composed together** without running every single test in the repo.

#### **Comparison: Lerna vs. `lint-staged`**
| Tool | Approach | Scope |
|:-----|:---------|:------|
| `lint-staged` | File-based -- looks at Git diff of individual files | Individual files |
| Lerna/Nx | Graph-based -- looks at changed *packages* and their dependents | Entire dependency tree |

---

### **Transitioning from Lerna to Nx**

While Lerna provides a simplified experience, **Nx** is the "full-fat" engine underneath. It offers deep performance optimizations, sophisticated task scheduling, and remote caching.

#### **Step 1: Install and Initialize Nx**

```bash
npm install -g nx   # or: volta install nx
pnpm nx init        # Configuration wizard
```

#### **Step 2: The Caching Mental Model**

The key to Nx is identifying **cacheable tasks**:

| Cacheable (Pure Functions) | Non-Cacheable (Interactive) |
|:---------------------------|:---------------------------|
| `build`, `lint`, `test` | `dev`, `watch`, `start` |
| `check`, `format`, `coverage` | Any interactive/live process |

If you run a cached test and the code hasn't changed, Nx prints the previous logs instantly -- 0ms.

#### **Step 3: Configure `nx.json`**

**From this repo:**

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "targetDefaults": {
    "test": {
      "dependsOn": ["^build", "^test"],
      "cache": true
    },
    "test:coverage": {
      "outputs": ["{projectRoot}/coverage"],
      "cache": true
    },
    "build": {
      "outputs": ["{projectRoot}/dist"],
      "cache": true
    },
    "lint": { "cache": true },
    "check": { "cache": true },
    "format": { "cache": true }
  },
  "plugins": [
    {
      "plugin": "@nx/eslint/plugin",
      "options": { "targetName": "lint" }
    },
    {
      "plugin": "@nx/vite/plugin",
      "options": {
        "buildTargetName": "vite:build",
        "testTargetName": "vite:test",
        "serveTargetName": "serve",
        "devTargetName": "vite:dev",
        "previewTargetName": "vite:preview"
      }
    }
  ],
  "nxCloudId": "684b39366455f01290e16c9c"
}
```

Key configuration points:
- **`"dependsOn": ["^build", "^test"]`** for the `test` target means: before testing a package, build and test all its dependencies first. The `^` prefix means "upstream dependencies."
- **`"outputs": ["{projectRoot}/dist"]`** tells Nx where to find and cache build artifacts.
- **Nx Plugins** (`@nx/eslint`, `@nx/vite`) replace complex shell commands with structured configuration.
- **`nxCloudId`** enables remote caching so the team shares build results.

#### **Step 4: Task Dependencies (`dependsOn`)**

One of Nx's most powerful features is defining task relationships:

```json
"test": {
  "dependsOn": ["^build", "^test"]
}
```

This means: before running `test` for any package, ensure all upstream dependencies have been `build`-ed and `test`-ed first.

**Why?**
1. **Real-world validation:** Testing against compiled `dist/` ensures the package works exactly as an external user would experience it.
2. **Tooling requirements:** Some tools require compiled JavaScript and declaration files.

#### **Step 5: Remote Caching (Nx Cloud)**

Remote caching allows a team to share a single "brain":
- If a CI server or teammate has already built a specific version of a package, you pull their result from the cloud.
- Mike recommends running "fresh" (non-cached) builds for the final deployment to main branch.

---

### **Nx vs. pnpm Workspaces**

Nx is **not** a package manager; it is a task orchestrator. They work together:

| Feature | pnpm Workspaces | Nx |
|:--------|:----------------|:---|
| **Primary Role** | Dependency management & symlinking | Task execution & orchestration |
| **Graph Awareness** | Basic (builds dependencies first) | Sophisticated (task & package graphs) |
| **Git Awareness** | None | High (`--since` flag for changed packages) |
| **Caching** | None | Advanced (local & remote/cloud) |
| **Task Dependencies** | Cannot say "build before test" | Built-in `dependsOn` logic |

---

### **Mike's Insight: The "Stale Cache" Skepticism**

A tiered trust approach for caching:

| Trust Level | Task Types |
|:------------|:-----------|
| **High Trust** | Formatting (`prettier`), linting |
| **Medium Trust** | Unit tests (great for PRs) |
| **Low Trust** | Final production build artifacts |

> "The closer to authoring you get, the more I'm willing to tolerate a cached build. For the final compiled output, I'd want that created fresh."

---

### **The "Eject" Strategy: When to Move to Nx**

Start with pnpm and Lerna for basics, "eject" to full Nx when:
- **Dozens of Tasks:** Mix of Manypkg, Syncpack, ESLint, Prettier, Vitest, API Extractor.
- **Complex Ordering:** Specific sequence of operations across multiple packages.
- **Avoiding "Shell Script Hell":** If you find yourself maintaining massive custom shell scripts to manage build order, switch to Nx for structured, maintainable workflow management.

---

//////////////////////////////////////
## Section 19: Strategic Monorepo Maintenance & Migration
//////////////////////////////////////

### **Strategic Monorepo Maintenance & Migration**

In this final Q&A session, Mike North shares architectural wisdom on structuring a monorepo for the long term.

---

### **1. Structuring for Growth: When to Split Packages**

A common dilemma is whether to keep code in one "fat" package or split it into many small ones.

- **The "Fragmentation Trap":** Don't split things apart too early. It is much harder to consolidate fragmented packages once users have installed them than to factor out a piece later.
- **The "Fat Core" Approach:** Start with a larger core package. If you eventually need to separate a feature, move it to a new package and re-export from the original for backward compatibility.
- **The Plugin Exception:** If your project uses a plugin architecture (features are interchangeable), model features as individual packages earlier.

---

### **2. Enterprise Caching & Security**

Large companies are often hesitant to store "unreleased build artifacts" on a third-party service.

- **Custom Storage:** For high-security environments, use tools like **Bazel** or override task caches to store artifacts in internal infrastructure (e.g., S3 buckets) rather than a vendor's cloud.
- **Trust Levels:** While Nx Cloud is excellent for open-source and many businesses, enterprise decisions often prioritize keeping data on trusted cloud providers (AWS/GCP).

---

### **3. Choosing Libraries: The AI/LLM Factor**

When choosing between libraries (e.g., Zod vs. Archetype), consider the "ecosystem support" dimension:
- **The LLM Advantage:** Popular libraries like Zod have been "ingested" by LLMs more thoroughly. Your AI coding assistant will provide more accurate, on-target help.
- **Community Support:** Popular tools have more Stack Overflow answers and a larger pool of potential hires.

---

### **4. Clever Nx Hacks: "Semantic" Commands**

You can create a folder with a `project.json` file that contains no actual code. This allows you to create custom commands like `nx dev serve` or `nx format manifests`. You use Nx to create a clean, semantically relevant CLI for your project by mapping "projects" to "nouns" and "targets" to "verbs."

---

### **5. Selling pnpm to Your Organization**

Focus on three dimensions:
| Dimension | Benefit |
|:----------|:--------|
| **Developer Productivity** | Faster installs, shorter CI/CD runs, quicker local builds |
| **Compute Savings** | Less RAM and CPU during installation |
| **Disk Efficiency** | Content-addressable storage uses far less disk space than npm |

---

### **6. Migration at Scale (100 Packages vs. 100 Engineers)**

Moving to a monorepo at scale is more **cultural** than technical.

- **Technical Lift:** pnpm can read existing `package-lock.json` or `yarn.lock` files to generate its own lockfile without drifting dependencies.
- **The Real Friction:** Training 100+ engineers to understand new conventions (like `workspace:*` dependencies).
- **Custom Tooling Audit:** Before migrating, audit your custom shell scripts. Scripts that rely on a specific `node_modules` layout are most likely to break during a pnpm transition.

---

### **Final Summary**

A successful TypeScript monorepo allows you to:

1. **Develop small:** Focus on individual packages.
2. **Validate big:** Ensure a low-level change doesn't break the entire system using graph-aware tools.
3. **Stay fast:** Use distributed caching and incremental builds to keep the feedback loop immediate.
4. **Maintain standards:** Use tools like API Extractor, Syncpack, and Knip to keep your code and dependencies clean.

**The complete toolchain from this repo:**

```
pnpm               -- Package management & workspace linking
TypeScript          -- Type checking with project references & composite builds
Vitest              -- Testing framework
ESLint              -- Linting (hoisted to root, type-aware)
Prettier            -- Formatting (hoisted to root, Svelte support)
Lerna               -- High-level task runner (powered by Nx)
Nx                  -- Low-level orchestrator with caching
API Extractor       -- Public API management & DTS rollups
API Documenter      -- Auto-generated documentation
Manypkg             -- Manifest linting
Syncpack            -- Dependency version consistency
Knip                -- Dead dependency/export detection
concurrently        -- Parallel dev processes
TSX                 -- TypeScript execution for Node (dev server)
Vite                -- Frontend build tool (Svelte)
```

//////////////////////
