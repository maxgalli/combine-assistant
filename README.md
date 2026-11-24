# combine-assistant

An AI assistant for **CMS Combine** (HiggsAnalysis-CombinedLimit). It
assembles MCP servers and skills into one coherent agent that
answers Combine questions with citations and runs Combine commands to
reproduce, diagnose, and confirm results.

This repo is the *assembly layer*. The servers live in their own repos:

| Piece | Repo | Role |
|---|---|---|
| Retrieval MCP | [`combine-mcp`](https://github.com/maxgalli/combine-mcp) | Read-only search/fetch over docs, paper, code, forum. |
| Execution MCP | [`combine-run-mcp`](https://github.com/maxgalli/combine-run-mcp) | Runs a Combine command in an isolated workspace. |

## Layout

`config/` is the single source of truth (the tree that ships to CVMFS
and that opencode reads). The Claude Code discovery paths are symlinks
into it, so there is no duplicated content.

```
combine-assistant/
├── VERSION
├── bin/setup.sh              opencode: source to point at config/
├── script/cvmfs-deploy.sh    stage + publish config/ to CVMFS
├── .mcp.json                 Claude Code: MCP registration
├── AGENTS.md            -> config/AGENTS.md      (symlink)
├── .claude/skills      -> ../config/skills       (symlink)
└── config/
    ├── opencode.json         providers, model, MCP servers, permissions
    ├── AGENTS.md             persona / system prompt
    └── skills/combine/
        └── SKILL.md          routing + execution guidance
```

## Using it

### Claude Code

Open this repo in Claude Code. The `combine` and `combine-run-remote`
MCP servers are auto-registered from [`.mcp.json`](.mcp.json), and the
skill is discovered via the `.claude/skills` symlink. Claude Code uses
its own model — nothing to configure here.

### opencode

```bash
source ./bin/setup.sh        # wires opencode at this repo's config/
export AIGW_API_KEY=<key>    # your own CERN AI Gateway key (see below)
opencode
```

Keys are per-user (there is no shared key) and must belong to the
`cms-combine-agent` team, so do this in order:

1. **Subscribe to the e-group** [`cms-combine-agent-users`](https://groups-portal.web.cern.ch/group/cms-combine-agent-users/details).
2. **Log in once** at <https://aigw.cern.ch>. The gateway registers you on that
   first visit and adds you to the team a few minutes later. Until then you are
   in the default *sandbox* team, which offers fewer models than
   `cms-combine-agent`.
3. **Create the key** at [aigw.cern.ch/ui/api-keys](https://aigw.cern.ch/ui/api-keys/),
   selecting the **`cms-combine-agent`** team. If the team is not offered, step 2
   has not gone through yet — wait a few minutes and reload. Leave the model
   selection at **All Team Models**.
4. **Export it** as above, ideally from your shell profile.

`setup.sh` handles both the binary and the config:

- **Binary.** It uses an `opencode` already on your PATH. If there
  isn't one, it borrows the **combagent** binary published on CVMFS
  (default: `/cvmfs/cms-griddata.cern.ch/cat/sw/combagent/latest/bin`;
  override with `COMBINE_ASSISTANT_OPENCODE_BIN`). combagent is our
  rebranded opencode build (see the combagent branch of the opencode
  fork). So on lxplus/SWAN you need no install; elsewhere, install
  opencode (`curl -fsSL https://opencode.ai/install | bash`) or point the
  variable at one.
- **Config.** It sets `OPENCODE_CONFIG_DIR` to this repo's `config/`,
  which **adds** the Combine MCP servers, the skill, the persona, and a
  default model on top of your own global opencode config (opencode
  merges config sources — it doesn't replace them). When `config/` is
  read-only (CVMFS) it is copied to a per-user writable dir first,
  because opencode installs a plugin runtime into that directory.

It also keeps the opencode DB on local fs (EOS can't do SQLite WAL) and
disables opencode autoupdate (versions come from CVMFS).

### Model / credentials

No credential is shared in this repo — you pick a provider and (for the
hosted ones) bring your own key. Switch model per-session with
`opencode --model <provider>/<model>`.

| Provider | Model(s) | Key | Notes |
|---|---|---|---|
| `aigw` **(default)** | `aigw/qwen3.8-27b-fp16` (64k context, CERN-hosted, free); `aigw/gpt-5.6-{sol,terra,luna}-preview` and `aigw/gpt-6.1-sol-preview`, `aigw/gpt-6-{sol,luna}-preview` (OpenAI via the gateway, 922k context, metered); `aigw/glm-5.3-flash-int4`, `aigw/qwen3.8-flash-next-int4` (CERN-hosted, free; fine on docs questions, not yet tested on runs that execute Combine); also `aigw/gpt-oss-20b`, `aigw/hf-qwen3-32b-awq` (cannot drive the agent) | `AIGW_API_KEY` | CERN AI Gateway. Per-user key for the `cms-combine-agent` team — join the e-group first (see above); data stays in CERN's governed gateway. The default model reads images (plots, screenshots). |
| `litellm` *(legacy)* | `litellm/gpt-5.5`, `litellm/gpt-4.1`, … | `LITELLM_API_KEY` | The old CERN LiteLLM gateway — **decommissioned**. Config left in place for now; expect requests to fail. |
| `anthropic` | `anthropic/claude-sonnet-5`, `anthropic/claude-opus-4-8` | `ANTHROPIC_API_KEY` | Public Anthropic API, your own key. |
| `nrp` | `nrp/qwen3`, `nrp/qwen3-small`, `nrp/kimi` | `NRP_API_KEY` | Free-for-researchers GPU gateway (National Research Platform / Nautilus). Get a token at the NRP LLM token page. Good open-model option without a CERN key. |
| `cern-vm` | `cern-vm/qwen2.5-coder:7b` | none | **Self-hosted** Ollama on `Combine-bot.cern.ch`. No key at all — but see the warning below. |

**Vision on aigw:** the default `aigw/qwen3.8-27b-fp16`, the three
`gpt-5.6-*-preview` models, the GPT-6 previews, `glm-5.3-flash-int4` and
`qwen3.8-flash-next-int4` read images. `gpt-oss-20b` and `hf-qwen3-32b-awq`
are text-only and declared so in the config, so opencode won't send them
images.

**The `gpt-5.6-*-preview` models are metered**, unlike the CERN-hosted ones:
Sol $5/M input, Terra $2.50/M, Luna $1/M (output 6x input; cached input is far
cheaper). They are the same capability at three price points — 922k context,
tool calls, vision, reasoning — so try Luna first. Access is per team on the
gateway, so your key may not see them. They are reasoning models and reject any
explicit `temperature`, hence `"temperature": false` in the config. The
GPT-6 previews (`gpt-6.1-sol`, `gpt-6-sol`, `gpt-6-luna`) are metered and
behave the same way; the gateway does not publish their prices.

**⚠️ The `cern-vm` self-hosted model is *very* slow.** It runs on a
CPU-only VM (no GPU), so a small 7B model generates only a few tokens
per second. Since the assistant is agentic — several model calls per
question (think → call tool → read result → answer) — a single question
can take from tens of seconds to minutes. It needs no key and keeps
data on the VM, which makes it a legitimate zero-credential fallback,
but it is not a pleasant primary. For responsive use, prefer `aigw`
(CERN) or `nrp` (if you can get a token). Also note it's reachable only from the
CERN network (lxplus/SWAN, or VPN).

## Running Combine — the two execution paths

The skill (`config/skills/combine/SKILL.md`) routes execution to the
first available of two paths. It decides by checking `command -v
combine`: on `PATH` → shell; otherwise → the remote server.

### 1. Your shell (preferred when you have Combine)

If you source your Combine environment **before** launching the agent,
the agent runs Combine directly through its built-in shell tool — both
Claude Code and opencode inherit the launching shell's environment:

```bash
cd /path/to/CMSSW_14_1_0_pre4/src && cmsenv   # combine, text2workspace.py, … on PATH
cd /your/analysis                             # your real datacards live here
claude        # or: source .../combine-assistant/latest/bin/setup.sh && opencode
```

This runs in your actual working directory against your real files —
no upload, no size cap, no server process, and outputs persist where
Combine writes them. To keep it friction-free while still gating
arbitrary shell, `config/opencode.json` allow-lists the Combine
executables in `permission.bash` (`combine`, `text2workspace.py`,
`combineCards.py`). `combineTool.py` is intentionally **not**
auto-allowed — it can submit batch jobs (condor/crab) — so those calls
still prompt. Read-only text tools (`cat`, `head`, `tail`, `grep`, `rg`,
`wc`, `sort`, `uniq`, `cut`, `tr`, `diff`, `pwd`, `file`, `stat`, `du`,
`find`, `sed -n`) are allowed too, so the agent can search a large tool
output that the client saved to disk. The flags of these tools that execute
or modify things are sent back to ask by later rules (opencode applies the
last matching rule): `rg --pre`; for `find`, `-exec`, `-execdir`, `-ok`,
`-okdir`, `-delete`, `-fprint`, `-fprint0`, `-fprintf` and `-fls`; and
`sed -i`. `xargs` and `awk` still prompt. A `sed` script can itself write a
file (`w`) or run a command (`e`); a glob cannot see inside the script, so
those are not caught.

### 2. `combine-run-remote` — the zero-requirement fallback

If Combine is *not* on your `PATH`, the agent uses the execution server
on CERN PaaS. Always reachable from the CERN network, it ships Combine
itself and runs each command in an isolated, throwaway sandbox, so the
agent uploads the datacard (and any shape files) with the request.
Inputs are size-capped and timeouts are shorter — for large datacards
or long fits, source a local Combine and use the shell instead.

> **Note.** A container-backed *local* execution server
> (`combine-run-local`, running Combine inside the official CMS
> apptainer image on lxplus) was shipped in v0.3.x but **removed** in
> v0.4.0: it was redundant with these two paths and caused the model to
> misroute — calling the sandboxed server when Combine was already on
> `PATH`, then failing to find the user's files. The wrapper script and
> its `deploy_combine-run-mcp.sh` deployer were deleted; both are
> recoverable from git history (tag `v0.3.3`) if the niche — a big local
> job on lxplus without your own Combine — is ever worth reviving.

## Releasing a new version

Two version numbers must stay in lockstep: the **`VERSION` file** (used
by `cvmfs-deploy.sh` to name the published directory and to point
`latest` at) and the **git tag** (what the CVMFS deploy driver clones).
If they disagree, the deploy publishes the new content under the *old*
directory name — silently overwriting a version users may have pinned.

Checklist, in this order:

1. **Bump `VERSION` first**, then commit:

   ```bash
   echo "0.3.0" > VERSION
   git add VERSION && git commit -m "Bump version to 0.3.0"
   ```

2. **Tag that commit** with the matching name (`v` + `VERSION`) and
   push branch and tag:

   ```bash
   git tag -a v0.3.0 -m "combine-assistant v0.3.0"
   git push origin master
   git push origin v0.3.0
   ```

3. **Update the pinned default** in the CVMFS deploy repo
   (`cms-griddata.cern.ch-cat-sw/deploy_combine-assistant.sh`,
   `COMBINE_ASSISTANT_TAG:-v0.3.0`) and commit there — the script in
   git is the record of what is deployed. Its
   `COMBINE_ASSISTANT_TAG=... ` env override is for one-off tests
   only.

Sanity check before pushing the tag: run
`./script/cvmfs-deploy.sh --stage-only` and confirm the directory under
`dist/cvmfs-stage/` is named after the **new** version — that catches a
forgotten `VERSION` bump before it reaches CVMFS.

## Deploying to CVMFS

`config/` is designed to ship read-only on CVMFS. It deploys to the CMS
CAT software area, so users just:

```bash
source /cvmfs/cms-griddata.cern.ch/cat/sw/combine-assistant/latest/bin/setup.sh
export AIGW_API_KEY=<key>
opencode
```

Publishing is two phases:

```bash
# Phase 1 — stage locally (anywhere). Produces dist/cvmfs-stage/<VERSION>/.
./script/cvmfs-deploy.sh --stage-only

# (optional) test the staged tree before publishing:
source dist/cvmfs-stage/latest/bin/setup.sh

# Phase 2 — publish (on a machine with cvmfs_server + write access).
# Defaults to /cvmfs/cms-griddata.cern.ch/cat/sw/combine-assistant
# on repo cms-griddata.cern.ch:
./script/cvmfs-deploy.sh --publish
```

The publish uses `cvmfs_rsync` when available and is **add-only** (no
`--delete`), so previously published versions that users may have
pinned are never removed — a new release just adds its `<VERSION>/`
tree and repoints `latest`. `.claude/`, `.mcp.json`, and the root
`AGENTS.md` symlink (Claude-Code-only) are excluded from the published
tree.

Note that the opencode **binary** is not shipped here — `setup.sh`
borrows the combagent binary from
`/cvmfs/cms-griddata.cern.ch/cat/sw/combagent/...` (our rebranded
opencode build), so users need `cms.cern.ch` and `cms-griddata.cern.ch`
mounted (both are on lxplus/SWAN).

## License

[MIT](LICENSE)
