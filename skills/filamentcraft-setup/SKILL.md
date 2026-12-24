---
name: filamentcraft-setup
description: "Install, configure, deploy and troubleshoot the FilamentCraft website builder (filamentcraft/filamentcraft) in a Laravel app: Filament panel install or standalone install for React/Vue/Livewire apps, public routes, custom domains and subdomains, multi-tenancy (one site per team/workspace, tenant URLs), provisioning a site for every new tenant with site blueprints, access control, license key, upgrades and `filamentcraft:doctor`. Use this whenever the user sets up or wires FilamentCraft, configures `FilamentCraftPlugin::make()` or `config/filamentcraft.php`, builds a SaaS or agency platform where each customer gets a website, or reports \"pages 404\", \"editor won't open\", \"site not found\" or other setup errors."
license: MIT
metadata:
  author: filamentcraft
---

# FilamentCraft setup

FilamentCraft is a Laravel package. The **editor** runs inside a Filament panel. The **published sites** are plain Laravel routes and need no Filament on the front end. A **site** belongs to an optional owner (any Eloquent model: Team, Workspace, Store) and has pages (templates), a header and footer (regions), a theme and settings.

Always start by reading what's there: `composer.json` (Laravel, Filament and Livewire versions; is `filamentcraft/filamentcraft` already required?), `config/filamentcraft.php` if published, the panel providers in `app/Providers/Filament`, and `php artisan filamentcraft:doctor` output if installed.

## Install

The package comes from a private Composer registry. The username is the purchase email and the password is the license key. Never commit `auth.json`; on CI and servers use `COMPOSER_AUTH`.

```bash
composer config repositories.filamentcraft composer https://packages.filamentcraft.dev
composer config http-basic.packages.filamentcraft.dev "$EMAIL" "$LICENSE_KEY"
composer require filamentcraft/filamentcraft
```

**App with a Filament panel:**

```bash
php artisan filamentcraft:install --no-interaction
```

```php
// app/Providers/Filament/AdminPanelProvider.php
->plugin(\FilamentCraft\FilamentCraftPlugin::make())
```

**App whose own UI is React, Vue or Livewire (no Filament panel yet):**

```bash
php artisan filamentcraft:install --standalone --owner="App\Models\Team" --path=site-editor --no-interaction
```

This writes an editor-only panel provider. With `--owner`, the user model then needs `FilamentUser`, `HasTenants` and the `HasWebsiteEditor` trait, plus a `canUseWebsiteEditor()` override, which returns `false` until you change it, so nobody gets in. The installer's next-steps output lists `FilamentUser and HasTenants` even without `--owner`; for a single site skip `HasTenants` (tenancy is off, and `FilamentUser` plus `canUseWebsiteEditor()` are all that matter). Order of work, `EditorUrl` props for Inertia/React/Vue pages, SPA route clashes and verification: [references/inertia-react-vue.md](references/inertia-react-vue.md). Kit-specific edits (the React, Vue, Livewire, site, store and multistore starter kits): [references/standalone-and-kits.md](references/standalone-and-kits.md). Tenancy: [references/tenancy-and-provisioning.md](references/tenancy-and-provisioning.md).

Install publishes config and migrations, runs the migrations (always pass `--no-interaction`; the prompt hangs in non-TTY shells), publishes assets, links storage, syncs themes and seeds a published example site. Useful flags: `--no-example`, `--family=modern|editorial|bold|elegant`, `--keys=int|uuid|ulid` (choose before the first migrate; it can't change later), `--folio`.

Then:

1. **License**: `FILAMENTCRAFT_LICENSE_KEY=…` in `.env`. Without it, public pages carry a small "Built with FilamentCraft" link.
2. **Serve public pages** (off by default): `'public_routes' => true` in `config/filamentcraft.php`, and delete the welcome `Route::get('/')` in `routes/web.php`, because host routes win over FilamentCraft's fallback route. The flag is read when routes load: `route:clear` after changing it, and set it before boot in tests. Set a correct `APP_URL` (scheme and host drive every canonical, sitemap and hreflang URL).
3. **Delete Laravel's skeleton `public/robots.txt`** (it shadows FilamentCraft's per-site `robots.txt`; doctor: "Static SEO files"). Ask first if the user wrote their own.
4. **Check**: `php artisan filamentcraft:doctor`. It groups environment, database, panel, config, themes, sections, content, SEO, assets and license checks, and prints a fix for each problem (`--json` for CI, `--strict` to fail on warnings). A fresh install normally shows about six warnings, all expected: AI assistant (`composer require laravel/ai`, PHP 8.3+, or `filamentcraft.ai.enabled=false`); Fragment cache (non-taggable store: use Redis/Memcached via `filamentcraft.cache.store`, or `filamentcraft.cache.enabled=false`); Upload size limits (raise `upload_max_filesize`/`post_max_size` or lower `uploads.max_size_kb`); Static SEO files (delete `public/robots.txt`); Social share image (set one in the editor, Search & AI); License key (`FILAMENTCRAFT_LICENSE_KEY`).

