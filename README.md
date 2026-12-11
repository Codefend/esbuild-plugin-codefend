<p align="center">
 <img src="./public/img/logo.png">
</p>

# esbuild-plugin-codefend

[![Latest CI workflow status](https://img.shields.io/github/actions/workflow/status/Codefend/esbuild-plugin-codefend/ci.yaml)](https://github.com/Codefend/esbuild-plugin-codefend/actions/workflows/ci.yaml)
![NPM](https://img.shields.io/npm/dt/esbuild-plugin-codefend)
[![npm unpacked size](https://img.shields.io/npm/unpacked-size/esbuild-plugin-codefend)](https://www.npmjs.com/package/esbuild-plugin-codefend)
![NPM](https://img.shields.io/node/v/esbuild-plugin-codefend)
![NPM](https://img.shields.io/npm/l/esbuild-plugin-codefend)

esbuild plugin for code obfuscation based on [Codefend](https://www.npmjs.com/package/codefend).

Supports esbuild 0.25.12 and newer within esbuild 0.25, 0.26, 0.27, and 0.28.

## Installation

Install the plugin in your existing esbuild project:

```bash
npm install -D esbuild-plugin-codefend
```

## Usage

### Recommended setup

Add the plugin to your `build.mjs`. Keep any other plugins and build settings your project needs.

```js
import { build } from "esbuild";
import { codefend } from "esbuild-plugin-codefend";

await build({
  entryPoints: ["src/main.js"],
  bundle: true,
  outfile: "dist/bundle.js",
  plugins: [codefend({ parser: { name: "startWithMAndUnderscore" } })],
});
```

### Options

The setup above selects the recommended `m_` convention. Omitting parser settings keeps the existing `codeOnly` default. The plugin transforms file contents; it does not rename files or folders.

See the [esbuild guide](https://codefend.github.io/docs/examples/esbuild) for supported options and build behavior, and the [configuration reference](https://codefend.github.io/docs/references/configuration) for transformation and debug settings.

### Naming convention

Use the recommended `m_` convention for application-owned names whose callers you control:

```js
function m_add(m_left, m_right) {
  return m_left + m_right;
}

console.log(m_add(2, 3));
```

Both supported parsers select these `m_` names:

```js
function Ox0(Ox1, Ox2) {
  return Ox1 + Ox2;
}

console.log(Ox0(2, 3));
```

Both versions print `5`. Generated names can vary. See the [naming rules](https://codefend.github.io/docs/basic-usage/naming-conventions/code-naming-convention) for the full convention.

Keep public exports, framework APIs, and external data contracts unchanged, and test the built application.

## Migrate an existing project with AI

Use the [copyable AI migration prompt](https://codefend.github.io/docs/basic-usage/naming-conventions/ai-assisted-migration) to help your coding assistant adopt the naming convention.

## Build behavior

The plugin transforms JavaScript and TypeScript file modules before bundling and minification. It runs whenever included, including watch builds. Use file entry points; `stdin` and virtual modules are not supported.

Build with your usual project command, or run:

```bash
node build.mjs
```

## Examples

Follow the [esbuild example](https://codefend.github.io/docs/examples/esbuild) in the Codefend documentation for complete source code, configuration, build commands, and expected output.

## Documentation

- [Codefend documentation](https://codefend.github.io/docs/)
- [All language and build examples](https://codefend.github.io/docs/examples/list)
- [Vite plugin](https://www.npmjs.com/package/vite-plugin-codefend), [esbuild plugin](https://www.npmjs.com/package/esbuild-plugin-codefend), [Rollup plugin](https://www.npmjs.com/package/rollup-plugin-codefend), and [Webpack plugin](https://www.npmjs.com/package/webpack-plugin-codefend)

## Changelog

See the [changelog](https://codefend.github.io/docs/changelog/esbuild).

## Contributing

Pull requests and bug reports are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for development commands and contribution guidelines.

## License

[MIT](./LICENSE.md)
