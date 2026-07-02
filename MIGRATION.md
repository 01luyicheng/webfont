# Migration guide

What changed between webfont releases and how to update your setup. Each entry covers **before** / **after**, a **workaround on older versions**, and **steps after upgrading**.

Fixes from the issue backlog are listed here with a **minimum version** once they ship on npm. See also [CHANGELOG.md](./CHANGELOG.md) for the full release history.

---

## Next release — CLI `files` from config ([#2](https://github.com/itgalaxy/webfont/issues/2))

**Minimum version:** *pending* (fix in [#696](https://github.com/itgalaxy/webfont/pull/696); not yet on npm after 12.0.0)

### Before (12.0.0 and earlier)

- The CLI required at least one SVG path as a **positional argument**, even when `files` was set in a config file loaded via `--config`.
- Running config-only input failed or ignored the config `files` array:

  ```shell
  webfont --config webfont.config.json -d dist/icons
  # Help text, or only CLI paths used — not config `files`
  ```

- Passing **both** CLI paths and config `files` was ambiguous; older releases could prefer CLI input only.

Example config that did not work as intended on the CLI alone:

```json
{
  "files": ["src/icons/a.svg", "src/icons/b.svg"],
  "dest": "dist/icons",
  "fontName": "my-icons"
}
```

### After (upcoming release)

- **Config-only input:** `webfont --config webfont.config.json -d dist/icons` uses `files` from the config when no positional SVG paths are passed.
- **Mutual exclusion:** CLI positional paths and config `files` cannot be combined — webfont exits with a clear error:

  ```text
  Error: Cannot specify input files on the command line when `files` is set in the config file
  ```

- The programmatic API is unchanged: pass `files` in options or rely on cosmiconfig merge as before.

### Workaround on older versions (before upgrading)

Pass all globs on the command line; use the config only for other options (`fontName`, `dest`, `formats`, etc.) and **omit** `files` from the config:

```shell
webfont "src/icons/a.svg" "src/icons/b.svg" --config webfont.config.json -d dist/icons
```

Or use the API with explicit `files`:

```js
import { webfont } from "webfont";

await webfont({
  files: ["src/icons/a.svg", "src/icons/b.svg"],
  configFile: "webfont.config.json",
});
```

### After upgrading

1. Install the release that includes the fix (version TBD in this section when published):

   ```shell
   npm install webfont@<version>
   ```

2. Move input globs into the config `files` array (or keep using the CLI — but not both):

   ```shell
   webfont --config webfont.config.json -d dist/icons
   ```

3. Remove duplicate paths from `package.json` scripts if you previously duplicated globs on the CLI only because config `files` was ignored.