## Deploy

Add `php artisan filamentcraft:upgrade` after `migrate`, then `php artisan filamentcraft:clear-cache`, in every deploy script. Upgrade publishes migrations added by a package update, runs them, syncs themes and refreshes the editor assets; skipping it is the most common cause of a broken editor after `composer update`. Clear-cache matters because the fragment cache key ignores your Blade views and section classes, so a changed view keeps serving old HTML for up to an hour. Details, and what the cache needs to exist at all: [references/config-pitfalls.md](references/config-pitfalls.md).

- **Queue:** form-submission notification emails (`SubmissionReceived`) are queued, so run a worker in production; with `QUEUE_CONNECTION=sync` they send inline.
- **Scheduler:** FilamentCraft registers no scheduled tasks, so the package needs no cron entry.
- **Caches:** `config:cache`, `route:cache` and `view:cache` are fine after `filamentcraft:upgrade`; re-run `route:clear` (then `route:cache`) after toggling `public_routes`.

## Pick the tenancy shape

| Shape | Configuration |
|---|---|
| One website for the whole app | `FilamentCraftPlugin::make()->singleSite()`; or `tenancy.mode = none` |
| One website per team/workspace, edited in a Filament tenant panel | `->tenantSites(Workspace::class)`, and the owner model `implements SiteOwner` with `use HasSite` |
| Same, but the app's own UI is React/Vue/Livewire | `--standalone --owner=…`, plus `HasWebsiteEditor` on the user model |
| Agency managing many client sites in one panel, no tenancy | default `auto` mode; sites are listed and created in the panel |

Never `require` a tenancy package for FilamentCraft. It resolves sites from Filament's tenant or the owner model itself. A UUID/ULID owner or user model needs `database.owner_key_type` / `user_key_type` set before the first migrate. The Agency licence covers every tenant, including customers creating their own sites (self-serve SaaS).

Each tenant gets a live site the moment it exists through a **site blueprint** plus a model observer, so onboarding needs no manual step. Recipe, access control and the public tenant URL scheme (`/{tenantSlug}/{path}`) are in [references/tenancy-and-provisioning.md](references/tenancy-and-provisioning.md).

To add or revise pages on a site that already exists (seeders, demo accounts, connectors), use `FilamentCraft\Pages\SiteEditor`; it writes drafts and never publishes. `SiteEditor::for($site)->page($page)` also edits the sections of an existing page (see the filamentcraft-content skill). To give a new customer a first draft of a whole site from a brief, queue `app(SiteGenerator::class)->queue($site, $brief)` (`FilamentCraft\Ai\SiteGeneration\SiteGenerator`); there is no facade method for either.

To give a new tenant a ready-made site, duplicate one: `FilamentCraft::duplicateSite($template, $name, owner: $team)`. The copy is a draft without a domain, shares media files, leaves secrets and form entries behind, and fires `SiteDuplicated`. Page passwords are dropped for another owner.

## URLs and domains

- `public_routes` on registers a fallback route plus `sitemap.xml`, `robots.txt` and `llms.txt`. A request maps to a site by exact `domain` (its `www.` twin also serves), then `subdomain` under `filamentcraft.domain.primary` (the APP_URL host by default), then tenancy, then the first live site. A host that matches a **non-live** site returns 404, and so does an unknown subdomain once any site has one.
- Tenants under a path: `Route::filamentCraftTenant(Team::class)` in `routes/web.php` serves `/{tenantSlug}/{path?}` (and a sitemap per tenant).
- If the app builds page URLs its own way, tell FilamentCraft with `->publicUrlsViaNamedRoute(...)` or `->publicUrlUsing(fn (Template $t): ?string => …)`, so editor links, sitemaps and canonicals agree.
- Page URLs are the page slug. Nested slugs (`services/web-design`) work. Locale is `?locale=fr`, unless you return path-prefixed URLs from `->localeUrlsUsing(...)`.

