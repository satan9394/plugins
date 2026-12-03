# Fork notes

A fork of [magpie-community/plugins](https://github.com/magpie-community/plugins)
kept for one package: `packages/commandcode`.

## What changed

Jev is listed the way Command Code's own model page
(`commandcode.ai/models/jev-1-14-0`) defines it, not as the floating
`typesafe/jev`:

- magpie model id `jev-1.14.0`, name **Jev 1.14.0**, context 32768;
- the wire id is the pinned `typesafe/jev-1.14.0`;
- `jev-1.14`, `jev-1.14.0` and `typesafe/jev-1.14.0` resolve to the pinned
  release; `jev`, `jev-latest`, `typesafe-ai/jev` and `typesafe/jev` stay the
  floating `typesafe/jev` the CLI's own table names.

Everything else in the package is upstream, unchanged.

## How this machine uses it

Installed into magpie from this checkout by path, so the folder must stay
where it is:

```
magpie plugin add E:\Code_file\Claude_code\projects\magpie-plugins-fork\packages\commandcode
```

The upstream npm package of the same name was removed, so only this copy
serves the `commandcode-plan` provider. The sign-in is kept in
`~/.config/magpie/plugin-auth.json` and survives removing/re-adding.

## Using it

It is a decision model, not a chat model: agents never pick it, and it does
not appear in `/v1/models`.

- **As a routing group's classifier** (the main use): in magpie, Routing →
  the group → classifier, or from a shell:

  ```
  magpie group set <group> classifier=commandcode-plan/jev-1.14.0 effort=auto
  ```

  With `effort=auto`, each turn's reasoning effort is the one Jev rates.

- **Directly, through System One**:

  ```
  curl -s http://127.0.0.1:3425/v1/systemone \
    -H "Content-Type: application/json" \
    -d '{"model":"commandcode-plan/jev-1.14.0",
         "state":"Payments failed for three days.",
         "questions":{"urgent":{"type":"noul","instructions":"Does this need urgent attention?"}}}'
  ```

  Question types are `noul` (yes/no probability), `choice` (named options)
  and `score` (an ordered scale). The reply names the wire model,
  `typesafe/jev-1.14.0`.

## Updating

```
git pull
magpie plugin update            # or: magpie plugin add <path> again
magpie provider models commandcode-plan +jev-1.14.0
```

The last line matters when a model-list refresh drops the exposure: magpie
keeps the exposed list in `~/.config/magpie/providers.json`.

## Checks

```
bun test packages/commandcode
bun scripts/check.mjs commandcode
```

A live check that goes through magpie (not a vendor call):

```
curl -s http://127.0.0.1:3425/v1/systemone \
  -H "Content-Type: application/json" \
  -d '{"model":"commandcode-plan/jev-1.14.0","state":"ping","questions":{"ok":{"type":"noul","instructions":"Is this a test?"}}}'
```

The reply's `model` should read `typesafe/jev-1.14.0`.

## Known

- A decision model is not a chat model: magpie uses it for routing-group
  classifiers and `/v1/systemone`. OpenCode v2 may still list it among chat
  models (`opencode2.mjs` does not filter `decides`); picking it there is a
  400 from Command Code.
- The plugin adds a second Command Code provider next to magpie's built-in
  `commandcode`. Both are the same account; the auto routing group keeps only
  the built-in one's DeepSeek entry.
