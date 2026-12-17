# Changelog

## 0.4.0

- Breaking: follows the kernel's glossary code names (byte5ai/idaria#2978). `compat.core` is `>=2.0 <3.0`, so this version installs only on idaria kernel 2.x; a 1.x kernel refuses it. The local copy of the plugin context (`types.ts`) no longer carries `subAgent` / `SubAgentAccessor`; the kernel removed that accessor. No tool, key or behaviour changed.
- Texts use the words of the binding glossary (`docs/terminology.md` in
  `byte5ai/idaria`): administrator, personality, model, kernel, secret. These
  text changes touch prose only (README, comments, the status page, the German
  agent template); no manifest key or tool id changed. The README names the idaria Hub.

## 0.3.0

Product rename to idaria (ADR-0362).

<!-- rebrand-keep:start -->
- Plugin id `@omadia/agent-laravel-cloud` is now `@idaria/agent-laravel-cloud`. Installed instances are carried over by the one-time instance migration.
<!-- rebrand-keep:end -->
- The `User-Agent` sent to the Laravel Cloud API names the new id; it is not stored anywhere.
- No stored state of the plugin carries the old brand (the API token lives in the plugin's vault scope, which follows the id via the instance migration).

## 0.2.0

Migration off the retired plugin kind `agent` (spec 2042 §5.10, ADR-0014).

- `identity.kind` is now `integration` (the plugin owns its Laravel Cloud
  token). Plugin id unchanged.
- Tool names are prefixed with `laravel_cloud_` (`laravel_cloud_list_applications`,
  `laravel_cloud_get_deployment`, ...). They were internal to the sub-agent
  before; as instance-wide tools generic names would collide.
- Tools are registered via `ctx.tools.register` (`registerTools.ts`);
  `activate()` returns `{ close }` instead of a toolkit.
- `skills/laravel-cloud-expert.md` (`prompt_partial`) is gone. Its tool
  knowledge moved into the tool descriptions and `playbook.when_to_use`; the
  persona ships as two inactive `agent_templates` (en, de).
- `llm:` preferences removed (the plugin never called a model).
- Every capability declares `side_effects: "read"`.
- `compat.core` is `>=1.78.0 <2.0`: older kernels cannot load the new kinds or
  `agent_templates`.
- Local `PluginContext` duplicate gained `tools`.
- Added `test/plugin.test.ts`.

## 0.1.1

Previous release (read-only ops copilot, kind `agent`).
