# Public routing

## Fallback route (`public_routes`)

```php
// config/filamentcraft.php
'public_routes' => true,
```

This registers `sitemap.xml`, `robots.txt`, `llms.txt` and a `Route::fallback` named `filamentcraft.public`. Host routes always win, so remove `Route::get('/', …)`. A request resolves to a site in this order:

1. a **live** site whose `domain` equals the host,
2. a live site whose `subdomain` sits under `filamentcraft.domain.primary` (APP_URL host by default),
3. a host that matches a non-live site returns **404** (fail-closed),
4. otherwise tenancy resolution, then the first live site.

Then the path resolves: `''` is the homepage, then an exact published page slug (nested slugs allowed), then a localized slug (see below), then dynamic templates, then redirects. Redirects only fire when nothing else matched.

On a multi-language site a page can have a slug per language (`filamentcraft_template_slugs`, written with `app(FilamentCraft\Routing\LocalizedSlugs::class)->sync($page, ['de' => 'ueber-uns'])`). The page is served on the slug of the visitor's language; its other slugs redirect there (`301` when the URL picks the language, `302` when only the session does). `$page->slugFor('de')` and `$page->publicUrlFor('de')` give the localized slug and URL.

Domains and subdomains are unique per site and normalised on save. A tenant's custom domain needs DNS pointed at the app and a certificate; FilamentCraft only matches the host.

## Tenant paths

```php
Route::filamentCraftTenant(Workspace::class);   // GET /{tenantSlug}/{path?}, name filamentcraft.tenant.public
```

Named arguments: `tenantParameter`, `tenantSlugColumn`, `pathParameter`, `name`, `tenantPattern` (default excludes only `admin`), `sitemap`. Mounted at the root it swallows `/login` and other root paths: mount it under a prefix or narrow `tenantPattern`. Details in [host-matching-and-urls.md](host-matching-and-urls.md).

For a custom URL shape, bind the site in your own middleware (`app()->instance(Site::class, $site)`) and call the controller. Do not stack it with `filamentcraft.site` / `filamentcraft.tenant`: they re-bind `Site` and overwrite yours.

```php
Route::middleware(['web', ResolveShopSite::class])
    ->get('/shop/{tenant}/{path?}', fn (Request $request, string $tenant, ?string $path = null) => app(PublicSiteController::class)->show($request, $path ?? ''))
    ->where('path', '.*');
```

Pass `''`, not `null`, for the homepage. A locale-prefixed route passes the locale it matched as the third argument, `show($request, $path, $locale)`, so localized slugs are served and the other slugs redirect inside the prefix.

## Telling FilamentCraft your URLs

Editor "view live" links, sitemaps, canonicals and hreflang all ask the plugin for a page's URL:

```php
->publicUrlsViaNamedRoute('filamentcraft.tenant.public', tenantParameter: 'tenantSlug')
->publicUrlUsing(fn (Template $template): ?string => route('page.show', $template->slug))   // null falls through
->localeUrlsUsing(fn (Site $site, string $locale, bool $isDefault): ?string => $isDefault ? url('/') : url("/{$locale}"))
```

A `localeUrlsUsing()` closure that rebuilds the current path wraps it in `FilamentCraft::localizedPath($site, $path, $locale)` so each language gets its own slug.

## Redirects

`FilamentCraft\Models\Redirect` (`site_id`, `from_path` **without** a leading slash, `to_path` with a leading `/` or an absolute URL, `status` `RedirectStatus::Permanent`/`Temporary`). They're created when an editor renames a page slug, on import, or in code:

```php
use FilamentCraft\Enums\RedirectStatus;
use FilamentCraft\Models\Redirect;

Redirect::query()->updateOrCreate(
    ['site_id' => $site->getKey(), 'from_path' => 'old/about.html'],
    ['to_path' => '/about', 'status' => RedirectStatus::Permanent],
);
```

In a tenant path mount a root-relative `to_path` is prefixed with the mount. Matching is exact and case-sensitive against the request path without the query string. The query string is carried over.

## SEO pieces

- Per page: `FilamentCraft\Seo\TemplateSeo::write($template, 'en', ['title' => …, 'description' => …, 'og_image' => …, 'canonical' => …, 'indexable' => true])`. `seo_json` isn't mass-assignable.
- Site-wide defaults: `FilamentCraft\Seo\SiteSeoSettings::write($site, ['title_suffix' => true, 'description' => …, 'og_image' => …, 'org_logo' => …, 'social' => [...], 'indexing' => true])`. It merges top-level keys only (`array_replace`), so write the whole `social` map or you drop the other profile URLs.
- Extra sitemap URLs: `SitemapBuilder::appendUsing(fn (Site $site): iterable => [['loc' => …, 'lastmod' => …]])`.
