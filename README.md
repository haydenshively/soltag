# soltag

> [!WARNING]
> This library is not compatible with TypeScript 7. A compatible alternative now ships with [morpho-org/viem-dlc](https://github.com/morpho-org/viem-dlc).

Inline Solidity in TypeScript. Write Solidity inside a tagged template literal, get a data object with typed `abi`, `bytecode()`, `deployedBytecode`, and a `with(...args)` descriptor ready to spread into viem's deployless-via-factory reads.

```ts
import { sol } from 'soltag';

const lens = sol("Lens")`
  pragma solidity ^0.8.24;
  interface IERC20 { function balanceOf(address) external view returns (uint256); }
  contract Lens {
    function getBalance(address token, address user)
      external view returns (uint256)
    {
      return IERC20(token).balanceOf(user);
    }
  }
`;

lens.name;              // "Lens" (typed as literal)
lens.abi;               // precise, as-const ABI (via generated .d.ts)
lens.deployedBytecode;  // `0x${string}` (runtime bytecode)
lens.bytecode();        // `0x${string}` (creation bytecode)
lens.with();            // { abi, address, factory, factoryData } — spreadable into viem
```

## Features

- **`sol("Name")` tagged template** — write Solidity inline, get an `InlineContract` with typed ABI, creation bytecode, and a typed `with(...args)` descriptor that yields the CREATE2 address and factory calldata for any constructor argument set. Supports string interpolation for composing reusable fragments
- **Real-time IDE support** — inline Solidity diagnostics and contract-name validation via a TypeScript Language Service Plugin. ABI and `bytecode()` types are provided through generated `.d.ts` augmentation
- **Build-time compilation** — bundler plugin (Vite, Rollup, esbuild, webpack) compiles Solidity at build time so `solc` (8MB WASM) never ships to production
- **Data-oriented** — `InlineContract` is a plain data container. Use `abi` and `bytecode` with whatever execution library you prefer (viem, ethers, etc.)

## Install

```sh
pnpm add soltag viem solc
```

> **Note on `pragma solidity`:** The pragma in your Solidity source is a compatibility constraint checked by solc at compile time — it doesn't select a compiler version. As long as your installed `solc` version satisfies the pragma range (e.g. solc 0.8.28 satisfies `^0.8.24`), compilation proceeds. If it doesn't, solc will reject it with an error.

## Setup

### Bundler Plugin (recommended for apps)

Compiles `sol("Name")` templates at build time — `solc` is only needed during the build, not at runtime.

```ts
// vite.config.ts
import soltag from 'soltag/vite';

export default defineConfig({
  plugins: [
    soltag({
      solc: {
        optimizer: { enabled: true, runs: 200 }
      }
    })
  ],
});
```

Also available for other bundlers:

```ts
import soltag from 'soltag/rollup';
import soltag from 'soltag/esbuild';
import soltag from 'soltag/webpack';
```

### TypeScript Plugin (IDE support)

Add to your `tsconfig.json` for inline Solidity diagnostics and contract-name validation:

```json
{
  "compilerOptions": {
    "plugins": [{ "name": "soltag/plugin" }]
  }
}
```

> VS Code users: make sure your workspace is using the TypeScript version from `node_modules` (not the built-in one). Open a `.ts` file, click the TypeScript version in the bottom status bar, and select "Use Workspace Version".

#### TypeScript 7 note

soltag itself works with any installed TypeScript version, including 7 — it bundles its own TS 6 parser (`@typescript/typescript6`), so the bundler plugins and the `soltag` CLI don't depend on your project's `typescript` at all.

The IDE plugin is the exception: TypeScript 7's native language service doesn't load tsserver plugins yet (planned for ≥7.1), so inline Solidity diagnostics require the editor to run a TS ≤6 tsserver. To keep the plugin in your editor while using TS 7 for `tsc` in CI, use Microsoft's side-by-side aliases:

```json
"typescript": "npm:@typescript/typescript6@^6.0.2",
"@typescript/native": "npm:typescript@^7.0.2"
```

On TS 7 without the plugin, use the CLI below to generate `.soltag/types.d.ts` — type narrowing for `abi` / `with(...)` works as usual once the generated file is in your tsconfig — use `"include": ["src", ".soltag/**/*"]` (an explicit pattern; a bare `".soltag"` entry is silently ignored because TypeScript excludes dot-directories from wildcard matching).


### CLI (CI type generation)

The TypeScript plugin generates `.soltag/types.d.ts` automatically in the IDE, but CI environments don't run `tsserver`. Use the CLI to generate the same file so that `tsc --noEmit` gets full type narrowing:

```sh
soltag              # uses tsconfig.json in cwd
soltag -p ./path    # uses a specific tsconfig.json
```

### Syntax Highlighting (VS Code)

For Solidity syntax highlighting inside `sol` template literals, install [soltag-highlighter](https://marketplace.visualstudio.com/items?itemName=haydenshively.soltag-highlighter).

## Usage

### Basic

```ts
import { sol } from 'soltag';

const math = sol("Math")`
  pragma solidity ^0.8.24;
  contract Math {
    function add(uint256 a, uint256 b) external pure returns (uint256) {
      return a + b;
    }
  }
`;

math.name;              // "Math"
math.abi;               // readonly [{ type: "function", name: "add", ... }]
math.bytecode();        // creation bytecode
math.deployedBytecode;  // runtime bytecode
math.with().address;    // deterministic CREATE2 address (no-arg contract)
```

### Constructor arguments

For contracts with constructors, `bytecode()` accepts typed arguments:

```ts
const token = sol("MyToken")`
  pragma solidity ^0.8.24;
  contract MyToken {
    uint256 public supply;
    constructor(uint256 _supply) {
      supply = _supply;
    }
  }
`;

token.bytecode(1000n); // creation bytecode + ABI-encoded constructor args
```

### Using with viem

`InlineContract` is a data container — use its properties with any execution library. Here are examples using viem.

#### Deployless read via `stateOverride`

Inject an undeployed contract's code at its deterministic address to read on-chain state without deploying:

```ts
import { createPublicClient, http } from 'viem';
import { mainnet } from 'viem/chains';
import { sol } from 'soltag';

const client = createPublicClient({ chain: mainnet, transport: http() });

const IERC20 = `
  interface IERC20 {
    function balanceOf(address) external view returns (uint256);
  }
`;

const lens = sol("BalanceLens")`
  pragma solidity ^0.8.24;
  ${IERC20}
  contract BalanceLens {
    function getBalance(address token, address user)
      external view returns (uint256)
    {
      return IERC20(token).balanceOf(user);
    }
  }
`;

// NOTE: Works with multicall!
const balance = await client.readContract({
  address: lens.stateOverride.address,
  abi: lens.abi,
  functionName: 'getBalance',
  args: [USDC, userAddress],
  stateOverride: [lens.stateOverride],
});
```

#### Deployless read with constructor args

For contracts that use `immutable` variables (assigned in the constructor), use viem's `factory` and `factoryData` instead of `stateOverride` (see [Immutables Caveat](#immutables-caveat)). `lens.with(...args)` returns a spreadable `{ abi, address, factory, factoryData }` descriptor — the address is the real CREATE2 address for the given constructor args, and `factoryData` is already wrapped in the `salt || initcode` format expected by the canonical factory:

```ts
import { sol } from 'soltag';

const lens = sol("Aggregator")`
  pragma solidity ^0.8.24;
  contract Aggregator {
    uint256 public immutable threshold;
    constructor(uint256 _threshold) {
      threshold = _threshold;
    }
    function check(uint256 value) external view returns (bool) {
      return value >= threshold;
    }
  }
`;

// NOTE: Multicall won't work this way.
const result = await client.readContract({
  functionName: 'check',
  args: [100n],
  ...lens.with(50n),
});
```

> `lens.with(...args)` is typed through the generated `.d.ts`, so the constructor arguments you pass are checked against the contract's constructor signature. For no-arg contracts, call `lens.with()` with no arguments.

#### Overriding an existing contract

Inject replacement code at an existing deployed contract's address — useful for adding or modifying view functions:

```ts
const mockToken = sol("MockToken")`
  pragma solidity ^0.8.24;
  contract MockToken {
    function balanceOf(address) external pure returns (uint256) {
      return 1_000_000e18;
    }
  }
`;

const balance = await client.readContract({
  address: USDC,
  abi: mockToken.abi,
  functionName: 'balanceOf',
  args: [userAddress],
  stateOverride: [{
    address: USDC,
    code: mockToken.deployedBytecode,
  }],
});
```

### Composing with fragments

The `sol` tag supports string interpolation, so you can define reusable Solidity fragments and compose them:

```ts
const IERC20 = `
  interface IERC20 {
    function balanceOf(address) external view returns (uint256);
    function decimals() external view returns (uint8);
  }
`;

const balanceLens = sol("BalanceLens")`
  pragma solidity ^0.8.24;
  ${IERC20}
  contract BalanceLens {
    function getBalance(address token, address user)
      external view returns (uint256 balance, uint8 decimals)
    {
      balance = IERC20(token).balanceOf(user);
      decimals = IERC20(token).decimals();
    }
  }
`;
```

The bundler plugin resolves `const` string interpolations at build time, so these templates are still compiled ahead of time. Interpolations that can't be statically resolved (e.g. variables from function calls) will cause a build error — extract the dynamic part into a separate contract or make it a `const`.

### Pulling in `.sol` files

For interfaces and libraries that already live in `.sol` files (typically a Foundry project alongside your TS code), use `solFile` to splice their content into a lens at build time. The bundler plugin reads the file at build time and inlines its contents.

```ts
import { sol, solFile } from 'soltag';

const lens = sol("VaultReader")`
  pragma solidity ^0.8.24;

  ${solFile("./contracts/IVault.sol")}

  contract VaultReader {
    function read(IVault v) external view returns (uint256) {
      return v.totalAssets();
    }
  }
`;
```

**Paths.** Relative (`./`, `../`) and absolute paths are resolved against the `.ts` file's directory — verbatim, no `cwd` or import-search logic. Bare specifiers (e.g. `@repo/contracts/solidity/IVault.sol`) go through Node's package resolver, so they work the same way as any other TypeScript import — see [From a workspace package](#from-a-workspace-package) below.

**Pragmas.** By default, `solFile` strips the leading `// SPDX-License-Identifier` comment and `pragma solidity / abicoder / experimental` directives from the file. Your lens template owns the pragma at the top; helpers contribute contract bodies. Pass `{ raw: true }` to opt out.

**Edits hot-reload.** `solFile` re-reads on every resolution, so editing an imported `.sol` file is picked up on the next editor poll without restarting tsserver, and the build sees the new content on the next compile.

#### From a workspace package

In a pnpm/yarn workspace where Solidity sources live in a sibling package, expose the `.sol` files via the package's `exports` map and import them by name:

```jsonc
// packages/contracts/package.json
{
  "name": "@repo/contracts",
  "exports": {
    "./solidity/*.sol": "./solidity/*.sol"
  }
}
```

```ts
// apps/web/src/lens.ts
import { sol, solFile } from 'soltag';

const lens = sol("VaultReader")`
  pragma solidity ^0.8.24;
  ${solFile("@repo/contracts/solidity/IVault.sol")}
  contract VaultReader { ... }
`;
```

Resolution is anchored at the importing `.ts` file (not the build's `cwd`), so pnpm's symlinked `node_modules` and the package's `exports` map both work as expected. `require.resolve` only resolves the path — it never tries to load the `.sol` file as JavaScript, so the unknown extension is fine.

> **`exports` conditions.** Resolution runs through Node's CommonJS resolver, so the `.sol` entry must match under the `require` / `default` / `node` condition set. A plain string mapping (as above) is the simplest shape and matches everywhere. Conditional objects work too as long as they include a `default` (or `require`) branch — an `import`-only branch will fail to resolve at build time with `ERR_PACKAGE_PATH_NOT_EXPORTED`.

#### Transitive imports (e.g. `forge flatten`)

`solFile` reads exactly one file — it does not follow `import` statements inside the `.sol` itself. For contracts with deep dependency graphs (OpenZeppelin, etc.), the recommended pattern is to flatten as a codegen step in your `package.json` and **commit the flattened output**:

```json
{
  "scripts": {
    "codegen:sol": "forge flatten contracts/src/Vault.sol --root contracts -o generated/Vault.flat.sol",
    "prebuild": "pnpm codegen:sol"
  }
}
```

Then reference the committed flat file:

```ts
const lens = sol("VaultReader")`
  pragma solidity ^0.8.24;
  ${solFile("../generated/Vault.flat.sol")}
  contract VaultReader { ... }
`;
```

This keeps `forge` (and any other Solidity-specific tooling) out of your build environment — Vercel, Netlify, Cloudflare Pages, and CI workflows that aren't already foundry-aware don't need to install anything to build the project.

## How It Works

### Bundler plugin

1. The bundler plugin parses each file's AST to find `sol("Name")` tagged templates
2. For templates with interpolations, resolves `const` string values statically
3. Compiles the resolved Solidity with `solc-js` during the build
4. Replaces `` sol("Name")`...` `` with `new InlineContract("Name", {...})` containing the pre-compiled ABI and bytecode
5. At runtime, no compilation happens — property access returns pre-compiled data directly

### TypeScript Language Service Plugin

1. The TS plugin runs in `tsserver` (your editor's TypeScript process)
2. It finds `sol("Name")` tagged templates, compiles them with solc-js, and extracts the ABI
3. Generates `.soltag/types.d.ts` with module augmentation that narrows `abi` to precise "as const" types and types `bytecode(...)` / `with(...)` constructor arguments per contract
4. Reports inline Solidity compilation errors and warns if the contract name doesn't match any contract in the source

## Immutables Caveat

Solidity `immutable` variables are assigned in the constructor and baked into the runtime bytecode during deployment. The `deployedBytecode` returned by solc (and exposed by `InlineContract`) contains **placeholder zeros** in immutable slots — the real values are only filled in when the constructor actually runs on-chain.

This means **`deployedBytecode` is unsuitable for `stateOverride` injection** when the contract uses immutable variables. The zeroed slots will cause the contract to behave incorrectly.

If your contract uses immutables or otherwise depends on constructor arguments, use `with(...constructorArgs)` instead of `stateOverride`. `with(...)` derives the correct CREATE2 address for the fully-encoded initcode and returns the `{ address, factory, factoryData }` tuple that viem expects for a deployless call via the canonical CREATE2 factory, so the constructor runs as part of that counterfactual deployment path.

`bytecode(...constructorArgs)` still returns the raw creation bytecode with ABI-encoded constructor args appended, but it is lower-level than most callers need. `with(...)` is the higher-level API for viem because it packages that initcode together with the matching address and factory calldata.

## API

### `sol`

```ts
function sol<TName extends string>(name: TName):
  (strings: TemplateStringsArray, ...values: string[]) => InlineContract<TName>;
```

Factory that returns a tagged template function. The `name` must match a contract in the Solidity source. The bundler plugin transforms `sol("Name")` calls at build time — `sol` itself never executes at runtime.

### `InlineContract<TName>`

```ts
class InlineContract<TName extends string = string> {
  // The contract name (typed as a string literal)
  get name(): TName;

  // The contract's ABI (narrowed to precise type via generated .d.ts)
  get abi(): Abi;

  // Runtime bytecode as emitted by solc (see Immutables Caveat)
  get deployedBytecode(): Hex;

  // Convenience object for viem's stateOverride parameter. The address is the
  // no-args CREATE2 address; this is only meaningful for contracts that don't
  // take constructor args (see Immutables Caveat). Use `with(...)` otherwise.
  get stateOverride(): { address: Address; code: Hex };

  // Creation bytecode, optionally with ABI-encoded constructor args appended
  bytecode(...args: unknown[]): Hex;

  // Spreadable { address, factory, factoryData } for viem's deployless-via-factory
  // read pattern. The address is correct for any contract — it's derived from the
  // creation bytecode with encoded args appended. `factoryData` is pre-wrapped in
  // the `salt || initcode` format the canonical CREATE2 factory expects.
  with(...args: unknown[]): { address: Address; factory: Address; factoryData: Hex };
}
```