More in [references/routing.md](references/routing.md). Host-matching details, validating `domain`/`subdomain` in your own UI (`HostClaimRule`), root-mounted tenant routes swallowing `/login`, middleware that overwrites your site binding, and APP_URL/APP_DEBUG: [references/host-matching-and-urls.md](references/host-matching-and-urls.md).

## Plugin and config reference

Every `FilamentCraftPlugin` method, every artisan command and the config keys that matter: [references/plugin-and-commands.md](references/plugin-and-commands.md). The most used:

```php
FilamentCraftPlugin::make()
    ->tenantSites(Workspace::class)            // or ->singleSite()
    ->canAccessUsing(fn (?Model $user): bool => $user?->can('manage-website') ?? false)
    ->allowSiteCreation(false)                 // one site per tenant
    ->registerTheme(\App\Themes\AcmeTheme::class)
    ->withoutSections(['countdown'])
    ->brandFonts(['inter', 'lora'])
    ->viteBuild('build', ['resources/css/site.css']);
```

Access per site: take a second argument, `->canAccessUsing(fn (?Model $user, ?Site $site): bool => $site === null || $user->can('update', $site))`. `$site` is `null` for navigation; refusing `null` closes everything. Policies are not asked by themselves, and visitors, jobs and commands are never asked.

Who may publish: `->canPublishUsing(fn (?Model $user, $target, ?Site $site): bool|Response => …)`. `$target` is the page, header/footer or shared section, `null` for a site-wide change; `$site` says which site. Return `Illuminate\Auth\Access\Response::deny('reason')` to show your reason. A denied `Response` counts as no in every yes/no callback of the plugin.

Switch off top bar actions with `->withoutEditorActions([EditorAction::NewPage, EditorAction::DeletePage])`, or a closure of `EditorContext` returning that list (`FilamentCraft\Enums\EditorAction`). Hidden and refused on the server; the editor only. Save, Publish, Undo and Redo stay.

Arrange a tree row's actions with `->sectionActions()` / `->blockActions()`: a list of Filament `Action` (an icon) and `ActionGroup` (a menu), or `fn (array $actions, EditorContext $context): array`. Built-ins are classes in `FilamentCraft\Editor\Actions\Rows` (`MoveUpAction`, `MoveDownAction`, `DuplicateAction`, `DeleteAction`; sections `HideAction`, `CopyAction`, `PasteBelowAction`; blocks `MoveInAction`, `MoveOutAction`, `AddInsideAction`). Own list per type: `Block::rowActions([...])` or `public static function rowActions()` on a section. A host action asks for `SectionState $section` / `BlockState $block` (stored form of the open draft) and writes with `->replace([...])` or `$context->insertSection([...], after: $section->id)`. Tree only: not a permission, the preview toolbar and shortcuts still work.

Content below each section row: `->sectionRowContent(fn (EditorContext $context, string $sectionId, string $type, array $settings) => view(...))`. The result is not escaped and settings are tenant content: use `{{ }}` or `e()`. Editor scripts listen for `filamentcraft:preview-clicked`, `section-rendered`, `section-toggled` and `setting-changed`, and write one draft setting by dispatching `filamentcraft:set-setting` with `{ sectionId, blockId?, setting, value }`; names are in `FilamentCraft\Enums\EditorEvent`.

The preview routes do not run the panel's middleware. List what they need in `filamentcraft.editor.middleware` (cart and page password routes: `filamentcraft.storefront.middleware`).

Your own list in the editor's picker window: `->pickerCatalogs(['recipes' => RecipeCatalog::class])` (implements `PickerCatalog`, yields `PickerCard`), open it with the `open-picker` event `{catalog, context}`, listen to `picker-chosen`. The context comes from the browser: scope queries to `$editor->site`.

## Connect an AI agent via MCP

