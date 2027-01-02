# `stly`: the agentic CLI for Structly

Query and manage your Structly catalog from your terminal or coding agent.

- Discover commands with `stly cli search` and inspect their inputs with `stly schema`.
- Work with structured JSON input and output.
- Preview requests with `--dry-run` before making changes.

To set up your coding agent, give it the [Structly agent setup prompt](https://docs.structly.io/agent-setup/prompt.md) and ask it to follow the instructions.

Install on macOS with Homebrew:

```sh
brew install --cask structly-io/stly/stly
```

Homebrew automatically registers the tap. The full Cask name approves this tap
for the initial install on Homebrew 7.
After installation, use the short name to update:


```sh
brew update
brew upgrade --cask stly
```

Running `stly` without arguments in an interactive terminal checks for a new
public release, at most once per day. If an update is available, choose **Update
now**, **Skip**, or **Skip until next version** with the arrow keys and Enter
(or press 1, 2, or 3). Escape skips the prompt. Homebrew installations run
`brew upgrade --cask stly`; run `stly` again after Homebrew finishes. Manual
installations receive a download link. Set `STLY_NO_UPDATE_CHECK=1` to disable
automatic checks. Successful API responses can include top-level `notices`
for newer CLI or Skills versions, even in pipes. CI skips automatic checks.

Install [Structly Skills](https://github.com/structly-io/skills) for your user account by default. Add `--project` to every command for a Git project, including existing project installations. `--global` remains supported.

```sh
stly skills install
stly skills check
stly skills update --dry-run
```

Review each destination, then run `stly skills update --commit <previewed-sha>`
and restart your agent. Full installs track new Skills. Use `--all` on both
preview and update to expand a selection. Back up local edits before approving
`--force`, including when switching from an unmanaged installation.

With no saved policy, `auto` upgrades Homebrew stly and managed Skills.
Use `stly skills startup --policy notify` for notices or `--policy off` to skip startup checks. Existing policies are preserved. Run `stly skills startup`
at task start. Use the same `--project`, `--global` or `--path` scope throughout.
Release checks are cached for a day. Local edits block automatic replacement.
Restart your agent after Skills updates.

Previously registered the tap with the `structly-io/stly.git` URL?
[Switch your existing tap](https://github.com/structly-io/homebrew-stly#switch-an-existing-tap) once.

Sign in and explore your catalog:

```sh
stly auth login
stly services list --fields id,name
stly --help
stly services --help
stly services list --help
```

`stly auth login` stores your session in macOS Keychain by default. If Keychain is locked,
unlock it and retry. If you signed in with a version that used a global session file,
run `stly auth login` again. You can remove the old JSON file from
`~/Library/Application Support/stly/sessions/` when you no longer need it.

Run `stly` for a short getting-started guide. Use `stly cli search "find an Endpoint"` to
find a command and `stly schema services list` to inspect its JSON schema. CLI-authored
help, guidance, and errors are in English; server responses and user data retain
their original content.

Use `stly secret-items list`, `stly secret-entries list`, and `stly secret-usages list`
to find where keys are managed, which copies exist, and who reads them.
Preview a copy move with `stly secret-entries assignment <id> --target-item <id>`
and apply it with `stly secret-entries assign <id> --target-item <id> --if-match <etag>`.
Keep secret and configuration values out of metadata and search terms.
Dry runs hide the entire metadata request body.

Run `stly hosts sync-plan` to preview Host creation and Service links. Review
the changes and their dependencies before using `stly hosts sync`. See
`stly schema hosts sync` for the approval input and plan token.

Use `stly taxonomies get <id>` to read the current definition and ETag.
Run `stly taxonomies validate <id> --input changes.json --if-match <etag>`
with the full proposed name and definition. If any changes, removals, or warnings
are reported, review them before running `stly taxonomies update` with the same
ID, input, and ETag plus `--confirm`.

`stly endpoints list` shows active and deprecated Endpoints by default.
Use `--lifecycle retired` to see retired Endpoints or `--lifecycle all` for synchronization.
The 17 Catalog list commands and `catalog search` hide archived assets by default.
Use `--archive archived` or `--archive all` to include them, and use `--archive all` before creating an asset that may already exist.
With either value, `endpoints list` does not send the default `--lifecycle current` unless you pass `--lifecycle`.
Synchronization reads every page with `--archive all`, and Endpoints with `--archive all --lifecycle all`.
Read the ETag with `stly endpoints get <id>`, then run
`stly endpoints retire <id> --if-match <etag>` or `stly endpoints unretire <id> --if-match <etag>`.
Read the detail again after each change. Retirement preserves specifications and links.

Preview archive impact with `stly <resource> archive-preview <id>`.
Archive with `stly <resource> archive <id> --if-match <etag> --confirm`, and add `--acknowledge-active` when the preview `active_warning` is true.
Restore with `stly <resource> restore <id> --if-match <etag>`. Restore does not change lifecycle.
If the server returns 404 `ROUTE_NOT_FOUND` for `/archive`, stop. That response is not a delete or a successful archive change.

Before adding Workflow calls, use `stly workflows validate` or `stly relations validate`
to check the top-level `warnings` array for retired or unverified Endpoints.
Writes also return these warnings and can succeed. Dry runs skip the checks.

Catalog list commands return one page at a time, starting with up to 100 items.
Use `--page` and `--per-page` to select a page. The JSON output puts the
items in `data` and the matching total and next-page indicator in `pagination`.
`--fields` selects top-level fields from each item. Unknown names are rejected before the request, and the error lists the allowed fields.

Requires an Apple Silicon Mac; Intel Macs are not supported. See the [installation guide](https://docs.structly.io/en/stly/install/)
for setup and updates, or download binaries from [Releases](https://github.com/structly-io/stly/releases).
