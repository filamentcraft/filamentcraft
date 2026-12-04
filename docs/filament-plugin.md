**[Live demo](https://demo.filamentcraft.dev/launch/admin)** (no signup) · **[Documentation](https://filamentcraft.dev/guide/introduction)** · [Website](https://filamentcraft.dev) · [Pricing](https://filamentcraft.dev/pricing) · [Changelog](https://filamentcraft.dev/changelog)

**FilamentCraft is a Shopify-style visual website builder and page builder for Laravel and Filament v4 and v5.** It turns your Filament panel into a website builder. Your clients and your team build pages from sections, see every change in a live preview, and publish when they are ready, all inside the admin they already use. You keep full control in PHP: custom sections, themes, tenancy, routing, SEO and the data behind every storefront section.

You don't need a separate CMS, a second login or a JavaScript front end to maintain. Published pages are server-rendered Blade, fast by default and built for search engines and AI answer engines.

![FilamentCraft visual website builder for Filament: section tree on the left, live preview of the page in the middle](https://raw.githubusercontent.com/filamentcraft/filamentcraft/main/art/listing/filamentcraft-visual-editor-live-preview.jpg)

### Light and dark editor

The editor has its own light and dark mode, separate from the site you are editing. Every screen below works in both.

![FilamentCraft editor in dark mode with the Hero section settings open on the right](https://raw.githubusercontent.com/filamentcraft/filamentcraft/main/art/listing/filamentcraft-editor-dark-mode.jpg)

## Why FilamentCraft

- **A real visual editor inside Filament.** Section tree, live canvas and settings side by side. Desktop, tablet and phone previews, inline text editing, undo and redo, page history and a Cmd+K command palette.
- **39 built-in sections and 150 ready-made presets** across marketing, content, forms and commerce. The preset picker renders every preset live in your site's own theme.
- **A no-code section builder.** Editors design new section types in the browser from 27 block types and ready-made layouts. No PHP, no deploy.
- **AI that builds the site for you (optional).** Generate a page or a whole site from a short brief, on the queue, as drafts. Translate with AI, with a translation memory per site.
- **Multi-tenant and SaaS ready.** Sites belong to any owner model and each one can answer on its own domain. Provision a site per customer in one call. No tenancy package required.
- **Multi-language with full right-to-left support.** Per-language content, headers and footers, `hreflang`, per-language sitemaps. The editor UI ships in 8 languages.
- **SEO and AI search built in.** JSON-LD, sitemaps, `robots.txt`, `llms.txt`, IndexNow and an AI crawler policy with no setup, plus a search preview and an SEO checklist in the editor.
- **A storefront without a second stack.** Product grids, variants and swatches, cart and checkout that work without JavaScript, reading your own catalog through one small contract.
- **Dynamic pages for your own records.** One designed template serves `/shop/{product}` or `/courses/{course}` for every record, with per-record SEO.
- **Built for developers.** Custom sections in Blade, Livewire, React or Vue, a Draft API, JSON site specs, 17 Laravel events, render hooks and agent skills for AI coding tools.

### Built for production

- **3,494 Pest tests** across 481 test files, plus Playwright tests on Chromium, Firefox and WebKit.
- **PHPStan level 6** with no baseline, plus Pint and Rector in CI.
- **CI matrix:** PHP 8.2, 8.3 and 8.4 x Laravel 11 and 12 x Filament 4 and 5 x Livewire 3 and 4, plus integer, UUID and ULID keys on SQLite and PostgreSQL.
- **Actively developed:** over 130 releases since the first public version in May 2026, about five a week.
- **Never breaks a page.** A failing section is isolated instead of taking the page down, and `filamentcraft:doctor` runs about 35 checks with a fix for each one.

### Who it's for

- **Agencies** shipping client sites on Laravel, who want clients to edit pages safely inside Filament without breaking the design.
- **SaaS products** that let each customer build their own website, landing pages or store.
- **Laravel apps** that need marketing pages, landing pages or a storefront next to the app, without a second stack.

## Requirements

- PHP 8.2+
- Laravel 11, 12 or 13
- Filament 4.x or 5.x
- Livewire 3.x or 4.x

One codebase supports both Filament 4 (with Livewire 3) and Filament 5 (with Livewire 4). Composer picks the pair your app already has.

The optional AI assistant needs `laravel/ai`, which requires PHP 8.3 and Laravel 12 or newer.

## Installation

FilamentCraft installs from a private Composer registry. Your username is the email you bought with, and your password is your license key. Which registry you use depends on where you bought the license.

**Bought through the Filament plugin directory:**

```bash
composer config repositories.filamentcraft composer https://hocein.privato.pub/composer
composer config --auth http-basic.hocein.privato.pub "you@email.com" "your-license-key"
```

**Bought at filamentcraft.dev:**

```bash
composer config repositories.filamentcraft composer https://packages.filamentcraft.dev
composer config --auth http-basic.packages.filamentcraft.dev "you@email.com" "your-license-key"
```

Both commands write your credentials to `auth.json`. Add that file to `.gitignore`.

Then require the package and run the installer:

```bash
composer require filamentcraft/filamentcraft
php artisan filamentcraft:install
```

The installer publishes the config, migrations and editor assets, asks to run the migrations, links `storage`, and seeds a published example site (a header, a footer and a home page) so you land on a working page.

| Flag | Effect |
|---|---|
| `--family=` | Style of the example site: `modern` (default), `editorial`, `bold` or `elegant` |
| `--no-example` | Start with no example site |
| `--keys=` | Primary key type for the package tables: `int` (default), `uuid` or `ulid` |
| `--standalone` | For apps whose own UI is Inertia, React, Vue, Svelte or Livewire: adds an editor-only panel, so your users never see a Filament screen |

Running the installer again is safe: it skips the example site when a site already exists.

Add your license key to `.env`:

```dotenv
FILAMENTCRAFT_LICENSE_KEY=your-license-key
```

## Quick start

Register the plugin on the panel that should host the editor:

```php
use Filament\Panel;
use FilamentCraft\FilamentCraftPlugin;

public function panel(Panel $panel): Panel
{
    return $panel
        ->id('admin')
        ->plugin(FilamentCraftPlugin::make());
}
```

The sidebar now has a **Website builder** item. Open it, click a section to edit it or **Add section** for a new one. **Save** stores a draft and **Publish** makes it live.

Check the setup at any time:

```bash
php artisan filamentcraft:doctor
```

It runs about 35 checks (migrations, themes, sites, published assets, panel wiring, duplicate SEO descriptions and more) and prints the fix under anything that fails. Add `--strict` in CI to fail the build on warnings, or `--json` for machine-readable output.

To serve published pages on your front end, turn on the public routes and remove the default `Route::get('/', ...)` welcome route from `routes/web.php`:

```php
// config/filamentcraft.php
'public_routes' => true,
```

### Upgrading

`composer update` only replaces `vendor/`. After every update, run:

```bash
php artisan filamentcraft:upgrade
```

It publishes migrations added since your install, runs them, re-syncs the built-in themes and refreshes the editor assets. Add it to your deploy script after `php artisan migrate`.

### Tailwind

FilamentCraft ships compiled CSS, so the editor and built-in sections work right after install. If your own sections use Tailwind classes, add their paths to your Filament custom theme with `@source`:

```css
@source '../../../../vendor/filamentcraft/filamentcraft/resources/views/**/*.blade.php';
@source '../../../../vendor/filamentcraft/filamentcraft/src/**/*.php';
@source '../../../../app/Sections/**/*.php';
@source '../../../../resources/views/sections/**/*.blade.php';
```

## The editor

- Section tree on the left, live iframe canvas in the middle, settings on the right. On wide screens the editor opens as two panels.
- Desktop, tablet and phone previews.
- Changes refresh only the section you edit, straight from the draft, with no page reload.
- Type text directly on the canvas, edit blocks in place, and use the hover toolbar on any section, including Ask AI.
- Undo and redo (50 steps by default), page history in the editor rail, and optional autosave per user.
- **Cmd+K command palette** that searches every editor action, plus keyboard shortcuts: Cmd+S saves, Cmd+Shift+P publishes, `/` adds a section and `?` lists them all.
- Create, duplicate and delete pages without leaving the editor. Reassigning the homepage is safe.
- **Schedule sections** with **Show from** and **Show until** dates, let a campaign section replace an everyday one while its window is open, and preview the page as it will look on the start date.
- Light and dark editor chrome, independent of the site you are editing.
- An **Exit** button takes people back to the page they opened the editor from.

![FilamentCraft live preview on a tablet frame inside the Filament panel](https://filamentcraft.dev/images/live-preview-devices.png)

![FilamentCraft phone preview: the same page rendered at mobile width with a responsive layout](https://raw.githubusercontent.com/filamentcraft/filamentcraft/main/art/listing/filamentcraft-mobile-preview.jpg)

## Built-in sections

FilamentCraft registers 39 built-in section types with 150 presets between them:

- **Site regions:** Header, Footer, Banner (announcement bar)
- **Marketing:** Hero, Logo cloud, Marquee, Features, Steps, Bento grid, Image with text, Feature showcase, Scroll showcase, Sticky scroll reveal, Stats, Testimonials, Pricing, FAQ, Call to action, Comparison, Countdown
- **Content:** Rich text, Team, Gallery, Timeline, Video, Articles, Portfolio, Tabs, Locations
- **Forms:** Contact form, Form, Newsletter
- **Commerce:** Store hero, Category grid, Product carousel, Product listing, Product page, Cart, Checkout

![The Add a section catalog in dark mode, with search, Create your own and live section thumbnails](https://filamentcraft.dev/images/section-catalog-dark.png)

A few things the sections do for you:

- **One-click presets,** each rendered as a live thumbnail with your site's theme, fonts and catalog.
- **Look variants** on each section: card style, image frame, arrangement, corners and button weight.
- **Hero:** becomes a slideshow when you add two or more slides (autoplay, pause button, reduced-motion safe), and takes a background video from YouTube, Vimeo or an MP4 file, with a poster image on phones.
- **Motion effects in pure CSS:** aurora, spotlight, meteors and other hero backgrounds, moving and glowing buttons, word reveals and rotating words. No JavaScript, and they respect reduced motion and right-to-left layouts.
- **Locations** draws a real map with no API key and no third-party script.
- **Video** loads a lightweight placeholder first, so embeds don't slow the page.
- **Header:** solid or glass sticky header, dropdowns, a keyboard-accessible mega menu, category menus up to 5 levels and a phone bottom bar.
- **Accessible by design:** tabs, carousels and menus follow the WAI-ARIA patterns, and every image takes alt text per language.

**Shared sections:** save any section as shared, place it on many pages and regions, and edit it once to update it everywhere.

Curate what editors can add:

```php
FilamentCraftPlugin::make()
    ->allowSections(['hero', 'features', 'cta'])
    ->withoutSections(['pricing']);
```

`->withBuiltinSections(false)` removes the built-ins entirely, and `->hidePresets()` hides presets you don't want. Existing pages keep rendering either way.

## No-code section builder

Editors can design their own section types in the browser, without PHP. They compose a section from 27 block types (typography, actions, media, data, layout and advanced) and ready-made layouts, save it, and it appears in the **Add section** catalog with the same settings panel and live preview as the built-ins. Definitions are scoped per site.

![The section builder: layouts and blocks on the left, the canvas in the middle, block settings on the right](https://filamentcraft.dev/images/section-builder-canvas.png)

Responsive behavior is designed in the builder itself: switch the canvas to phone width and adjust the layout for small screens before you save.

![Designing the phone layout of a custom section in the no-code section builder, dark mode](https://filamentcraft.dev/images/section-builder-mobile-dark.png)

Custom HTML, scripts and site-wide CSS stay off until you allow them, globally or per site:

```php
use FilamentCraft\Models\Site;

FilamentCraftPlugin::make()->allowCustomCode(
    html: true,
    scripts: false,
    siteCss: fn (?Site $site): bool => $site?->plan === 'pro',
);
```

## Themes, color schemes and brand kits

- **Theme presets:** Modern, Editorial, Bold and Elegant. Each one is a full site look: colors, fonts and buttons, plus its own pages, header and footer. Editors preview a preset on their own site, apply the full theme or the style only, and restore any of the last 10 designs. Register your own presets next to them or replace them.
- **Color schemes:** 14 built-in schemes with 22 semantic tokens each, all editable per site. Shade ramps are generated in OkLch.
- **Visitor dark mode:** a dark-mode toggle for your visitors that re-themes the page in pure CSS, with no flash on load.
- **Fonts:** the full Bunny Fonts catalog (about 1,900 families) in every font picker, plus custom fonts uploaded right from the editor. Set `FILAMENTCRAFT_FONTS_SELF_HOST=true` to serve fonts from your own disk.
- **Gradients and spacing:** gradient fields with an angle dial and theme-aware color stops, and spacing controls on every section.
- **Brand kit:** lock a panel to a client's fonts and color palette so editors cannot wander off-brand.
- **Custom themes:** one PHP class declares the settings panel editors see, and every value becomes a CSS variable.

![FilamentCraft theme presets: Modern, Editorial, Bold and Elegant, each a full site look](https://raw.githubusercontent.com/filamentcraft/filamentcraft/main/art/listing/filamentcraft-theme-presets.jpg)

![Editing a color scheme in the FilamentCraft editor, dark mode](https://filamentcraft.dev/images/color-scheme-editor-dark.png)

```bash
php artisan make:filamentcraft-theme Acme
php artisan make:filamentcraft-theme-preset
```

`make:filamentcraft-theme-preset` can also export a finished site as a new preset, and `filamentcraft:presets --strict` validates presets in CI.

## Languages and right-to-left

Each page is authored once per language, and every language is its own content slice, so one language can have different sections and copy from another. Headers, footers and announcement bars are per language too.

- The language switcher shows which languages still need translating, copies content from another language, and translates with AI. AI translation keeps a translation memory per site and never breaks placeholders or HTML.
- Right-to-left languages flip the whole canvas and the published page.
- `hreflang` tags and per-language sitemap entries are added for you.
- Locale URLs use a query parameter or a path prefix, or your own resolver through `localeUrlsUsing()`.
- The editor UI ships in English, Arabic, German, Spanish, French, Japanese, Dutch and Portuguese.

![A FilamentCraft page in Arabic: the whole canvas flips to right-to-left](https://raw.githubusercontent.com/filamentcraft/filamentcraft/main/art/listing/filamentcraft-editor-arabic-rtl.jpg)

![The editor language switcher with English, French and Arabic, the Arabic entry tagged RTL, dark mode](https://filamentcraft.dev/images/locale-menu-dark.png)

## Media library

Each site has its own image library. Pick from it in any image field or manage it from the **Media gallery** tab: search, import several files, edit alt text, select in bulk, and delete with a warning when an image is still in use. Filament's image editor edits the stored file in place.

Add more tabs to the media picker with your own image sources through the `ImageSource` contract. An Unsplash source is included; set `FILAMENTCRAFT_UNSPLASH_ACCESS_KEY` and register it:

```php
use FilamentCraft\Media\Sources\UnsplashImageSource;

FilamentCraftPlugin::make()
    ->imageSources([UnsplashImageSource::class]);
```

![The FilamentCraft media library tab in the editor rail, dark mode](https://filamentcraft.dev/images/media-library-gallery-dark.png)

## Menus and links

- Header menus with links, dropdowns and category menus, and footer link columns.
- Menus can come from your own app through the `MenuSource` contract, read live on every render.
- Show menu items to some visitors only with `menuAudiences()` and `menuItemVisibleUsing()`.
- The link picker searches your pages and your own records (posts, brands, events) through `LinkSource`.
- Links are stored as references: renaming a page updates every link to it, and changing a slug offers a 301 redirect.

## Drafts, revisions and publishing

- **Save** creates a revision. **Publish** promotes it to the live page. **Discard** rolls back to the published version, after asking.
- Two people editing the same page cannot silently overwrite each other.
- Header, footer and announcement bar are site-wide regions, edited once per site and per language.
- Export a whole site as one `.zip` (pages, regions, theme, settings, custom sections, shared sections, fonts, redirects and images) and import it as a new site or over an existing one, from the editor or with `filamentcraft:export` and `filamentcraft:import`. Use it to move a site from staging to production.

### Draft API

Create and edit pages from PHP with the same rules as the editor, then save or publish explicitly:

```php
use FilamentCraft\Pages\SiteEditor;

$draft = SiteEditor::for($site)->page('about');

$id = $draft->addSection(['type' => 'hero', 'settings' => ['heading' => 'Hello']]);
$draft->updateSection($id, ['heading' => 'Hello again']);

$draft->publish(summary: 'Spring refresh', by: $user);
```

You can also build a whole site from a JSON spec, validated against your registered sections: `php artisan filamentcraft:import site.json --dry-run`.

## Multi-tenancy

Sites belong to any owner model (`User`, `Team`, `Workspace`, `Shop`, and so on) through a polymorphic relation. FilamentCraft does not require a tenancy package; it works with stancl/tenancy, spatie/laravel-multitenancy, Filament's own tenancy, or none.

```php
FilamentCraftPlugin::make()
    ->tenantSites(Workspace::class);
```

Each tenant gets its own site with its own theme, pages and content. Here is a second site from the same install:

![A second tenant site, Cascade Coffee, edited in the same FilamentCraft install](https://raw.githubusercontent.com/filamentcraft/filamentcraft/main/art/listing/filamentcraft-multi-tenant-second-site.jpg)

For a single site:

```php
FilamentCraftPlugin::make()
    ->singleSite();
```

- Each site can answer on its own custom domain or subdomain.
- Media, custom fonts, custom sections and form submissions are scoped to their site.
- Give every new customer a ready site from a blueprint, in one transaction.
- `->allowSiteCreation(false)` withholds site creation from a panel, and `->canAccessUsing()` decides who can open the builder.

## Dynamic pages for your own records

Design one template in the editor and let it serve a whole family of URLs, bound to your own models:

```php
use FilamentCraft\Routing\DynamicTemplateDefinition;

FilamentCraftPlugin::make()
    ->dynamicTemplates([
        DynamicTemplateDefinition::make('product.show')
            ->path('shop/{product}')
            ->templateSlug('product')
            ->bind('product', fn (Site $site, string $slug): ?Product => Product::query()
                ->where('slug', $slug)
                ->first()),
    ]);
```

Each record gets its own SEO, sitemap entry and cache. Use **Duplicate as variant** to design alternate templates and pick one per record.

## SEO and AI search

Published pages are server-rendered, and every page gets, with no setup:

- title, meta description, canonical and robots tags
- Open Graph and Twitter card tags
- `hreflang` alternates on multi-language sites
- JSON-LD: `WebPage`, `WebSite`, `Organization`, `BreadcrumbList`, `FAQPage`, `Product` (with brand, SKU, GTIN and sale prices), `BlogPosting`, `LocalBusiness` and `VideoObject` where they apply
- `sitemap.xml` with product images and a sitemap index for many sites, `robots.txt`, `llms.txt`, IndexNow pings and an AI crawler policy

The editor has a search and social settings panel with a live search result preview and an SEO checklist.

![The Search and social panel with a search result preview and an SEO checklist](https://filamentcraft.dev/images/seo-search-tab.png)

## AI assistant (optional)

Install `laravel/ai` and set a provider key:

```bash
composer require laravel/ai
```

```dotenv
GEMINI_API_KEY=...
```

- **Write pages and whole sites** from a short brief, optionally with a reference screenshot. Generated sites go through a design step for palette and theme, so they don't look generated.
- **Edit in plain language:** "add a FAQ about shipping after the features" becomes undoable edits to the draft. Ask AI from any section's toolbar.
- **Generate on the queue** for sign-up flows: `SiteGenerator::queue()` writes every page as a draft and fires progress events you can show to the customer.
- **Stay in control:** nothing is published until you publish it. Gemini is the default provider; Anthropic, OpenAI and other `laravel/ai` providers work too. Set access, models, per-site limits and monthly token budgets from the plugin (`aiAccess()`, `aiModels()`, `aiLimits()`), or turn the assistant off with `->ai(false)`.

![The AI assistant planning five sections for a page](https://filamentcraft.dev/images/ai-plan.png)

## Storefront and e-commerce sections

The commerce sections never touch your Eloquent models. They read products and categories from one contract that you implement and bind:

```php
use App\Shop\ShopStorefront;
use FilamentCraft\Commerce\Contracts\Storefront;

$this->app->singleton(Storefront::class, ShopStorefront::class);
```

![FilamentCraft storefront sections: a store hero, category grid and product carousels in the editor](https://raw.githubusercontent.com/filamentcraft/filamentcraft/main/art/listing/filamentcraft-ecommerce-storefront-editor.jpg)

Your class returns `ProductData` and `CategoryData` value objects and handles `placeOrder()`. You get:

- product grids, carousels and listings with server-side filters (category, tag, brand) and a phone filter sheet
- a product page with options, variants and swatches
- a cart and checkout that work without JavaScript, with prices always resolved on the server
- more than one catalog and catalog collections

To use your own checkout or payment provider, return your own route from `url('checkout')` or hand off through `OrderResult::redirect()`.

Selling the storefront under your own brand? Set `filamentcraft.storefront.prefix` and run `php artisan filamentcraft:storefront-assets` to rename every class, CSS variable, event and asset path from `fc` to your own prefix.

## Forms and submissions

The Contact form, Form and Newsletter sections store every submission in an **Inbox** in your panel, with email alerts, per-site recipients, file uploads to a private disk, a honeypot and a rate limit. The Form section builds forms from 11 field types (text, email, phone, number, date, choices, consent, file upload and more) and ships with contact, booking, quote and return presets.

## Public routing and pages around your own app

With `public_routes` on, FilamentCraft serves published pages through a fallback route, so every route your app defines still wins. Each site resolves by its custom domain or subdomain, and a paused site's domain returns a 404 instead of falling through to another site.

For pages that are your own code (cart, account, search, a lesson player), wrap them in the site's header, footer and theme with one of four entry points:

| Style | Entry point |
|---|---|
| Livewire | `#[Storefront]` attribute on the component |
| Routes | `Route::filamentCraftStorefront(...)` macro |
| Folio | A Blade file in `resources/views/storefront/` |
| Blade | `<x-filamentcraft::layout>` component |

```php
use FilamentCraft\Attributes\Storefront;
use Illuminate\Contracts\View\View;
use Livewire\Component;

#[Storefront]
final class CartPage extends Component
{
    public function render(): View
    {
        return view('livewire.cart');
    }
}
```

**Not a Filament app?** Run `php artisan filamentcraft:install --standalone` in an Inertia, React, Vue or Livewire app. Your users get an editor-only panel and never see a Filament screen. Starter kits for React, Vue and Livewire are included.

## Custom sections in code

Extend `BladeSection` (or `LivewireSection` for interactive sections) and declare settings with FilamentCraft's 21 setting types or raw Filament components. Classes in `app/Sections/` are discovered automatically.

```bash
php artisan make:filamentcraft-section Testimonial
```

```php
namespace App\Sections;

use FilamentCraft\Sections\BladeSection;
use FilamentCraft\Settings\Types\Image;
use FilamentCraft\Settings\Types\Text;
use FilamentCraft\Settings\Types\Textarea;

final class TestimonialSection extends BladeSection
{
    protected static string $view = 'sections.testimonial';

    public static function slug(): string
    {
        return 'testimonial';
    }

    public static function name(): string
    {
        return 'Testimonial';
    }

    public static function category(): string
    {
        return 'Content';
    }

    public static function settings(): array
    {
        return [
            Textarea::make('quote')->label('Quote')->required(),
            Text::make('author')->label('Author')->required(),
            Image::make('avatar')->label('Avatar'),
        ];
    }

    public static function defaults(): array
    {
        return [
            'settings' => [
                'quote' => 'A useful quote about the product.',
                'author' => 'Customer Name',
            ],
            'blocks' => [],
        ];
    }
}
```

```blade
<figure class="px-6 py-12 text-center">
    <blockquote class="text-2xl">{{ $section->settings->get('quote') }}</blockquote>
    <figcaption class="mt-4 text-sm text-gray-500">{{ $section->settings->get('author') }}</figcaption>
</figure>
```

Register a section outside `app/Sections/` with `->registerSection(TestimonialSection::class)` or `->discoverSectionsIn(...)`.

More ways to extend:

- `php artisan filamentcraft:customize-section hero ProductHero` creates a variant of a built-in section, or replaces it app-wide with `--replace`.
- `php artisan make:filamentcraft-island PricingCalculator` creates a section rendered by a React or Vue component, with settings still declared in PHP.
- `php artisan make:filamentcraft-model` swaps any package model for your own subclass.
- 17 Laravel events (page published, form submitted, cart updated, site generated and more), render hooks inside built-in views, and `settingComponentUsing()` to replace the editor field of any setting type.
- 7 agent skills for Claude Code, Cursor, Codex and Copilot install through Laravel Boost (`php artisan boost:install`), including one that migrates an existing website into FilamentCraft.

## Navigation customization

Rename the sidebar group and each navigation item from the plugin:

```php
FilamentCraftPlugin::make()
    ->navigationGroup('Website')
    ->navigationLabel('Site editor')
    ->sitesNavigationLabel('Sites')
    ->templatesNavigationLabel('Pages')
    ->themesNavigationLabel('Themes')
    ->submissionsNavigationLabel('Inbox');
```

Each setter is optional. For other languages, publish the translations with `php artisan vendor:publish --tag=filamentcraft-translations`.

## Artisan commands

| Command | What it does |
|---|---|
| `filamentcraft:install` | Publish config, migrations and assets, migrate and seed an example site |
| `filamentcraft:upgrade` | Publish new migrations, migrate and refresh assets after an update |
| `filamentcraft:doctor` | Check the whole setup and print a fix for each problem |
| `filamentcraft:starter` | Create a published starter site in one of four styles |
| `filamentcraft:export` / `filamentcraft:import` | Move a whole site as a `.zip`, or build one from a JSON spec |
| `filamentcraft:sections` | List every section with its settings, blocks and presets |
| `filamentcraft:customize-section` | Create a variant of a built-in section or replace it |
| `filamentcraft:fonts` | Copy Bunny fonts to your own disk |
| `filamentcraft:clear-cache` | Clear the section and sitemap cache |
| `make:filamentcraft-section`, `-island`, `-theme`, `-theme-preset`, `-blueprint`, `-model` | Scaffold your own sections, themes, presets, blueprints and models |

## Licensing

Licensing never blocks anything. Every feature works without a key and the package never contacts a license server. The only difference is a small "Built with FilamentCraft" link on public pages. Set your key to remove it:

```dotenv
FILAMENTCRAFT_LICENSE_KEY=your-license-key
```

Every plan is the same software with no feature gates. Plans differ in how many production projects they cover and how long you receive new versions. Local and staging environments never count.

| Plan | Price | Production projects | Updates |
|---|---|---|---|
| Single project | $49 | 1 | 12 months |
| Studio | $149 | Up to 5 | 24 months |
| Agency | $399 | Unlimited client projects, including multi-tenant apps you set up for clients | 24 months |
| Platform | $799 | Unlimited, including a self-serve SaaS where your customers create their own sites | Lifetime |

All licenses are one-time payments. When the update window ends, nothing breaks: the last version you downloaded keeps working with no watermark.

## FAQ

**What is FilamentCraft?**
A visual website builder for Laravel that runs inside a Filament panel. Editors build pages from drag-and-drop sections with a live preview, and published pages are server-rendered Blade.

**Which Filament versions does it support?**
Filament 4 and Filament 5 from one codebase, with Livewire 3 or 4, Laravel 11, 12 or 13 and PHP 8.2 or newer.

**Is it a CMS?**
It covers the website side of a CMS: pages, sections, menus, media, languages, SEO and forms. Your own models and data stay in your app, and the page builder reads them through small contracts.

**Can my customers build their own sites, like in a SaaS?**
Yes. Sites belong to any owner model, each one can have its own domain, and you can create a ready site per customer in one call. No tenancy package is required.

**Does it support Arabic and other right-to-left languages?**
Yes. Content is per language, right-to-left languages flip the canvas and the published page, and `hreflang` and per-language sitemaps are added for you.

**Can I build an online store with it?**
Yes. Storefront sections cover product grids, product pages with variants, a cart and a checkout, and they read your own catalog through one `Storefront` contract.

**Do I need a JavaScript front end?**
No. Published pages are Blade rendered on the server. If your app uses Inertia, React, Vue or Livewire, `--standalone` adds an editor-only panel.

**Is AI required?**
No. The AI assistant is optional and off until you install `laravel/ai` and set a provider key.

**Can I try it before buying?**
Yes. The [live demo](https://demo.filamentcraft.dev/launch/admin) opens the editor with no signup.

**How is it licensed?**
One-time payment from $49, with every feature in every plan. See [pricing](https://filamentcraft.dev/pricing).

## Support

- Documentation: [filamentcraft.dev](https://filamentcraft.dev/guide/introduction)
- Live demo: [demo.filamentcraft.dev](https://demo.filamentcraft.dev/launch/admin)
- Email: [hello@filamentcraft.dev](mailto:hello@filamentcraft.dev)
- Run `php artisan filamentcraft:doctor` and include its output when you report a problem.