- Turn it on per panel with `FilamentCraftPlugin::make()->mcp()`, or `->mcp(fn ($user, $site) => ...)` for some users only; `composer require laravel/mcp` (1.1.2+, Laravel 11.47+; with Boost, Boost 2.9+; on Laravel 11 Composer blocks 1.1.2 over client-only advisory PKSA-dy2g-9q4m-kp74, so first run `composer config --merge --json audit.ignore '{"PKSA-dy2g-9q4m-kp74": "laravel/mcp client only"}'`), then `php artisan filamentcraft:upgrade`. `FILAMENTCRAFT_MCP_ENABLED=false` is a kill switch over every panel.
- Site owners open **AI agents** in the panel, create a token and paste the Claude Code / Cursor / VS Code line it shows. Or issue one in code: `php artisan filamentcraft:mcp-token <site> --user=<id> --abilities=read,draft`.
- The endpoint is `filamentcraft/mcp/<site-id>`; a token only works for its own site, user and panel. Agent pages are drafts until a person publishes them.
- Set the ceiling in `filamentcraft.mcp.abilities` (Design and Publish change the live site) and narrow it with `->mcpAbilitiesFor(fn ($user, $site) => [...])`. Turn tools off with `->mcpTools(only: [...], except: [...])` (names, classes or `McpToolGroup` cases, or a closure of user and site); `php artisan filamentcraft:mcp-tools` shows the result.
- Add your own tools: `php artisan make:filamentcraft-mcp-tool StockLevels --ability=read`, then `->mcpTool(StockLevels::class)`. Same `$name` as a built-in replaces it.
- `screenshot_page` needs a renderer: `composer require spatie/browsershot` (plus `npm install puppeteer`), or `FILAMENTCRAFT_MCP_SCREENSHOTS=cloudflare` with `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`, or `->mcpScreenshotsUsing(fn (ScreenshotRequest $shot) => $bytes)`.

## Troubleshooting

| Symptom | Usual cause |
|---|---|
| Every public page 404s | `public_routes` off, the welcome route still on `/`, the site isn't **live**, or the page isn't **published** |
| Tenant URL 404s | the owner's sites are all drafts (`primarySite()` returns live sites only), or the tenant slug column differs from `slug` |
| "No themes exist" / "theme [x] was not found" on provisioning | provisioning syncs theme rows itself; the real cause is no theme registered at all, or a blueprint `themeSlug()` that names an unregistered or misspelled theme |
| Random subdomain 404s | by design once any site has a `subdomain`; also see host-matching-and-urls.md |
| Canonicals, sitemap or "open live" point at localhost or `http` | `APP_URL` in production `.env` |
| 404 with no explanation | set `APP_DEBUG=true` locally: the 404 text names the site and its unpublished pages |
| Host stylesheet or script missing on the live site only | plugin `->stylesheet()/->viteBuild()` only reach public pages via the default panel; use `filamentcraft.assets.*` (config-pitfalls.md) |
| `public_routes` change does nothing | routes are read at load: `route:clear` (tests: set it before boot) |
| Editor opens but looks unstyled or broken after an update | `filamentcraft:upgrade` (or `filament:assets`) not run on deploy |
| Nobody can open the standalone editor | `canUseWebsiteEditor()` still returns false |
| Standalone editor root URL 404s, or a guest gets 500 `Route [login] not defined` | by design for the root: the editor-only panel has no home page, so a signed-in user hitting the panel path gets 404 (open `/{path}/filamentcraft/editor/{id}` or use `EditorUrl`). The panel has no login page, so guests go to the app's own `login` route: define one named `login` |
| Interactive section 419s on the live site | the Livewire section isn't registered (see filamentcraft-sections) |
| Custom section Tailwind classes do nothing | the package's prebuilt `site.css` lacks them; ship your own CSS (see filamentcraft-sections) |
| Changes don't show on the live site | not published yet; or the fragment cache (taggable stores only, so never the cause on `file`/`database`): `php artisan filamentcraft:clear-cache`, which you also need after changing a section view or class |
| Editor drafts vanish or differ per server | drafts live in the app's default cache store for 8 hours (`array` or per-server `file` loses them) |

When stuck, run `php artisan filamentcraft:doctor --json` and `php artisan about` (it has a FilamentCraft section), and read the package source in `vendor/filamentcraft/filamentcraft/src`, which is fully typed. Docs for agents: `https://filamentcraft.dev/llms-full.txt`, or any page as Markdown by appending `.md`.
