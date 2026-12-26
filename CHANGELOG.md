# Changelog

All notable changes to FilamentCraft are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.42.45] — 2026-12-26

Run `php artisan filament:assets` after the update. If you have published `editor/gallery-panel.blade.php`, publish it again.

### Changed

- **Deleting something in use names the places.** For a shared section, the message lists up to five pages, headers or footers, each a link that opens it in the editor. The media library does the same for a picture. A place says when it is only a draft, only an earlier version, or only in some languages.
- **The top bar** is 6 px lower, and the buttons for devices, zoom, inspector and full screen are level.

### Fixed

- **Two saves of a shared section at the same moment** could lose one of them. The second now waits for the first, and texts in different languages are both kept. Headers and footers no longer ask in that case.
- **Leaving the editor with nothing changed** no longer makes the browser ask about unsaved changes.
- **The window for missing sections** labels its list in the language of the editor.
- **PHP 8.6** no longer reports `spl_object_hash()` and a constant called `NAMESPACE`.

## [1.42.44] — 2026-12-25

Run `php artisan filament:assets` after the update. If you have published `editor/section-list.blade.php`, `editor/settings-panel.blade.php` or `editor/topbar/conflict.blade.php`, publish them again.

### Added

- **Add the sections a language is missing.** When the default language has a section this one lacks, the section list offers "Add" and "Not here", and "Add and translate" where AI is on. It lands between the same neighbours, and the rest of the page stays as it is. For pages built separately, choose from a list.
- **Browser events for the look:** `filamentcraft:look-published` and `filamentcraft:look-discarded`, with the names of the settings.

### Changed

- **Whoever may edit can prepare the look.** Changing or discarding the draft of the global settings no longer needs the right to publish. "Publish the look" still does, and so do theme presets and imports.

### Fixed

- **Saving wrote all languages of a page**, so "Overwrite anyway" in one undid somebody else's work in another. Changes in different languages no longer clash, and overwriting replaces only the languages you both changed. Headers, footers and shared sections work the same way.
- **Any change of the global settings copied the theme's own colour schemes into the site**, so later changes of the theme never arrived. Only schemes somebody changed are stored, and the next change clears copies equal to the theme's.
- **The conflict window** names a field the way the settings panel does, in your language.
- **The reason a publish was refused** leaves the screen once something is published, and a new reason replaces the old one.
- **A font of the wrong kind** is refused with a plain sentence, not a list of MIME types.
- **Editing a colour scheme** no longer shows its key above the colours.

## [1.42.43] — 2026-12-25

Run `php artisan filament:assets` after the update. If you have published `editor/settings-panel.blade.php`, publish it again.

### Added

- **Colours, fonts and the other global settings are a draft** until you press "Publish the look". The preview shows it, Undo covers it, the assistant's changes go there too, and publishing a page asks whether the look goes along. The new `SiteDesignPublished` event says what went live.
- **Events before something goes live:** `TemplatePublishing` and `RegionPublishing`. A listener can `refuse()` with a reason the person reads.
- **Rename a section** in the tree. Without a name, the tree shows the first words of the section, or what the optional `summary()` of its class returns.
- **Switch shared sections off** with `sharedSections(false)`.
- **Limit the sections of a page** with `maxSectionsPerPage()` or `sections.max_per_page`.
- **Choose what a shared section may hold** with `sectionsInSharedUsing()`, or `'shared'` in a section's `disabledOn()`. `SharedSections::placedOn()` says where one stands.
- **Discarding a draft is announced:** `TemplateDraftDiscarded`, `RegionDraftDiscarded` and the browser event `filamentcraft:draft-discarded`.
- **Load the latest saved version** from your own code with `filamentcraft:load-latest`.

### Changed

- **Moving between pages and languages no longer asks**, because your changes are kept. Pages with unsaved changes are marked in the list. Leaving the editor offers "Save and leave", "Leave" and "Stay".
- **A language counts as translated only with all sections** of the default language. Otherwise the menu says how many it has.

### Fixed

- **The browser warned about unsaved changes when there were none.**
- **After "Load latest", a field you were typing in kept showing your old words** and saved them again.
- **Switching page or site could change the language** you were working in.
- **The editor went on as usual when somebody had deleted the open page.** It now says so and can keep your text as a new page.
- **An image or video that was too large failed without a word.** The message names the file, its size and the limit, and the other files still arrive.
- **Deleting an image from its tile did not say where it is used.** A file another site still shows is kept.
- **History** shows authors from the panel's own user provider and times in the panel's time zone, and takes in versions saved while it is open.

## [1.42.42] — 2026-12-25

Run `php artisan filamentcraft:upgrade`: this release adds columns for who saved a header draft, for automatic saves and for kept drafts. Until then the editor works as before.

### Added

- **A window when two people changed the same page**, header or shared section. It names who saved, when and what differs, and **Keep both** merges the two field by field. The editor also says when somebody else has saved a newer version (`editor.newer_version_check_ms`).
- **Publishing asks before it sends saved changes of somebody else.**
- **"Draft" or "Live" in the top bar for pages too**, with who saved last and when.
- **Reset a global setting, or a whole group, to the theme's default.** Empty number fields show that default.
- **A theme can list the colours it uses** with `ColorSchemeGroup::tokens()`, in its own words if you like.
- **Choose the font files the editor takes** with `fontFormats()` or `filamentcraft.fonts.formats`.
- **A hint when two colours of a scheme are hard to read together.**

### Changed

- **Discard goes back to the last version saved by hand.** "Go back to the live version" is an action of its own and names whose saved changes leave the page.
- **Auto-save no longer publishes a shared section.** It is off where saving makes the content live at once.
- **Settings refuse values that break their own rules**: a wrong colour, a number out of range or between two steps, an option that is not listed. The field shows why, and the last good value stays. A `Number` checks the step only when you call `step()`.
- **A click on a colour scheme chooses it.** The pencil on the card edits it.
- **The Studio theme's default fonts are now the system sans font.** They were set to a font that did not exist.
- **Sections that cannot be shown say so in plain, translated words.** Details for developers appear in debug mode or with `rendering.show_errors`.

### Fixed

- **Text typed while a save or publish was running was lost.** So were the last words of a rich text when the server answered slowly.
- **Undo brought back the whole page from before another person's save.** It now takes back your own change only.
- **A field two people changed was overwritten without a question**, and so were the colours of two people editing different schemes.
- **Text typed into a section or block that somebody else has deleted is kept**, and you can put it back.
- **Dragging in an old section tree could move another row**, and a second drag right after the first was lost.
- **An overwritten header or footer draft stays in the history.**
- **"Save as shared section" stored one language as the content of all others.**
- **The window for custom fonts deleted fonts somebody had just added.** It also accepted a font without a file, and the settings offered fonts of other sites.
- **The section tree** is drawn once after a move and does far less work per row. It marks unknown blocks and those over the limit at the top of a section with nested blocks.
- **An image hidden by `visibleIf` hides its preview and alt text too.**
- **Section names in the preview** are shown as they are written.

## [1.42.41] — 2026-12-24

### Added

- **Your own row actions get the content of the row.** Ask for `SectionState` or `BlockState` in an action, unsaved changes included, write it back with `replace()`, or add a section with `$context->insertSection()`. All changes of one action are one undo step.
- **Work on the draft a person has open** with `FilamentCraft::openDraft()`, and let the editor show it with the `filamentcraft:reload-draft` event.
- **The built-in row actions are classes** in `FilamentCraft\Editor\Actions\Rows`, so `sectionActions()` and `blockActions()` take a plain list as a table does. A section or block type can have its own list with `rowActions()`.
- **A new block can start with first values for its own settings** through `startsWith(settings: [...])`. They are stored once, so a field emptied later stays empty.
- **Buttons of rich text fields in groups:** `richTextToolbar()` and `RichText::toolbar()` take groups, as Filament does.

### Changed

- **Your own row actions wait for text that is still being saved**, as copying does.

### Fixed

- **A long list of rich text buttons was cut off** in the settings panel. It now wraps.
- **Typing in a rich text of a block, or of a list in a section, took several undo steps.** One visit to the field is one step.
- **Opening the editor with `wire:navigate` logged errors** about the zoom.
- **A section whose `defaults()` names blocks only** could not be opened in the settings panel.

## [1.42.40] — 2026-12-24

### Added

- **Choose the buttons of the formatting bar in the preview** with `canvasToolbar()`, and those of the field in the panel with `richTextToolbar()`, for the whole editor or for one setting (`RichText::canvasToolbar()` and `toolbar()`). The bar can also offer underline, strikethrough, headings, lists, quotes and alignment. A format only one of the two offers survives an edit in the other.
- **Leave out "Open in new tab"** in the link window with `linkTargets(false)`.
- **Say how a block is named in the section tree** with `Block::summary()`.

### Changed

- **Rich text follows you in both places while you type.** A format button in the panel shows in the preview at once, and text typed in the preview reaches the panel after a short pause. One visit to a field is one undo step.

### Fixed

- **Formatting clicked right after typing in a rich text field was lost** when the page was saved.
- **Typing in a rich text field while an earlier change was still on its way** could be overwritten by the answer.
- **The section tree shows the words of a rich text**, and no longer the stored value of a size or layout setting.

## [1.42.39] — 2026-12-24

### Added

- **A new block can start with blocks inside.** `Block::startsWith()` gives an accordion its first row or a card its heading, by the same rules and with one undo. Blocks sent through the API, an import or an agent are stored as given.
- **"Add block" under nested blocks** in the section tree, so a group is filled where its blocks appear. An empty one shows it while selected.
- **Your own actions on section and block rows** with `sectionActions()` and `blockActions()`: reorder or leave out the built-in ones and add Filament actions with confirmations, forms and `authorize()`. This arranges the tree; it is not a permission.
- **The editor in Polish.** Complete, contributed by [@webard](https://github.com/webard).

### Changed

- **The menu of a section row has everything**: move, duplicate, hide, copy, paste below and, last, Delete. The separate delete button is gone.
- **A block added from the settings panel is opened right away**, as from the section tree.

### Fixed

- **A new block has its default texts in the language of the page**, not of the panel, wherever it is added.
- **The Site filter of the Pages list named sites of other tenants**, and sites closed by `canAccessUsing()`. Only the names were shown: their pages could not be opened.
- **`settingComponentUsing(Image::class, ...)` replaces the whole image field.** The strip with the Media library button is left out, and the share images and organisation logo in the SEO forms use your field too.
- **When the session ends, the editor says so and keeps what you typed**, instead of leaving for the sign-in page. Sign in through the link, which opens a new tab, then save on the same page.
- **The Draft badge stayed on a header, footer or announcement** after its draft was published or discarded.
- **A sticky header given to `previewUsing()` sticks in the preview**, as it now stands right in the body.

## [1.42.38] — 2026-12-24

### Added

- **Zoom in the preview** next to the device buttons: Fill, Fit or 50 to 150 percent, in steps from 25 to 200, with keyboard shortcuts. Your browser remembers it per device.
- **More for your own editor scripts.** Show your own content below each section row with `sectionRowContent()`, set one setting with the `filamentcraft:set-setting` browser event (checked like a typed value, draft only), and listen for folding a row, a changed setting, a click in the preview and a redrawn section.
- **Bold, italic and links on the canvas.** Click rich text in the preview to format it, add or remove links to pages and addresses, and paste without the clutter. It follows the setting's toolbar, keeps page references, and works with the keyboard, on touch screens and in right-to-left text.
- **Add in the preview.** A + line between sections adds a section (or pastes a copied one) right there, a + in a section or block adds a block, and the section menu has "Add section below". An empty page takes a paste too.
- **A window to add blocks.** With six block types or more, "Add block" opens a searchable window with cards, and blocks can carry a description, category and preview picture. Set `editor.block_window_from` to change when.
- **Your app can open that window with its own list** with `pickerCatalogs()` and the `open-picker` event, and hears the choice in `picker-chosen` and `filamentcraft:picker-chosen`.
- **Copy a section and paste it on another page**, or another site you may open: every language comes along, page links and pictures follow (what cannot come along is named in a notice), and one undo takes it back.
- **A value for phones.** Alignment, text size, image ratio and similar settings can differ on phones; mark your own with `perDevice()`. Content without a phone value renders as before.
- **Limit how often a section stands in one place** with `maxPerPlace()`. A full one stays in **Add section**, greyed out with the reason, and every way of adding a section follows it. A scheduled replacement takes its target's place and is not counted, and a shared section cannot be saved if it would break the limit or placement rule of a page that holds it. The assistant and agents can swap one for another in a single request, and the assistant says when it left an addition out.
- **Header, Footer and Announcement Bar have their own places.** Once the region is enabled, Header and Footer are added there only, and the Announcement Bar goes into the announcement region. Sections already placed stay.
- **Publishing per site, with your reason.** `canPublishUsing()` also receives the site, and may return a policy `Response` whose message is shown instead of the standard text. Callbacks with fewer arguments work as before. The new page form asks once a site is chosen.
- **Access per site.** `canAccessUsing()` now also receives the site, so one person can edit one site of an owner and not another. Refused sites are left out of switchers and lists, their editor and preview are refused, and they cannot be published, so a theme they use cannot be edited by you either while they are live. Callbacks with one argument work as before.
- **Switch off single actions of the editor** with `withoutEditorActions([EditorAction::NewPage, ...])` or a closure that decides per page and person. They are hidden in the menus and the command palette and refused on the server, and their fields leave the site and page settings.
- **Your own middleware on the editor, cart and page password routes** with `filamentcraft.editor.middleware` and `filamentcraft.storefront.middleware`. A redirect or refusal is never inserted into the preview, and `filamentcraft:doctor` warns about an unknown entry.
- **A separate address for "View live"** with `liveUrlUsing(fn ($template, $locale) => ...)`, for pages served on another domain than the one links use. Links and SEO keep the public address.
- **"Preview with" for dynamic pages.** Choose which product, category or record of your own a dynamic page is previewed with, from the top bar. Fill the list with `previewRecords()` on the definition; store products and categories work without it.
- **Fractions in `Number` settings.** `min()`, `max()` and `step()` accept floats, and the value is kept as entered.
- **A section chooses its wrapper panels** with `wrapperPanels()`: typography, visibility on devices, spacing and entrance animation. A panel it leaves out is hidden, and an earlier value is kept but not applied.
- **Blocks inside blocks** for sections written in code: `Block::accepts()` and `Block::onlyInside()`, the `<x-filamentcraft::blocks>` component to draw a level, and `sections.max_block_depth` and `sections.max_blocks_total` to cap them. The rules apply wherever a block is added, imported, translated or written by an AI agent. The editor shows such sections as a tree: drag or use the keyboard and the menu to move blocks between levels, and the settings panel shows one block at a time with a breadcrumb. Sections without `accepts()` work and store as before.
- **Duplicate a whole site** from the editor, the dashboard or the Sites table, or with `FilamentCraft::duplicateSite()`. The copy is a draft without a domain, its links point at its own pages, files are shared, and secrets, form entries, history and schedules stay behind. `SiteDuplicated` fires afterwards.
- **An empty site from code** with `FilamentCraft::createSite()`, with the starter pages only when you ask. `BlueprintAutoSeedListener::withoutAutoSeed()` is now safe to nest.
- **Your app can choose the address of a duplicated page** with `duplicatePageSlugUsing()`. The proposed ending now follows the site's language, keeps nested addresses, and also avoids language and dynamic page addresses.
- **Page names in each language.** Menus built from pages, breadcrumbs, page titles and the link picker use them, specs, exports and agents carry them, and AI translation proposes a missing one, and a duplicated page marks each of them as a copy. Run `php artisan filamentcraft:upgrade`.
- **Your app decides what surrounds the sections in the preview** with `previewUsing()`: its own styles, scripts, header and footer, without the package stylesheet if you like. Page hooks can opt in to the preview, and there is a new head slot. The public page is not affected.

### Changed

- **`filamentcraft:before-save` can stop the action.** A rejected promise or `preventDefault()` leaves the editor as it is. The event is now also raised before undo, redo and an automatic save, and before leaving through a link in the preview. Before leaving, a listener that does not answer in time no longer lets the editor go on by itself: it asks first.

### Fixed

- **Text is no longer lost after two failed requests.** Livewire's error window could leave the editor unable to send, while Save and Publish reported success. The editor now shows its own message, with the error page behind "Show details" in local development, and says when the session has expired.
- **Leaving keeps what you typed.** The browser's back button sends canvas and panel text first, or asks. Closing the tab asks for rich text and block fields that are not sent yet, and leaving asks only once.
- **Autosave no longer drops a link you are still choosing**, and Discard now also drops canvas text that had not been sent.
- **No more false "unsaved changes".** Empty fields you only passed through, "same as desktop" chosen twice and undoing everything leave nothing to save. The status no longer says "Saved" while a change could not be sent, and autosave tries again when the connection is back.
- **The route names the page you are on.** After going from one page to another in the editor, `request()->route('template')` was the page before, so an app's own component in a render hook read the wrong one.
- Reordering a map inside a custom field, or setting a key in it to `null`, is saved.
- **A failed request no longer makes the editor send requests without end.** Its messages are now drawn in the browser, so you see them while the server is away; they can be closed and go away once a later change is saved.
- **Switching something off inside a custom field is saved.** Missing, `false`, an empty text and an empty list are no longer treated as the same value inside a setting.
- **A denied `Response` is no longer read as yes.** `canPublishUsing()`, `canAccessUsing()`, a record source's `authorize()` and the plugin's other yes or no callbacks cast it to true or failed on it, so returning `Response::deny()` did not refuse the action.
- **A refused deletion leaves everything in place.** When your `deleting` listener refuses to delete a page, its addresses in other languages, its history and the homepage stay as they were. The same holds for shared sections, media files and font files, and files are removed only once the delete is committed.
- **A number that is too large can no longer empty a page.** The editor now refuses to store sections it cannot write, keeps the previous draft and says so.
- **The preview works for someone who uses two panels with different tenants.** In the second panel it answered 404.
- Two blocks given the same `id`, in a section's defaults, a preset, a blueprint or an imported page, no longer share one field, so typing in one leaves the other alone. Spec checks report the repeat.
- **Arabic counts read correctly for every number** in the gallery, shared sections, the cart and the assistant's change notes.

## [1.42.37] — 2026-12-24

### Fixed

- **Editing a section with a list works on Laravel 11 with PHP 8.2 or 8.3.** Since 1.42.35 the settings panel could stop with "Call to undefined function array_find_key()".

## [1.42.36] — 2026-12-23

### Added

- **Every block of every built-in section is marked on the editor canvas** with `data-fc-block` (its type) and `data-fc-block-id` (its id), so the editor and your own scripts can tell which element is which block. In your own section views, print `{{ $block->editorAttributes() }}` on a block's outer element. The live site prints neither.
- **Click a block in the preview to open it.** A click on a card, question, tab or menu link selects its section and shows only that block's settings, with a way back to the section. Blocks outline on hover, the chosen one stays outlined and is marked in the section tree, and picking a tab in the tree switches the preview to it. Escape steps back to the section.
- **A separate permission for publishing** with `canPublishUsing(fn ($user, $target) => ...)`. People it refuses can edit drafts but cannot publish, schedule, unpublish or change a live site in any other way, in the editor, the panel resources and AI agent connections. Without the callback nothing changes.
- **Draft and publish for the header, footer and announcement bar.** Save keeps a draft your team shares, the preview shows it, and Publish puts it live. You can schedule it, and a chip and a badge say when a draft is waiting. Run `php artisan filamentcraft:upgrade`.
- **Your own buttons, tabs and commands in the editor** with `editorButtons()`, `editorTabs()` and `editorCommands()`, plus four stable browser events (`filamentcraft:section-selected`, `draft-saved`, `page-published`, `region-published`).
- **Edit blocks in the section tree.** Add a block at the end of a section, and duplicate, move or delete one from its menu or with the keyboard. Per-type limits and the section maximum apply, a deleted block can be undone, and header menu tiles and stacked footer blocks are indented under the block they belong to.
- **Sections from files.** `sectionFiles()` reads `{slug}.json` and `{slug}.blade.php` pairs from a directory of your app: a section with settings and no class.
- **A site as files.** `filamentcraft:export --folder` writes a readable, diffable folder of JSON; `filamentcraft:import` reads it and `filamentcraft:import-file` applies one file, as a draft or live. `syncFiles()` or `files.disk` keeps the folder current on save and publish.
- **Events for regions, shared sections, design, themes and custom sections.** `RegionSaved`, `RegionDraftSaved`, `SharedSectionSaved`, `SiteDesignSaved`, `ThemeSaved` and `SectionDefinitionSaved` fire after commit from every path.
- **A Repeat block in the section builder.** It draws the blocks inside it once per record, and each block can show a record value, such as an FAQ from your own table. Add fields with `repeatFields()`.
- **Your own blocks in the section builder.** `sectionBlocks()` registers a `CustomBlock` with its own settings and view, such as a price or a buy button, with the current product passed in. Removed blocks keep their content.
- **Deeper nesting in the section builder.** `section_definitions.max_depth` sets how many levels blocks can nest: 4 by default, 12 at most. The builder, the live page, imports, the doctor command and the MCP tools all follow it, and the builder says so when a block would go too deep.
- **Theme presets can ship variants of dynamic pages.** `PresetPage::variantOf('product.show')` seeds a second layout for a dynamic template. Applying stops with an explanation, and changes nothing, when the variant could never show.
- **A site can choose its own 404 page.** It is sent with status 404 and the site's header and footer, and left out of search. `FilamentCraft::notFoundResponse()` does the same for your own routes.
- **Articles, Team, Testimonials and Locations can show your app's records.** Register a record source with `cardUsing()` and each section offers "Cards typed here" or "From a source" with a limit. New records appear by themselves. New public pieces: `RecordCard`, `ShowsRecordsAsCards` and `LimitsRecords`.
- **MP4 and WebM videos in the media library.** The Video section, the hero background video and the builder's video block have a **Media library** button. New setting `uploads.max_video_size_kb` (100 MB); PHP and Livewire limits apply too, and the doctor says which one caps you.
- **Product page blocks.** The product page's title, price, options, buy button, description, details and rating are blocks you can drag and remove, with repeatable **Accordion** and **Text** blocks for delivery or care notes. A page you have not changed looks as before.
- **Your own product page blocks.** `->productBlocks()` registers blocks drawn by your Blade view, which gets the product.
- **Everyday Store theme.** A ready made shop in the theme library: home, product list, product page, cart, checkout and a delivery and returns page, with header and footer links. It fills with your own products.
- **Cart link in the header.** Turn on **Show a cart icon** in the header to link to the cart with a live item count, on desktop and phone. It appears once a store with a cart page is connected. Off by default.
- **Cart drawer.** Turn on **Open the cart in a side panel** in the header: products are added without a page reload and the cart slides in, with quantity, remove, subtotal and optional suggested products. Without JavaScript the forms work as before. Off by default.
- **JSON replies from the cart.** `cart/add`, `cart/update` and `cart/remove` answer with the cart when the request asks for JSON, and `GET cart` returns it.
- **Add to cart in the product carousel**, with the new **Show add to cart** switch.
- **Pages in the product listing.** Set **Products per page** and choose page numbers or a **Show more** button. Page 2 is its own canonical URL. Implement the optional `CountsProducts` interface and honour `CatalogQuery::$offset` to load one page at a time; without it the listing still pages correctly.
- **Your own header blocks.** `->headerBlocks()` registers blocks such as an account link or store picker that sellers add, drag and repeat next to the built-in header items. Each is drawn by your Blade view.
- **Several currencies in one store.** `->currencies()` with `ProductData::$prices` and `VariantData::$prices`: the listing, product page, cart and checkout follow the visitor's choice, the cart is always priced in one currency, and a signed shipping fee cannot be replayed in another. Turn on **Show currency switcher** in the header.
- **Attribute filters in the product listing.** Implement `ProvidesProductFilters` to filter by brand, size, colour or your own fields, with counts and colour dots, and pick which filters show, and in what order, in the section settings. `CatalogQuery::$filters` carries the choice.
- **Extra summary lines in the cart and checkout.** `->cartSummaryUsing()` adds a discount, gift wrap or fee that shows in the cart, checkout, confirmation and drawer and reaches `placeOrder()` in `CustomerDetails`. New render hooks `cart.summary.end` and `checkout.summary.end` for a coupon field.
- **Price filter ranges** can be set per section or returned by the store with `ProvidesPriceRanges`, instead of the fixed 25, 75 and 150.

### Changed

- **AI translation of a header, footer or announcement saves a draft.** `LocaleTranslator::translateRegion()` no longer writes the live region once `filamentcraft:upgrade` has added the draft columns; publish it to put it live.
- **Applying a theme preset or importing a site clears the header and footer drafts and schedules** it replaces. Undo brings back the ones it captured.
- **Saving a header or footer keeps the undo history.** It clears on Publish and Discard.
- **Saving a header, footer or announcement bar no longer puts it live.** Use Publish. Shared sections still go live on Save, and so do regions until the upgrade has added the new columns.
- **Drag a section by its icon or name.** The small dot handle is gone, so names get the space. On touch screens, press and hold to drag and swipe to scroll. Alt with the up or down arrow moves the focused section. A locked section shows a lock after its name.
- **Choosing a section unfolds its blocks** in the section tree, wherever it was chosen.
- **Deleting a section no longer asks the browser to confirm.** It goes at once, with a message that names it and an Undo button. Undo puts the section back where it was and keeps what you changed since.
- **Blocks can be dragged in the section tree**, not only in the settings panel.
- **Creating a site preselects the theme** when there is only one.

### Fixed

- **A failing editor extension no longer takes the toolbar down.** The error is reported; a failing action shows a message.
- **Discard never deletes a header draft someone else saved** after you opened the editor.
- **The AI assistant and the media picker now respect `canPublishUsing()`** for site-wide colours, fonts and styles and for deleting files of a live site.
- **Messages in the editor open below the top bar.** They covered Save and Publish, and stayed as long as the pointer was on them.
- **The schedule dialog accepts the time you pick.** The date field could reject every time with a browser message about the nearest valid values.
- **Dragging a section works after the list has updated.** A second drag handler could be attached to the same list, which then ignored the drag.
- **Product gallery thumbnails** are small again in the editor canvas, not full-width strips.
- **Side panels sit against the edge** of the screen instead of stopping short after they slide in.
- **The centred logo on phones** no longer runs under the header buttons.
- **Price ranges** such as `100,300,600` or `1 000, 3 000` are read as typed.
- **The product listing no longer errors** when a filter parameter in the URL is an array, such as `?category[]=x`.
- **The drag handle of a phone bottom sheet is a small bar again**, not a grey block.

## [1.42.35] — 2026-12-23

### Added

- **An app can hand over its own unsaved input.** The editor fires `filamentcraft:before-save` on `window` before it saves, publishes or leaves, and waits up to 5 seconds for the promises passed to `waitUntil()`.
- **A section can say that it draws the main heading** through `rendersPageHeading()`, so the SEO checklist counts your own sections too.

### Fixed

- **Text typed in a block field is in what you save and publish.** With Livewire 4 it stayed in the browser until after the action, and the preview did not show it.
- **A deleted, moved or added link is saved.** The same goes for every list the settings panel changes itself.
- **Text typed while another section is opening is saved in the section you typed it in.** If the list item it belongs to is gone, the list stays as it is and you are told.
- **The header, footer and shared section previews no longer reload while you type in them.**
- **One change is one undo step, and Redo brings rich text back.**
- **Save and publish shortcuts work while you type.** Saving, publishing and leaving for the header, footer or another page wait for your last keystrokes, and a failed request says so.
- **A field of a Livewire component nested in a section's settings no longer overwrites a setting of the section.**
- **Withdrawing access stops an editor that is already open.** `canAccessUsing()` is asked on every request of the editor.
- **The editor's shortcuts, styles and scripts stay on the editor page.** Other panel pages no longer load them or react to them.
- **The editor works when opened by navigation in a panel with `->spa()`.**
- **The preview follows even when the editor's script starts after it.**
- **A plugin's `stylesheet()` and `script()` work on a panel that is not the default.** They reach the preview and the public page. Files of the default panel stay everywhere, as before; the preview adds those of the editor's panel, and a public page those of the panel of the site's owner.
- **A section redrawn after a change sees the preview route.** `request()->route('template')` answers the same as on page load.
- **`TemplatePublished` waits for the database commit,** as do `TemplateDraftSaved`, `SiteEditorSaved` and `SiteLocaleAdded`.
- **Page settings are saved all at once or not at all.**
- **Removing a language address raises Eloquent model events,** as do replaced redirects and a demoted default theme.
- **Nested page addresses such as `mugs/white-mug` work everywhere.** The forms accept what the import and agents accept, and the address of a language is no longer rewritten when you leave the field.
- **`enabledOn()` and `disabledOn()` of a section are followed** when a section is added, duplicated, placed as a shared section, added by an agent or the assistant, or imported from a hand-written spec. Sections already on a page stay.
- **`editorOnly()` on a panel with other pages no longer answers 404 on its home address.**
- **Without a Themes panel, replacing a store offers Undo in the success message** instead of pointing at the panel.
- **The search and share previews show your domain,** or a translated example, instead of `yoursite.com`.
- **People who edit pages read plain sentences.** Commands and config keys show only with debug on, in a local environment or in the console.
- **The colour scheme field no longer carries an English label.**
- **Fields and windows in the editor have their normal spacing again.** The editor's stylesheet switched off the inner spacing of Filament's own components.

### Changed

- **The Agency licence covers a self-serve SaaS again, with lifetime updates.** `filamentcraft:doctor` no longer points Agency keys with 25 or more sites to the Platform tier. Platform keys keep working.

## [1.42.34] — 2026-12-22

### Fixed

- **Two tabs no longer overwrite each other.** Saving a section wrote back every setting the tab had open, so a change saved in another tab was lost without a word. A tab now writes only what you changed in it. The same goes for blocks and the site-wide style settings. If both tabs change the same field, the last save wins.
- **Saving a header, footer, announcement or shared section says it is live.** The message used to be "Draft saved", although these go straight to the live site.
- **Prices use each language's own separators.** Polish, Czech, Swedish and others showed `12,345.50` instead of `12 345,50`, and German, Spanish, Italian and Dutch showed `12 345,50` instead of `12.345,50`.
- **Page links picked before the site has a public address follow the page later.** With `public_routes` off and no `publicUrlUsing()`, the link picker can only store the preview address. It now says so, and those links open the real page as soon as an address is set.
- **A duplicated section gets its own block ids** instead of repeating the ids of the original.
- **FAQ items are named by their question in the settings panel**, not all called "Question". Other blocks without a title show their text the same way, as in the section tree.
- **No "Create your own" card when the section builder is off** (`section_definitions.enabled`).
- **Section and color scheme names show as you wrote them.** The editor no longer capitalizes every word.
- **The editor stylesheet no longer overrides your panel's `sr-only` utilities.**
- **Product listing: the selected filter keeps its name next to its marker**, and the sort bar scrolls on its own on phones instead of making the page wider than the screen.
- **Product carousel lines up with the sections around it** on wide screens.

## [1.42.33] — 2026-12-22

### Added

- **Header over the first section.** The header can sit on top of a page's opening hero image or video, or a store hero banner: transparent, or as a floating rounded box. Pages that do not start with such a hero keep the normal header. A transparent header can use its own colors and its own logo, and a pinned one gets its normal look back after the image. Turn it off for one page in that page's hero.

## [1.42.32] — 2026-12-21

### Fixed

- **Hero beside a photo wastes less room on phones.** A hero with its photo at the start or end and no surface behind the copy no longer keeps the copy's inner padding on small screens, so the heading starts higher and the text uses the full width. The photo is taller there (4:3, was 16:9), and three proof points now sit on one row.
- **Hero headings no longer split short words.** On phones a heading could break as "web-sites" or "prod-ucts". Only words of twelve letters or more are hyphenated now.
- **Stats band of four is a two-by-two grid on phones** instead of one tall column.
- **A hero with its photo at the start shows the photo first on phones.** It used to fall below the text, so the first screen had no picture.
- **The announcement bar stays on one line on phones.** The text is smaller and the link shows as an arrow, with its label kept for screen readers.
- **Sections leave less empty space on phones.** Section padding on small screens now caps at 48px, however large the theme's section spacing is.
- **Text on bento photo tiles is readable.** It now sits at the bottom of the tile, on the dark end of the photo's shade.

### Changed

- **New screenshots in the Modern starter site.** The editor, phone and language images that the Modern starter and presets use now show the current editor on a calmer sample page. Run `php artisan filament:assets` after updating so the new images are published.

## [1.42.31] — 2026-12-21

### Fixed

- **An AI agent connection can no longer take back another connection's draft change.** `revert_change` now works on the connection's own changes; a connection with the publish permission can still revert any. `list_changes` marks the rest as not revertible.
- **A batch of tools counts as that many requests.** Tools run through `execute_tools` used to share one request of the per-minute limit. Every tool call now counts, so the limit set with `mcpLimits()` holds for batches too.

## [1.42.30] — 2026-12-19

### Fixed

- **Footer links no longer vanish in a custom footer.** A footer section that extends the built-in one and declares only the old `link` block had its links turned into `column` blocks it has no settings for, so every column rendered a heading with no links, on the live site and in drafts an AI agent wrote. Stored blocks are now only upgraded to block types the section declares.

## [1.42.29] — 2026-12-18

Run `php artisan filamentcraft:upgrade` after updating: this release adds columns for header and footer drafts, connection limits and the agent change log. Run `php artisan filament:assets` on deploy, as after every update.

### Added

- **AI agents can do the rest of the job.** The MCP server grows from 13 to 53 tools. An agent can now edit the header, footer and menu links, set page SEO and audit it, copy or AI-translate a page into another language, browse and add media, read page history and restore a version, publish and unpublish pages, duplicate, rename and delete pages, schedule a section, manage redirects, change site settings, take and restore site snapshots, create color schemes, propose fonts, build no-code section types, read form submissions, and check a page for broken links, missing alt text and mixed languages.
- **Header and footer drafts.** `edit_region` saves a draft that visitors do not see. It needs only **Write drafts**. A person puts it live from **AI agents → Waiting for you**, or an agent with **Publish** calls `publish_region`. The signed preview link shows the draft.
- **Proposed design.** `apply_theme_preset`, `set_fonts` and changes to a color scheme that is in use are held until a person applies them from **Waiting for you**, or an agent with **Publish** calls `apply_design`. A new color scheme is saved at once, since nothing uses it yet.
- **Two new permissions, both off until you turn them on.** **Manage the site** covers site settings, redirects, renaming and deleting pages, snapshots and the cache. **Read form submissions** covers form submissions and analytics. Add `'manage' => true` or `'data' => true` under `filamentcraft.mcp.abilities`, or pass them to `->mcpAbilities()`.
- **Limit a connection to some pages or parts.** The connect form has **Limit access**: pick pages, the header, the footer or the announcement bar. The agent cannot see or change anything else, and loses the site-wide tools.
- **Dry runs and confirmations.** Every write takes `dry_run: true` and returns what it would change. Every tool that changes the live site or deletes something needs `confirm: true` and otherwise only reports what would happen.
- **Agent change log with revert.** `list_changes` shows what agents changed; `revert_change` takes one change back. A draft change comes back as a new draft. A live change is restored from its snapshot and needs **Publish**.
- **Tool search.** With `laravel/mcp` 1.3 or newer, the 13 tools that existed before stay listed to the agent and the new ones are found with `search_tools`, so a long tool list does not fill the agent's context. `filamentcraft.mcp.tool_search` turns it off.
- **Your own analytics and redaction.** `->mcpAnalyticsUsing(fn (Site $site, $from, $to): array => ...)` feeds `analytics_summary`. `->mcpSubmissionFieldsUsing(fn (Submission $submission, Site $site): array => ...)` decides which answers of a form submission an agent may read.
- **`get_site_context` says what is locked.** It lists the tools the connection lacks a permission for and which permission turns each on, plus the drafts waiting to be published.

### Changed

- **`edit_region` no longer goes live.** It now needs **Write drafts**, not the old "Change header and footer" permission, and saves a draft. To let an agent put header and footer changes live, grant **Publish**.
- **Change design no longer changes the live site.** `apply_theme_preset` proposes the preset. Applying it needs a person or the **Publish** permission.
- **The "Change header and footer" permission is now Publish, and it does more.** It covers publishing pages, header and footer drafts, proposed designs and snapshot restores. Connections that had it keep it, so they can now publish pages: review the connections you granted it to. It stays off unless you turned `publish` on.
- **`create_page` is refused for a connection limited to some pages.**

### Fixed

- **A page in one language only.** `create_page` rejected a spec without content in the site's default language. Pass `locale` with `sections`, or leave `sections` out and pass `translations`.
- **An unknown setting now says what is valid.** The error lists the settings that section or block takes and the closest match, like `Valid settings: heading, body. Did you mean [heading]?`.

## [1.42.28] — 2026-12-17

No upgrade command is needed. Run `php artisan filament:assets` on deploy, as after every update.

### Added

- **Connect an AI agent from the editor.** The editor's settings menu has **Connect an AI agent**: name the agent, pick what it may do, and the token and setup snippets open in the same modal, without leaving the page. The AI assistant has the same entry in its header and, when no AI key is set, in its empty state. **Manage all agents** in the modal opens the AI agents page.
- **Choose where people connect agents.** `->mcpSurfaces(McpSurface::Page, McpSurface::Editor)` on the plugin, or `filamentcraft.mcp.ui.surfaces`, picks the AI agents page, the editor modal or both. Both is the default. With the editor modal off, the settings menu links to the page as before.
- **Name the MCP server.** `->mcpName('Acme Studio')` or `->mcpName(fn (Site $site): string => ...)` on the plugin, or `filamentcraft.mcp.name`, sets the name agents show for the server. The setup snippets use it as the server key (`Acme Studio` becomes `acme-studio`).
- **Copy buttons on the token screen.** Token, server URL and every setup snippet have a **Copy** button that copies plain text and confirms with **Copied**.

### Changed

- **The MCP server is named after the site.** Without `mcpName()` the server takes the site's name instead of `FilamentCraft`, and new setup snippets use it as the server key (`cascade-coffee` instead of `filamentcraft`), so someone who connects several sites can tell them apart. Agents that are already connected keep working. Call `->mcpName('FilamentCraft')` to keep the old name.

### Fixed

- **Copying the token or URL no longer copies HTML.** The copy icons on the token screen copied `<span dir="ltr" ...>` markup around the value.

## [1.42.27] — 2026-12-17

No upgrade command is needed.

### Added

- **Header items.** The header has two new blocks: **Text item** (text, icon and link) and **Image item** (a badge or logo with a link and a height). Each one goes at the start, centre or end of a top bar above the header or a bottom bar below it, or in the header next to the buttons, and can show on all screens, desktop only or phones only. Each bar has its own colour scheme (**Top bar color scheme**, **Bottom bar color scheme**). On phones, items placed in the header row are hidden.
- **Header search.** Switch on **Show a search icon** in the header and the icon opens a field that sends `?q=` to the storefront's shop page, or to a page you pick.
- **Rotating announcements.** The Announcement Bar takes **Extra message** blocks, each with its own icon, text and link. With more than one message the bar rotates through them (**Seconds per message**, 3–12 s, default 5) with previous and next buttons, and pauses on hover, focus and reduced motion. Selecting a message in the editor shows it in the preview.

## [1.42.26] — 2026-12-16

No upgrade command is needed. White-label storefronts: run `php artisan filamentcraft:storefront-assets` on deploy so the renamed bundle gets the new styles.

### Added

- **Spacing scale.** The theme's **General** settings have **Spacing scale**: **Standard** keeps today's space between sections, **Tight** brings every section closer together for shops and busy pages (on desktop, two Comfortable sections sit 0.75× **Section spacing** apart per side instead of 1.5×). Each section's **Space above** and **Space below** still win.
- **Pixels in the Spacing panel.** Every step in a section's **Space above** and **Space below** shows the pixels it gives on desktop and on phones, and **Auto** names its density with its pixels, all from the site's own theme settings.
- **Side padding.** Two theme settings under **General** set the space between the screen edge and every section's content: **Side padding on phones and tablets** (24 px) and **Side padding on desktop** (32 px, from 1024 px wide). Built-in sections now use the `fc-gutter` class for it.
- **Section spacing** goes down to 16 px.

### Changed

- **Small is half the section spacing.** The **Small** step under **Space above** and **Space below** now gives 0.5× **Section spacing** on every screen (32 px at the default), so it is smaller than any density. Before, it matched Compact. Sections set to Small since 1.42.23 get less space.

### Fixed

- **The menu icon on phones has the same colour as search and cart.** It was drawn at 70 % strength.

### Upgrade

- Custom CSS that changed `.px-6` to set the side padding no longer reaches built-in sections. Use the new **Side padding** settings instead. Views published from an older release keep `px-6 lg:px-8`, which still works.


## [1.42.25] — 2026-12-15

Run `php artisan filamentcraft:upgrade`. Every new feature is off until you use it, so sites render as before.

### Added

- **Schedule a page to publish or unpublish.** The Publish button has a menu with **Schedule…**: pick a date and time and the page goes live then, exactly as it was when you scheduled it. Edits you make afterwards stay a draft until you update the schedule or publish. An optional **Unpublish on** date takes the page offline. The topbar shows the next scheduled date; click it to change or cancel. Publishing now cancels a pending publish. Times use Filament's timezone, like section schedules. See [Scheduling a page](/guide/editor#page-scheduling).
- **`filamentcraft:publish-scheduled`** runs every minute on the Laravel scheduler (turn that off with `filamentcraft.page_scheduling.auto_register`). Without a scheduler cron, a visit to the site publishes what is due (`page_scheduling.lazy`). A scheduled publish fires `TemplatePublished`, so the cache, sitemap and IndexNow follow as they do for a manual publish. `filamentcraft:doctor` warns when scheduled pages are overdue or the command is not running.
- **`TemplateUnpublished` event**, fired whenever a page goes back to draft, scheduled or by hand. The site's cached sections and sitemap are cleared on it.
- **Draft API:** `PageDraft::schedule()`, `PageScheduler::schedule()` / `cancel()`, and `publishAt` / `unpublishAt` on `PageSummary`.
- **Password-protected and members-only pages.** Page settings and the Templates resource gain an **Access** tab: keep a page **Public**, give it a **Password**, or make it **Members only**. Visitors meet a lock page inside the site's own header, footer and theme, in their language, and it shows nothing from the page itself. A password opens the page for the rest of the browser session; changing it locks everyone out again. Protected pages leave the sitemap, `llms.txt`, IndexNow and `hreflang`, and are served `noindex` with `Cache-Control: private, no-store`. Duplicates keep the lock; exports carry the mode but never the password. See [Page Access](/guide/page-access).
- **Password guesses are limited per visitor and per page.** 5 attempts per page and IP address in 60 seconds, and 50 attempts per page from all visitors in 10 minutes (`filamentcraft.access.*`). New passwords need at least 8 characters. A bundle with a protected page, imported into an app that has not run the upgrade, comes in as a draft with a warning.
- **`pageAccessUsing()` and `membersLoginUrl()`** decide who is a member and where guests sign in (`FilamentCraftPlugin` or the `FilamentCraft` facade). Without a resolver, members-only pages stay locked for everyone, and a resolver that throws denies. The lock is enforced in `TemplateRenderer::render()`, so host controllers that render pages are covered too. New `PageUnlocked` and `PageUnlockFailed` events, `filamentcraft.access` config, `Template::isProtected()` and `->protected()` scope, and `access` on `PageSummary`. `filamentcraft:doctor` warns about pages nobody can open.
- **Cookie consent banner.** Editor › Site settings › **Cookie consent** turns on a banner with **Accept all**, **Reject all** and **Customise** (Necessary, Analytics, Marketing), as a full-width bar or a corner box, in any colour scheme. Reject sits next to Accept with the same style, nothing is ticked in advance, and a floating button or any link to `#cookie-settings` reopens the choices. Wording follows the page language (eight languages ship, others are filled in the editor per language) and RTL. The choice is stored in a first-party cookie per site, so pages stay cacheable. See [Cookie Consent](/guide/cookie-consent).
- **Scripts that wait for consent.** Tag a script with a category and it stays inert until the visitor allows it: `extra_scripts` entries take `['src' => …, 'consent' => 'analytics']`, `FilamentCraftPlugin::script($url, consent: ConsentCategory::Analytics)`, and `<x-filamentcraft::consent-script category="marketing">` wraps a URL or inline code. Iframes take `data-fc-consent` with `data-fc-src`. In the editor canvas tagged scripts never run.
- **Google Consent Mode v2.** On by default with the banner: denied defaults before any Google tag, an update on every choice. The JavaScript API `window.FilamentCraftConsent` and the `filamentcraft:consent` event let host code react, for example to keep a consent log.
- `FILAMENTCRAFT_CONSENT_DEFAULT=true` turns the banner on for every site that has not chosen. `filamentcraft:doctor` warns about a banner with `site_js_enabled` off, scripts tagged with a category no banner offers, and layout views published before this release.
- **History for headers, footers and shared sections.** The clock icon now works while you edit a header, footer, announcement bar or shared section: every save is a version, grouped by day with who saved it and what changed, and you can preview any of them in the language you are editing. **Restore this version** loads it into the editor; save to put it live, or press Undo to get your draft back. Autosaves by one person within ten minutes count as one version and never overwrite a version saved by hand. The first save after upgrading also keeps the content it replaced. Imports, theme presets, translations and link fixes after a page rename leave a version too. The newest 50 versions are kept per header, footer or shared section (`filamentcraft.regions.history`; `null` keeps all, `0` turns history off). `filamentcraft:doctor` reports when the table is missing.

Not included yet in cookie consent: a server-side consent log, a PHP cookie reader, geo-targeting, Global Privacy Control, deleting third-party cookies on withdrawal, and gating the built-in video and map embeds.

### Fixed

- **The storefront cart's `return` field rejects `/\host`.** Browsers read it as a link to another site, so the local-only check now refuses it too.

### Upgrade

- Run `php artisan filamentcraft:upgrade`. It adds the schedule and access columns to pages and one new table, `filamentcraft_section_group_revisions`. Until then the Schedule option, the Access tab and the History button for headers and footers stay hidden, and everything else works as before.
- `HoldsSections` gains `revisions(): HasMany`. Classes that implement it through the `StoresSections` trait get it for free.
- Hosts that published `renderer/layout.blade.php` or `components/layout.blade.php` re-publish them (`php artisan vendor:publish --tag=filamentcraft-views --force`) and re-apply their edits; until then no banner shows.

## [1.42.24] — 2026-12-14

No upgrade command is needed. White-label storefronts: run `php artisan filamentcraft:storefront-assets` on deploy so the renamed bundle gets the new styles and scripts.

### Added

- **Full-width menu bar.** With the header's **Two rows** layout, tick **Menu on a full-width bar** and the menu's row runs across the whole screen in its own **Menu bar color scheme**, like a shop's coloured category bar under the logo. Dropdowns and category columns still open under their item and stay inside the screen. Phones keep the menu button. Off by default, so existing headers look the same.
- **Menu tiles.** Add **Menu tile** blocks right after a **Dropdown** or **Category menu** and its dropdown shows them beside the links, each with an image, a title, an optional short line and a link, for a sale or a new collection. On phones they show as compact rows under the menu's links. Host menus pass them with `MenuItem`'s new `tiles` argument (`FilamentCraft\Navigation\MenuTile`).
- **Button on phones.** Set the header's new **Button on phones** to **In the header bar** and the call to action stays visible on phones between the logo and the menu button, in a compact size, with either phone layout. To make room, the language switcher moves into the phone menu, which already lists the languages. The default, **In the menu**, keeps today's behaviour.
- **Lightbox for photos.** Turn on **Open images in a lightbox** in Gallery, or **Open in a lightbox** in Image and Image + text, and a tapped photo opens large over the page with its caption, an "n / total" counter and previous / next buttons. Visitors swipe or use the arrow keys to move and close it with Esc, the close button or a tap beside the photo; focus returns to the photo they opened and the page behind stays still. Previous and next swap sides in right-to-left languages. Off by default, so gallery images keep following their links until you turn it on.
- **Star ratings in Testimonials.** Each quote has a **Rating** from 5 stars to 1 star. A rated quote shows its stars where the quote mark was, in every layout, and screen readers hear "4 out of 5 stars". Quotes left on **No stars** look as before.
- **Text link buttons.** The **Buttons** look knob gets a **Text link** option next to Solid, Outline and Soft: the button becomes a quiet underlined link in the primary colour. It works in every section with the knob, Image + text included.
- **Form without its box.** Turn off **Box around the form** and the fields sit straight on the page, lined up with the heading, without the card and its padding. On by default.
- **Entrance animation on scroll.** Sections now animate when they scroll into view instead of all at once on page load, once each. A new **Animation** panel picks **Entrance animation** per section (None, Fade, Fade up or Zoom in), and the theme's **General › Entrance animation** sets the site default (Fade up, as before). Reduced-motion visitors see no animation, content is never hidden when JavaScript is off, and the editor shows every section without waiting. Turn the panel off with `filamentcraft.sections.entrance`.

## [1.42.23] — 2026-12-12

No upgrade command is needed. White-label storefronts: run `php artisan filamentcraft:storefront-assets` on deploy so the renamed bundle gets the new styles.

### Added

- **Space above and below, per section.** A new **Spacing** panel sets **Space above** and **Space below** separately for any page section with a density setting, each on one compact row: Auto, None, Small, Medium or Large. Auto shows the density it follows. Auto keeps what Density gives today, so existing pages look the same. Turn it off with `filamentcraft.sections.spacing`.
- **Text size in Rich text.** Density no longer changes the text size in Rich text; the new **Text size** setting (small, medium, large) does. Rich text sections set to Compact or Airy density now show medium text; set **Text size** to Small to keep the old compact look.
- **Columns on phones** for the section builder's Columns and Masonry, and for Gallery in the grid layout: one (the default) or two side by side.
- **Frame for the Hero image.** Turn **Frame** off and an image beside or below the hero text shows edge to edge, without its card.
- **Image section.** One photo between sections, full width or inside the page, in 21:9, 16:9, 4:3, square or its own shape, with a caption and alt text. A full-width photo starts with no space above or below, so it meets the sections around it; 21:9 shows as 16:9 on phones.
- **Image frame in Image + text.** The look knob sets the image to 16:9, 4:3, square or portrait on phones and desktop, or hides it. Left on the theme default, the image keeps today's 4:3 on phones and 5:6 on desktop.

## [1.42.22] — 2026-12-11

No upgrade command is needed.

### Changed

- **`laravel/mcp` installs without an extra step again.** Advisory PKSA-88pq-9bwm-q4nh now only covers `laravel/mcp` below 1.1.0, so on Laravel 12 and 13 `composer require laravel/mcp` works as is, and the `audit.ignore` line from 1.42.20 is no longer needed. You can remove it from your `composer.json`. On Laravel 11, which stays on `laravel/mcp` 1.1.2, keep the `PKSA-dy2g-9q4m-kp74` line from the [install steps](https://filamentcraft.dev/guide/ai-agents-mcp#enable-it).

## [1.42.21] — 2026-12-11

No upgrade command is needed.

### Fixed

- **Editing a section no longer fails when the editor sends all its settings at once.** On Livewire 4 an update that replaced a section's whole settings form, instead of one field, crashed the settings panel and the section builder with a `TypeError`, and the edit was lost. Both now save every field from that update.

## [1.42.20] — 2026-12-10

No upgrade command is needed.

### Fixed

- **The AI agents "Publish" permission says what it does.** It promised to publish pages, but no agent tool publishes a page: it only lets an agent change the header, footer and announcement bar, which go live at once. It is now labelled **Change header and footer**, with that description, in every language. The **Publishing** tool group now says it is for your own tools that publish changes. Nothing changes in what a connection may do.
- **Checking a page's translated slug no longer reads the page id as a query operator.** It used the two-argument `whereNot()` that Laravel advisory [GHSA-4829-mfp9-g3rr](https://github.com/laravel/framework/security/advisories/GHSA-4829-mfp9-g3rr) covers; it now compares with an explicit `!=`.
- **Installing `laravel/mcp` is blocked by Composer.** Advisory [PKSA-88pq-9bwm-q4nh](https://github.com/laravel/mcp/security/advisories/GHSA-m25c-38v7-94p8) covers every `laravel/mcp` release and has no fix yet. It affects the MCP client's OAuth discovery; FilamentCraft runs the MCP server and never uses the client. To turn the MCP server on, first run `composer config --merge --json audit.ignore '{"PKSA-88pq-9bwm-q4nh": "laravel/mcp client only"}'`, then `composer require laravel/mcp`. On Laravel 11, which can only use `laravel/mcp` 1.1.x, also add `PKSA-dy2g-9q4m-kp74` (a client redirect advisory fixed in 1.2.1, which needs Laravel 12.41+). Apps already on `laravel/mcp` need the same line before their next `composer update`.

## [1.42.19] — 2026-12-10

Nothing changes until a panel opts in with `->mcp()`, and no new package is installed. No upgrade command is needed unless you turn the MCP server on.

### Added

- **Connect your own AI agent to a site (MCP).** Add `->mcp()` to a panel's `FilamentCraftPlugin` (or `->mcp(fn ($user, $site) => …)` to offer it to some users only) and each site gets an MCP endpoint at `filamentcraft/mcp/<site-id>`. Site owners create a token on the new **AI agents** page, paste the ready-made line into Claude Code, Cursor, VS Code or Claude Desktop, and their agent can read the site, find sections and build pages. Agent pages stay drafts until a person publishes them, page history shows `AI agent (<name>)`, and an edit based on an old revision is refused. Tokens are bound to one site, user and panel, so they work in multi-tenant panels. Developers set the ceiling with `filamentcraft.mcp.abilities` or `->mcpAbilities()` and narrow it with `->mcpAbilitiesFor()`, `->mcpCanManageConnections()`, `->mcpInstructions()` and `->mcpLimits()`, all per panel. Tokens can also be issued with `php artisan filamentcraft:mcp-token` and listed or revoked with `filamentcraft:mcp-tokens`. See [AI Agents (MCP)](https://filamentcraft.dev/guide/ai-agents-mcp).
- **Agents can see their work.** The `screenshot_page` tool returns an image of a page draft, or of one section, on desktop, tablet or mobile, in any locale. It renders with Browsershot when `spatie/browsershot` is installed, with Cloudflare Browser Rendering (`FILAMENTCRAFT_MCP_SCREENSHOTS=cloudflare`, no Node or Chrome needed), or with your own `->mcpScreenshotsUsing(fn (ScreenshotRequest $shot) => …)`. Without a renderer the tool stays hidden.
- **Choose which tools agents get.** `->mcpTools(only: [...], except: [...])` turns tools on and off per panel by name, class or `McpToolGroup`, and either list can be a closure that gets the user and site. `filamentcraft.mcp.tools.except` turns tools off on every panel. `php artisan filamentcraft:mcp-tools` lists each panel's tools and why any is off, and the doctor flags names that match no tool.
- **Build your own tools.** `php artisan make:filamentcraft-mcp-tool StockLevels` scaffolds one, `->mcpTool(StockLevels::class)` (or `filamentcraft.mcp.tools.custom`) adds it, and a tool named like a built-in one replaces it. Tools run inside the connection's site and user, check their permission and show up in the **Activity** table.

### Fixed

- **Laravel 11: sitemaps work again.** Building `sitemap.xml` called a Laravel 12-only form of `Request::clearResolvedInstance()` and failed with an `ArgumentCountError` on Laravel 11.
- **Laravel 11: `<x-filamentcraft::layout>` without a `:site` prop works.** Laravel 11 fills a missing `:site` prop with an empty, unsaved `Site`, so the layout skipped the bound or resolved site and failed with "Attempt to read property "id" on null". An unsaved site now counts as not passed.

### Upgrade

- **To turn the MCP server on**, run `composer require laravel/mcp` (1.1.2 or newer, Laravel 11.47 or newer), add `->mcp()` to the panel's plugin, and run `php artisan filamentcraft:upgrade` to create the `filamentcraft_mcp_connections` and `filamentcraft_mcp_activity` tables. `laravel/mcp` is optional, so `composer update` doesn't pull it in.
- **Laravel Boost 1.x** pins `laravel/mcp` 0.x, which the MCP server doesn't speak. Update both with `composer require laravel/mcp laravel/boost:^2.9 -W`. `php artisan filamentcraft:doctor` names the version it found.
- **Screenshots** need a renderer: `composer require spatie/browsershot` with Puppeteer, or the Cloudflare driver. Without one, `screenshot_page` stays hidden.

## [1.42.18] — 2026-12-09

No upgrade command is needed.

### Fixed

- **The header section's Stick to top works on its own.** With the theme's **Sticky on scroll** off, a header section set to **Stick to top on scroll** scrolled away with the page, because the page chrome around it was exactly as tall as the header. The header now stays pinned, and so does **While pinned › Show on scroll up**. The announcement bar still scrolls away unless the theme pins it. With the theme setting on, nothing changes. (#359)
- **A white-label storefront's site script no longer names `FilamentCraftIslands`.** With `storefront.prefix` set, the renamed site script reads its islands from `window.<Namespace>Islands` (for example `window.SewIslands`), so the bundle carries no FilamentCraft name at all. Island bundles that push to `window.FilamentCraftIslands` keep working: on sites with an islands entry, the page adds a small inline script that links the two names, with your CSP nonce. (#371)

### Upgrade

- White-label storefronts: run `php artisan filamentcraft:storefront-assets` on deploy to rebuild the renamed bundle; `filamentcraft:doctor` flags it until you do.

## [1.42.17] — 2026-12-06

No upgrade command is needed.

### Fixed

- **Self-hosted fonts work when uploads live on S3 or a CDN domain.** Fonts were copied to the uploads disk and linked from there, so with uploads on another domain the browser blocked the font files (no CORS header) and the storefront fell back to a system font. The new `filamentcraft.fonts.disk` setting (`FILAMENTCRAFT_FONTS_DISK`) sends the copies to a disk of their own; set it to `public` (or any disk on the storefront's own domain). Left empty, fonts stay on the uploads disk as before. `php artisan filamentcraft:doctor` now checks the fonts disk exists and, for `public`, that `storage:link` has run. See [Self-hosting fonts](/guide/inputs/font). (#369)
- **The white-label prefix rewrite no longer drops out of the `web` group.** It was pushed onto the router only, so as soon as anything appended middleware through the HTTP kernel (Laravel Boost does, and so does `bootstrap/app.php`), the kernel rewrote the router's groups and the storefront went back to rendering `fc-`. It is now registered on the kernel as well, once the kernel is built. Hosts that added it to `web` by hand can drop that line or keep it; it is never added twice. (#370)

## [1.42.16] — 2026-12-05

Existing pages render exactly as before; every new option starts off. No upgrade command is needed.

### Added

- **Show a section on phones only or desktop only.** Every section has a **Visibility** panel with **Show on: All devices / Phones / Desktop**, next to Schedule. It is CSS at the 768px breakpoint (tablets count as desktop), so page caching is unchanged. In the editor a section hidden at the current preview width turns into a slim strip with a **Preview on phone** / **Preview on desktop** button instead of disappearing, and the section list dims it with an eye-slash. Header and footer regions don't have the option. Turn the panel off with `filamentcraft.sections.device_visibility`. (#299)
- **Show whole product images.** Theme settings › Boxes › **Product images** chooses between **Fill the frame** (today's crop) and **Show whole image**, which fits the full photo on an **Image background** colour (white by default). It covers product cards, the product gallery and its thumbnails, and cart and checkout thumbnails; overlay cards keep filling the frame. The setting ships with the built-in Studio theme; a custom theme adds `EnumButtons::make('product_image_fit')->enum(ProductImageFit::class)->cssVar('--fc-product-img-fit')->default('cover')->required()` and `Color::make('product_image_bg')->cssVar('--fc-product-img-bg')->default('#ffffff')->visibleIf(['product_image_fit' => 'contain'])`. (#286)
- **Product carousel as a grid.** The product carousel's **Style › Layout** switches between **Carousel** and **Grid**, with desktop **Columns** (2, 3 or 4) and **Columns on phones** (one or two), the same grid as the product listing. (#347)
- **Gallery slider with text per slide.** Gallery has a **Slider** layout: one slide at a time with dots, the photo and a text panel stacked on phones and side by side from 768px. Each image takes a **Heading**, **Text** and **Button label** next to its link. A new **Ideas Slider** preset starts you off. (#352)
- **Heading colour in colour schemes.** Each colour scheme has an optional **Headings** colour, for example copper headings on near-black. Left empty (**Same as text**) headings keep the scheme's text colour, and headings over photos and coloured tiles keep their light text. A heading colour set by a theme can be changed per site but not cleared back to the text colour. (#257)

### Upgrade

- **Theme settings hidden by `visibleIf` no longer write their CSS variable.** A custom theme that used `visibleIf` only to tidy the panel, and still read the hidden setting's `cssVar` in CSS, should drop the `visibleIf` or read the variable with a fallback. Built-in themes are unaffected.
- `visibleIf` now also accepts a list: `->visibleIf(['layout' => ['grid', 'masonry']])` shows the setting when the value is any of them.
- An `EnumButtons` marked `->required()` renders as a radio group that can't be cleared, without a required asterisk.

## [1.42.15] — 2026-12-05

### Fixed

- **Two sites can keep media files of the same name.** `MediaLibrary::register()` returned `null` for a file when any other site's pages, regions or shared sections mentioned a file with the same name in a different folder, so a host that registers its own paths (a seeder, an import) lost images on the second site. The library now compares the full path. A file another site really uses is still refused. (#366)

## [1.42.14] — 2026-12-05

Nothing changes until you switch something on. No upgrade command is needed.

### Added

- **Full-width buttons on phones.** Theme settings › Buttons has a **Full-width buttons on phones** switch for the whole site, and the Hero, Store hero, Call to action and Countdown sections have **Buttons on phones** in their Look panel to turn it on or off for one section. Below 640px each button in the row then takes the full width, stacked. Off by default. Custom sections opt in by adding `fc-btn-row` to their button row; see [Look knobs](/guide/custom-sections#look-knobs). The switch ships with the built-in Studio theme; a custom theme adds it with `Checkbox::make('button_mobile_full')->cssVar('--button-mobile-min')->cssValues('100%', '')`, and the per-section option works with any theme. (#348)
- **A supported list of selectors for Custom CSS.** [Stable CSS selectors](/guide/theming/css-selectors) lists the classes, data attributes and CSS variables Custom CSS can rely on, including how they behave on a white-label storefront. Renaming or removing one is announced under **Upgrade**; anything not listed is internal. (#351)

## [1.42.13] — 2026-12-05

### Added

- **Open the editor on a panel.** `?panel=themes` (or `sections`, `media`, `history`) opens that rail panel on load, and `?preset=bold` opens Themes previewing that preset, one click from **Apply theme**. `EditorUrl::to($site, open: EditorPanel::Themes)` and `EditorUrl::to($site, preset: 'bold')` build the links, so a host app's own look picker can send people straight to a preview. Unavailable panels and unregistered or Brand Kit-blocked presets are ignored; the older `?history` link still works. See [Theme presets](/guide/theming/theme-presets#deep-link).

## [1.42.12] — 2026-12-04

Existing headers and footers render exactly as before; every new option starts off. No upgrade command is needed.

### Added

- **Three more header layouts.** **Centered: logo above the menu** puts the logo in the middle of the first row and the menu centred on a row below (#335). **Two rows** keeps the logo, a centre slot and the actions on top and gives the menu its own row; fill the slot with the new `HeaderCenter` render hook (#287). **Logo in the middle, menu on both sides** splits the menu around a centred logo (#255). The existing **Centered** option keeps its one-row look and is now labelled **Menu centered (one row)**. See [Header layouts](/guide/built-in-sections#header-layouts).
- **Logo in the middle on phones.** **Layout on phones** puts the menu button first, the logo in the middle and the actions at the end (#297).
- **Header that shows on scroll up.** With the header pinned, **While pinned › Show on scroll up** hides it while visitors scroll down and brings it back as soon as they scroll up, reach the top or tab into it. It stays put while a menu is open, skips the slide under reduced motion, and never hides in the editor (#337).
- **Dropdown style.** **Dropdown corners**, **Dropdown shadow** and **Dropdown border** style the menu dropdowns and the language menu, so square dropdowns can sit next to rounded buttons. Your own dropdowns can read `--fc-dropdown-radius`, `--fc-dropdown-shadow` and `--fc-dropdown-border-width` (#317).
- **Highlighted menu items.** A nav link or dropdown can be highlighted in the accent colour or as a pill, for a sale or a new collection, on desktop and in the phone menu. Host menus pass `highlight:` to `MenuItem` (#292).
- **Collapsible footer columns on phones.** **Collapse columns on phones** turns each headed footer column into an accordion below 768px; on larger screens every column stays open (#296).

## [1.42.11] — 2026-12-04

### Added

- **Add your own settings to a built-in section.** `FilamentCraftPlugin::sectionSettings(HeaderSection::class, fn (?Site $site) => [...])` adds settings to that section's panel without subclassing it, under a **More settings** group unless your list starts with its own `Group`. Ids must start with `host_`; one that doesn't, or that repeats an id, is reported and skipped. Values are saved with the section, survive presets, export and import, and reach your render hooks as `$section->settings->get('host_…')`. A `Records` setting works here too. See [Add settings to a built-in section](/guide/customizing-built-in-sections#add-settings-to-a-built-in-section). (#333, #320)
- **Colour schemes have a display name.** The scheme editor has a **Name** field, and the colour panel shows the name instead of the slug. Themes and theme presets can ship names, one per language, with `scheme_names`. The slug and every stored scheme choice stay the same. See [Naming schemes](/guide/theming/color-schemes#naming-schemes). (#334)

### Fixed

- **Hero accent colour keeps the button label readable.** With **Use accent colour** on, a button whose label would drop under 3:1 on the accent (white on a white accent, for example) now gets a black or white label. Buttons that were already readable render exactly as before. (#349)
- **Add in a Records list uses the form's defaults.** The Add modal now starts from the host form's `->default()` values; before, every field started empty. (#341)

## [1.42.10] — 2026-12-04

### Added

- **Columns on phones for Product listing.** Pick one or two products per row on phones, as Category grid already allows. One stays the default.

### Changed

- **Empty product carousels and category grids are left out of live pages.** A store with no products yet no longer shows a heading over nothing. The editor still shows the empty-state hint.
- **"Top rated" sort only when something is rated.** Product listing hides the option while no product in the results has a rating.

### Fixed

- **Fonts stay loaded after a short outage.** When the Bunny Fonts list could not be fetched, the four-font fallback was cached for a day, so any other theme font loaded no stylesheet until then. The fallback is now kept for five minutes.
- **Prices in Pricing and stats keep their punctuation tight.** Tabular figures spread "£3.5k" and "£24,000" apart in some fonts; numbers now use the font's own spacing.
- **"Most popular" badge padding.** The Pricing badge text touched the edges of its pill and could wrap.
- **Product listing sort on phones.** The sort options scroll in one row instead of squeezing into two-line pills.
- **Theme presets no longer look customized right after they are applied** when a preset sets a theme setting to its default value.
- **`filamentcraft:doctor` with tenant routes** no longer warns about SEO files when the app serves its own `/sitemap.xml` and `/robots.txt`.

### Docs

- Starter kits: every kit now ships its own theme presets. Updated for the new Northbay, Kiln Street and Stallhouse looks, glaze variants, the shop-type sign-up and the look picker in the React, Vue and Livewire kits.

## [1.42.9] — 2026-12-03

### Added

- **Edit your own records without leaving the editor.** A new `Records` setting lists records from a source your app registers with `FilamentCraftPlugin::recordSources()`, one row per record with a status badge. **Edit** and **Add** open your own Filament form in a modal over the editor, and the preview refreshes after saving. `EloquentRecordSource` covers one Eloquent model scoped to the site; implement `RecordSource` for anything else. Saves write your table straight away and are not part of the page draft. Sections with a `Records` setting are not fragment-cached. See [Host records](/guide/host-records). (#341)

### Fixed

- **Rich-text links to a page that was deleted or became a variant.** They now keep their stored link when that path on the same site still opens a published page (for example a dynamic page that took over the URL). Otherwise they show as plain text, as before. (#346)

## [1.42.8] — 2026-12-02

### Fixed

- **Self-hosted fonts copy in one visit.** With `fonts.self_host` on, the first visit that needs a new font now downloads its files in parallel and lifts PHP's time limit for the copy, so a family with many files no longer stops half-copied at the 30-second limit. A family left half-copied by an earlier version finishes on the next visit and only fetches the missing files. Running `php artisan filamentcraft:fonts` on deploy still copies every font ahead of time.
- **White-label storefronts no longer show the package's class name.** Interactive sections (newsletter, forms) wrote `FilamentCraft\Sections\Data\SectionData` into the Livewire snapshot in the page source. The snapshot now carries only the section's data.

## [1.42.7] — 2026-12-01

### Upgrade

Run `php artisan filamentcraft:upgrade`; it adds the `filamentcraft_template_slugs` table. Until then nothing changes and the new fields stay hidden. If you route locale-prefixed URLs yourself, pass the locale to `PublicSiteController::show($request, $path, $locale)` (or call `TemplateResolver::resolveWithContext($site, $path, $locale)` and redirect to `canonicalPath` when it is set). URLs your `localeUrlsUsing()` closure returns get the right slug for each language automatically; `FilamentCraft::localizedPath($site, $path, $locale)` does the same translation when you build page URLs yourself.

A banner Store Hero that already has perks now shows them.

### Added

- **A slug per language for pages.** On a site with more than one language, Page settings (and the Templates resource) has a **URL in other languages** group with one slug per language. A language left empty keeps the page's own slug, so existing sites are unchanged. The storefront serves the page under the slug for the visitor's language and redirects the other languages' slugs, and old slugs when **Redirect the old URL** is ticked, to it: a 301 when the URL names the language, a 302 when only the visitor's remembered language does. Canonical, hreflang, the sitemap, breadcrumbs, the `<x-filamentcraft::locale-switcher>` component and links to pages in menus, link settings and rich text use the localized slug. Exports and imports carry it. A slug already used by another page in any language is rejected. (#303)
  - Links you saved keep the page's own slug, so renaming a localized slug never rewrites content.
  - The header's built-in language switcher stays cacheable: it links to `?locale=`, and the redirect lands the visitor on the localized slug.

### Fixed

- **Store Hero shows its perks in every layout.** The banner layout now shows perks as a centred row below the buttons, so a banner hero that already had perks (including the built-in **Bold** preset) now shows them. Images 2 and 3 are offered only in the collage layout, the one that shows them; anything you uploaded is kept if you switch back. Perks with an empty label are skipped. (#339)
- **Articles offers the column count only in the grid layout.** The featured layout has its own fixed arrangement, so the setting is hidden there.

## [1.42.6] — 2026-11-30

### Security

- **Imported sites can no longer reach files outside their own form uploads.** A site import could carry submission file entries pointing anywhere on any disk; opening the submission downloaded that file and deleting it removed the file. Imported submissions now drop file entries, and a submission only lists or deletes files inside its own site's form upload folder.
- **Storefront forms stay bound to their own site.** A visitor could re-point a Form, Contact or Newsletter section at another site over a Livewire update and file submissions (and notification emails) into that site's inbox. The section a storefront Livewire component runs on is now locked.
- **Shipping signatures cannot be replayed as legacy ones.** A crafted cart store name let a current signature pass the pre-1.41 check, keeping one shop's shipping terms valid forever on any catalog.
- **Livewire sections are never fragment-cached.** With a tag-capable cache (Redis, Memcached) the first visitor's component snapshot, including their full page URL and query string, was served to everyone for the cache lifetime.
- **The editor site switcher lists only your own sites.** A new tenant without a live site could see the names of another owner's sites in the dropdown.

### Fixed

- **Checkout tells shoppers why it sent them back.** Sold out, empty cart, expired shipping terms and refused orders now show their message on the checkout page; a failed add shows on the product page.
- **Prices with a thousands separator.** `1,500` or `10.000` in a shipping or free-shipping setting is read as one thousand five hundred / ten thousand, not 1.50 / 10.00.
- **Removed products no longer haunt the cart.** The cart badge and the empty-cart check ignore lines whose product or variant is gone.
- **Deleting the homepage keeps `/` working.** The editor now promotes a published page that is not a variant, as the admin panel does, instead of the next page by id.
- **Discard always asks first**, since it also rolls saved, unpublished work back to the published version.
- **Hidden sections stay hidden** when you save them as shared or detach them again.
- **Checkout and order confirmation show the variant** of each line.

## [1.42.5] — 2026-11-29

### Added

- **Self-hosted catalogue fonts.** Set `filamentcraft.fonts.self_host` (`FILAMENTCRAFT_FONTS_SELF_HOST=true`) and the storefront serves catalogue fonts from the uploads disk instead of fonts.bunny.net, so a page makes no third-party font request. Each font is copied once (its CSS and woff2 files, weights 400–700) the first time a page uses it, after the response is sent; `php artisan filamentcraft:fonts` copies every site's theme fonts up front. The copies keep `font-display: swap`, and the page preloads the heading font. Off by default, so nothing changes until you turn it on. (#302)

## [1.42.4] — 2026-11-28

### Upgrade

No action needed. With the default `filamentcraft.storefront` keys the storefront output is unchanged; if you set them, add `php artisan filamentcraft:storefront-assets` to your deploy (`filamentcraft:upgrade` runs it).

A hero with no slides renders exactly as before. Because the hero now has two block types (proof points and slides), its blocks panel shows one mixed list with an **Add block** menu instead of a single proof-point list.

### Added

- **Exit button in the editor topbar.** A back-arrow button at the start of the top bar takes people back to the page they opened the editor from (only pages on your own domain; the editor itself and sign-in pages are skipped). With no earlier page it goes where **All pages** goes. Choose the destination with `editorBackUrlUsing(url or fn (Template $template, ?string $previousUrl), label)`, or link into the editor with a `return` query parameter. Its label (default **Exit**) shows as a tooltip and to screen readers; the arrow flips in right-to-left layouts, and leaving with unsaved changes still asks first. (#318)
- **White-label storefront.** Set `filamentcraft.storefront.prefix` (for example `sew`) and the live storefront ships `sew-` classes, `data-sew-*` attributes, `--sew-` CSS variables, `<sew-island>`, `sew:` browser events, `/sew/cart/*` cart URLs and `sew-section.*` Livewire aliases, with `site.css` and `site.js` served from `/assets/sew/`. `namespace` and `assets_path` override the derived names; `assets_path` alone just moves the two files. The new `filamentcraft:storefront-assets` command writes the renamed bundle, and `filamentcraft:doctor` fails when it is missing or out of date. The editor canvas and preview routes keep `fc`, and so do your saved content and exports. (#278)
  - Your own stylesheets and scripts are not rewritten, so host rules that target `.fc-*` need the new prefix.
  - Island bundles keep pushing to `window.FilamentCraftIslands`.
  - The licence watermark and the bundled preset image URLs (`/images/filamentcraft/…`) keep their names.
  - Changing the prefix resets visitors' saved colour-scheme choice once.
- **Hero slideshow.** Add two or more **Slide** blocks to a hero and it becomes a slideshow. Each slide can set its own image, heading, text and button; an empty field falls back to the hero's own. A new **Slideshow** group turns on autoplay (3 to 15 seconds per slide) and shows or hides the arrows and dots. Autoplay pauses on hover and focus, has a pause button, and never runs for visitors who prefer reduced motion or inside the editor. Picking a slide in the editor sidebar scrolls the canvas to it. (#251)

## [1.42.3] — 2026-11-27

### Fixed

- **Back button in the colour scheme editor on wide screens.** When the settings panel is docked, opening a scheme from Settings → Colors now keeps the back arrow, so you can return to the settings list instead of being stuck on the scheme. ([filamentcraft/filamentcraft#24](https://github.com/filamentcraft/filamentcraft/issues/24))

## [1.42.2] — 2026-11-27

### Added

- **Larger editor for link lists.** Items that hold a link list (footer link columns, header dropdowns) get an **Open in larger editor** button. It opens a wide slide-over where each link is one row (label, link), so long menus no longer need several screens of scrolling. **Save changes** applies once; Cancel discards. (#194)

## [1.42.1] — 2026-11-26

### Upgrade

No action needed. The new settings (Show colour swatches, Sticky gallery) default to off, and existing string `variants` keep working. Custom product card views receive a new `showSwatches` variable. The product page gallery now shows at most 8 images.

- Legacy string-variant cart lines whose variant the host renamed or removed are now dropped from the cart (they used to be charged at the base price).
- If you published the product detail view with `--copy-view`, iterate `$product->variantList()` (each `VariantData` has `key`; use `$product->variantLabel($key)` for the text) instead of echoing `$product->variants` entries, which can now be `VariantData`.
- On product cards, products with variants (structured or label-only tiers) show a **Choose options** link instead of the quick-add button.

### Added

- **Product options, variants and swatches.** `ProductData` takes `options` (`ProductOptionData`, `ProductOptionValueData`, `ProductOptionDisplay`), structured `variants` (`VariantData` with its own price, compare price, stock and image) and `swatches` (`ProductSwatch`). The product page shows a picker that swaps price, stock and image, works without JavaScript, and posts `options[...]`. Cart and checkout price each line with `priceFor()` server-side, a stale variant drops out of a session cart, and order lines carry `variant_key`. (#190)
- **Colour swatches on product cards.** A **Show colour swatches** toggle on Product listing and Product carousel (off by default) shows up to five swatches and a `+N` link. [22]
- **Stable product page components.** `<x-filamentcraft::product.gallery>`, `<x-filamentcraft::accordion>`, `<x-filamentcraft::accordion.item>` and `<x-filamentcraft::tabs>`, with a **Sticky gallery** toggle on Product page. [29a]
- **Live preset thumbnails.** The preset picker renders each preset in an iframe with your site's theme, fonts and catalog. `Preset::thumbnail()` shows a fixed image instead. (#193)
- **Own-checkout docs.** Returning your own route from `url('checkout')` skips the built-in checkout, and a test now guards the Cart section's checkout link. The payment hand-off through `OrderResult::redirect()` was already shipped. (#192)

### Changed

- The product page gallery shows at most 8 images so every thumbnail selects its image (the radio CSS stopped at 5).

### Fixed

- A selected sold-out size now reads as an outlined, struck-through pill instead of faint white text on grey, and a sold-out colour swatch dims its colour but keeps its ring.
- The empty variant message no longer leaves a gap between the option picker and the quantity row.
- A card swatch with no link and no image is a plain colour dot instead of a button that does nothing.
- Live preset thumbnails start loading as soon as the picker opens and show a visible placeholder while they load.

## [1.42.0] — 2026-11-25

### Upgrade

Run `php artisan filamentcraft:upgrade`, then migrate. It publishes
`create_filamentcraft_shared_sections`, `add_variant_of_to_filamentcraft_templates` and
`add_source_to_filamentcraft_media`. Until you do, the site and editor keep working; shared
sections and variants stay switched off.

### Changed

- **Out-of-range slider values snap to the nearest end.** A stored Range value outside its
  slider (typed into the number box, imported, or from an older schema) used to fall back to the
  setting's default; it now becomes the slider's minimum or maximum. A 2px body size on a 15–20px
  slider renders at 15px instead of the default 17px. [51]
- **The default-language canonical follows your `localeUrlsUsing()` resolver.** With a custom
  resolver, the canonical and hreflang URL of the default language now come from it (with
  `$isDefault = true`) instead of the page's base URL. A resolver that returns `null` for the
  default language keeps the old URL. [72]
- **`revisePageFromBlueprint()` keeps page settings.** A full revise no longer drops the page's settings (colour scheme and the like).

### Added

- **Features on phones.** A **Columns on phones** choice (one or two), an **Icon style** (tile,
  large without a tile, or solid on the primary colour) and **Centre the items** for centred
  sections. Existing sections keep one column, tiled icons and start-aligned items. [52]
- **Category grid on phones.** The same **Columns on phones** choice; the tile shape follows the
  existing **Image ratio** look setting. [58]
- **Header icon size.** Separate desktop and phone sizes (16 to 32px, default 20px) for the menu
  and close icons. Icons added through the header render hooks can follow it with
  `class="fc-header__icon"` or `var(--fc-header-icon-size)`. [75]
- **Category menus up to five levels.** Levels four and five show as nested lists in the mega
  menu and the phone menu. [73]
- **Solid sticky header.** **Background while pinned** offers Glass (the current look) or Solid.
  Hosts can also set `--fc-header-sticky-opacity`. [74]
- **`RecordSeo` `locales`.** A dynamic page's `seo()` hook can list the languages a record is
  translated in, and hreflang skips the others. [78]
- **`ThemePresetTester::forSite()`.** Names the site `assertStrict()` reads host menus from. [57]
- **Page and record links in rich text [38].** The link button in a rich-text editor opens the same
  picker as link fields: pages, your `LinkSource` records and a free URL. The link stores a
  reference (`data-fc-ref`) and shows the target's current address, so renaming or moving a page
  keeps it working. A link to a draft or deleted page is plain text on the live site, and every address still
  goes through `resolveLinkUsing()`. Implement `ResolvesLinkReference` on a `LinkSource` to make its
  records resolvable.
- **Product and category links that follow slug renames [38].** Set the optional `id` on
  `ProductData` and `CategoryData` and implement the new optional `FindsRecordsById` contract on
  your `Storefront` or `Catalog`; rich-text links to those records then resolve by id. Nothing
  changes for stores that do neither.
- **Shared sections [25].** **Save as shared section** turns a section into one you place on many
  pages and regions from the **Shared** group of the add-section picker. Edit it once, save, and it
  is live everywhere, with a usage notice, **Detach** and delete blocked while it is used. It works
  on dynamic templates and variants, respects hidden and scheduled inner sections, and travels in
  site exports as `shared_sections.json`. `SharedSection` is swappable via
  `filamentcraft.models.shared_section`.
- **Alternate templates per record [24].** `DynamicTemplateDefinition::templateSlug()` takes a
  closure `(RenderContext $context, Site $site): ?string` with a required `fallbackTemplateSlug()`.
  Variants are made with **Duplicate as variant** in the editor and have no public address.
  `DynamicTemplateRegistry::variants()` and `definitionForSlug()` read them, `filamentcraft:doctor`
  warns about unknown definitions, and export and import carry `variant_of`.
- **Draft API: edit pages, sections and regions from code.** `SiteEditor::for($site)->pages()` lists pages and `->page($page)` opens a draft with `sections()`, `section()`, `schema()`, `addSection()`, `updateSection()`, `moveSection()` and `removeSection()`; `PageDraft::save()` keeps it as a draft and `PageDraft::publish()` goes live. `->region()` does the same for the header, footer and announcement bar, which go live on save. A draft changed by someone else throws `StaleDraft` unless you pass `force: true`, and `SiteEditorSaved` fires after each save. See [Draft API](/guide/draft-api).
- **`SiteEditor`: create and revise pages from code.** `SiteEditor::for($site)` adds a draft page from a registered blueprint or a spec array, `revisePage()` saves a spec as a new revision of an existing page, and `revisePageFromBlueprint()` does the same from a blueprint, all with warnings, a `strict` mode and a `PageDraftResult`. Nothing publishes until you call `publishHead()`. See [Creating Pages from Code](/guide/pages-from-code).
- **`revisePageFromBlueprint()` without a blueprint, one locale at a time.** The blueprint defaults to the page's own, and `locales:` replaces only those languages while the others and the page settings stay untouched, so a new language can be seeded from a `SiteLocaleAdded` listener. See [Creating Pages from Code](/guide/pages-from-code#one-locale-at-a-time).
- **Structured warnings.** Errors and warnings from `SiteEditor` are `SpecIssue` objects with a `SpecIssueCode`, a `path` and a `message`, so a connector can hand them straight back to a model. `InvalidPageSpec::messages()` and `warningMessages()` keep the plain strings. See [Draft API](/guide/draft-api#warnings-and-strict-mode).
- **Generate a whole site from a brief on the queue.** `SiteGenerator::queue($site, $brief)` returns a run id and writes every page as a draft in a self-queuing job, firing `SiteGenerationStarted`, `SiteGenerationPageCompleted`, `SiteGenerationFinished` and `SiteGenerationFailed`. The palette and theme apply only when the last page is done, and `SiteGenerator::run($id)` reads progress. See [AI Assistant](/guide/ai-assistant#generate-a-site-from-code).
- **Reference screenshot in the AI brief.** On providers that read images (Gemini, OpenAI, Anthropic) the brief step takes an optional screenshot (JPEG, PNG or WebP, up to 4 MB). Planning a single page sends it to the page and design planners (layout, mood, colours); planning a whole site sends it to the design planner only (mood, colours). The site plan and section writing never see it, and the model is told never to copy text or images. It is an upload, never a URL, never stored in the media library, and deleted after planning, so a design retry runs without it. See [AI Assistant](/guide/ai-assistant#reference-screenshot).
- **Image sources in the media picker.** A source implementing the `ImageSource` contract and registered with `FilamentCraftPlugin::imageSources()` adds a tab beside the library: search on submit, thumbnails with a credit line, "Load more", and one click to use a result. Picks land in the field like a library pick, and external images keep their credit. See [Image Sources](/guide/image-sources).
- **Built-in stock photo source.** `UnsplashImageSource` adds a Stock photos tab backed by the Unsplash API: set `FILAMENTCRAFT_UNSPLASH_ACCESS_KEY`, register it with `imageSources()`, and picked photos are hotlinked with their credit and a queued download ping. The key stays on the server. `showImageCredits(false)` turns off the credit line on pages. See [Image Sources](/guide/image-sources#stock-photos-unsplash).

### Fixed

- **Phone menu under a sticky header.** A long menu now scrolls on its own instead of running
  off the screen. Both sticky toggles now say that the header stays pinned while either is on. [48]
- **Mega menu at the right edge.** A wide dropdown shifts back inside the window, and a tall one
  scrolls instead of running past the bottom. [49]
- **Product card frame.** The frame and its hover ring now run around the image too. [59]
- **Category product count.** "1 product" / "12 producten" with proper singular and plural
  forms in every language. [50]
- **New sections in the site's language.** Sections added from the editor take their default
  text in the language being edited. The cart, checkout, category grid, product carousel,
  product detail, product listing, image with text, newsletter, comparison, banner and pricing
  plan copy is now translated, and the settings panel no longer marks such a fresh section as
  changed. [47]
- **Store hero buttons** are centred under centred banner text. A button radius typed above the
  slider's range is kept (up to 32px) instead of falling back to 4px; any out-of-range slider
  value now snaps to the nearest end. [51]
- **Countdown on phones.** The four tiles share one row from 320px. [69]
- **Strict preset checks** accept a header or footer pinned to a scheme the preset authors
  itself, and validate host menus without a current site. [56] [57]
- **Default-language hreflang** asks a custom `localeUrlsUsing()` resolver too, so per-language
  slugs no longer point at a redirect. [72]
- **Sitemap languages.** With a custom `localeUrlsUsing()` resolver, editor pages are listed in
  every site language with their hreflang links. The resolver is called inside a request for
  each page, so read the page through `request()` or the `Request` facade. [77]

## [1.41.30] — 2026-11-15

### Added

- **`filamentcraft-theme-presets` agent skill.** Builds one theme preset or an enum-driven set end to end, exports a site as a preset, captures card screenshots, and checks the result with `assertStrict()` and `filamentcraft:presets --strict`. It ships templates, a Playwright capture script and a verify script. The preset parts of `filamentcraft-theming` moved into it.

## [1.41.29] — 2026-11-14

### Upgrade

No action needed: existing presets register, validate and apply as before. To catch silent
mistakes in your own presets, swap `assertValid()` for `assertStrict()` in their tests or run
`php artisan filamentcraft:presets`.

### Changed

- The Themes panel reads each registered preset's `style()` once per render instead of once per preset card.

### Added

- `ProvidesThemePresets`: one class (for example one driven by an enum) registers every preset it returns, from discovery or `->themePresets([...])`. A discovered preset class that needs constructor arguments is now skipped with a log warning instead of failing boot.
- `filamentcraft:presets {preset?} {--json} {--strict}` lists registered theme presets with their problems and strict warnings; `filamentcraft:doctor` reports them under a new Theme presets group.
- `ThemePresetTester::assertStrict()` and `ThemePresetValidator::warnings()` flag unregistered sections, missing section presets, unknown setting and block ids, pinned header/footer schemes, empty regions, `heading_font` without `default_font` and style keys the theme lacks, in every preset locale. `assertRendersEveryLocale()` renders each page in each locale.
- `BlueprintSection::for()`, `set()` and fluent setting calls (`->heading('x')->ctaLabel('Go')`) merge settings onto a preset; `requestedPreset()` and `presetMissing()` report a `fromPreset()` slug that did not match.
- `filamentcraft:sections --json` lists hidden presets under a new `hidden_presets` key; `presets` now includes presets added with `addPresets()`.

### Removed

- The unused `primary_url` setting from the Store hero presets and defaults (stored sites are unaffected).

## [1.41.28] — 2026-11-13

### Added

- **Per-visitor menu visibility.** `menuAudiences()` names visitor groups, header links,
  dropdown links and the header button get a **Show to** field, and `menuItemVisibleUsing()`
  decides per request. Hidden items are never rendered, and the header and footer skip fragment
  caching while the hook is set. [19]
- **Render-time link resolver.** `resolveLinkUsing()` rewrites stored links as they render
  (page links, link lists, menus, header links), so a record URL that moved shows its current
  address without a redirect or a content rewrite. Links to hidden pages stay hidden.
  `PageLinkRewriter::rewrite()` is now documented public API. [21]
- **Custom code policy.** `allowCustomCode(html:, scripts:, siteCss:)` (booleans or per-site
  closures) and the `allow_custom_html` / `allow_custom_scripts` config keys let a host give
  tenants HTML and CSS without JavaScript. `allow_custom_code` stays as the alias for both. [2]
- **Site-wide custom CSS.** A Custom CSS field in the theme's General settings, output after the
  design tokens. Hosts opt in with `allowCustomCode(siteCss: true)`; values that try `@import`,
  `expression(` or a `</style>` breakout are dropped. [2]
- **AI usage hooks.** An `AiUsageRecorded` event, `aiUsageLabel()` to reword or hide the
  assistant's usage line, and `aiPreflight()` to refuse a call before it reaches the provider,
  for hosts running their own credit balance. [20]
- **`RobotsTxt::rulesUsing()`** adds `Allow`, `Disallow` and `Crawl-delay` lines per site. [27]
- **`homeUrlUsing()`** sets the header logo's home address per site and locale. [logo]
- **Image with text** body is now rich text (paragraphs, lists, links, bold). [40]
- **Guide: build your own theme presets**, covering the preset engine, a workflow for a set of
  presets with screenshots, turning an AI-generated site into a preset, and building presets
  with Claude Code through the agent skills.

### Fixed

- **The header logo links to the homepage.** It linked to the current page (`/cart` on the
  cart). It now follows the site's homepage URL, stays inside the tenant prefix on
  `Route::filamentCraftTenant()` sites, and no longer follows `localeUrlsUsing()`. [logo]
- Plain-text Image with text bodies keep their line breaks in the editor and live preview. [40]
- Empty card titles in Features, Pricing, Stats and Timeline are hidden like the other sections.
- A per-section font on a header or footer section now loads its stylesheet.
- The header and footer regions are read once per page render.
- Dutch AI brief copy now asks "Waar gaat je bedrijf over?". [nl]

### Upgrade

Run `php artisan filamentcraft:clear-cache` after updating so cached headers pick up the new
logo link.

## [1.41.27] — 2026-11-11

### Breaking

- **The header root is now a `<header>`.** The built-in header renders `<header data-fc-header>`
  instead of `<div data-fc-header>` so assistive tech finds the banner landmark. Host CSS or
  JS targeting `div[data-fc-header]` must use `[data-fc-header]`.

### Added

- **Page hooks.** `FilamentCraftPlugin::pageHook(PageHook::…, fn (Site $site) => …)` fills
  `BodyStart`, `ChromeTopStart`, `ChromeTopEnd` and `BodyEnd` in the page shell, for site-wide
  notices (a holiday banner under the header) without copying a view. Never cached, and left out
  of the editor canvas. [30]
- **Header logo size.** Logo height on desktop and phones (24 to 96px, default 32px) and a
  **Show brand name next to the logo** toggle. [36]
- **Logo cloud size.** Small, medium (default) or large logos; a row with fewer logos than
  columns is now centred. [34]
- **Footer image and rich text blocks.** New `image` (with link and size) and `rich-text` blocks,
  and every footer block can be set to show under the previous column, so several images form a
  logo row. [29b]
- **Footer text links.** E-mail addresses and phone numbers in footer text become `mailto:` and
  `tel:` links. [33]
- `RecordSeo(exactTitle: true)` uses a record's SEO title as written, without the site suffix. [17]

### Changed

- The header's desktop and phone menus are lists (`<ul>` / `<li>`), and the phone menu has its
  own `Menu` label so the two navigations are told apart. [18]

### Fixed

- Pages 2 and up of a paginated record keep `?page=N` in their canonical URL when its `RecordSeo` sets `paginated: true`. [28]
- Sections in the header and footer now use the site's heading font and type scale. [35]
- A section whose title is left blank no longer prints an empty `<h2>` (Features, CTA, Gallery,
  Pricing, Stats, Team, Testimonials, Timeline and the other titled sections). [35]
- Headings inside rich text use the site's heading font. [37]
- Long words and addresses wrap inside footer columns instead of overflowing. [33]

### Upgrade

- Run `php artisan filamentcraft:clear-cache` after updating so cached headers and footers pick up
  the new markup.

## [1.41.26] — 2026-10-29

### Added

- **Type on the canvas.** Click a heading, label or paragraph in the editor preview and type.
  Enter or clicking away saves it, Shift+Enter adds a line break in multi-line fields, and Escape
  cancels. The sidebar stays where you left it, each edit is one undo step, and it works for
  blocks, custom sections and the header and footer, in every language. Set
  `filamentcraft.editor.inline_text` (`FILAMENTCRAFT_EDITOR_INLINE_TEXT`) to `false` to turn it off.
- **Ask AI from the canvas.** When the AI assistant is available, each section's toolbar in the
  preview has a sparkle button: say what to change, press Enter, and the assistant edits that
  section and closes once it's applied.
- **Empty pages start on the canvas.** A page, header or footer with no sections shows
  **Add section** in the preview, plus **Generate this page with AI** when the assistant is
  available. Visitors never see it.
- **Copy in every language.** Blueprints, starter sites and theme presets now seed each site
  language with that language's copy. Each language is built with it active, so text written with
  `__()` comes out translated: a new `nl` site opens in Dutch, and applying **Full theme** from the
  Arabic editor no longer turns the English pages Arabic.
  When a preset builds page slugs from translated names, a page is matched to the same position in
  the other language's list only if both have the same sections; otherwise it keeps its own copy.
- **`LocalizedBlueprint`** (`sectionsForLocale()`) and **`BlueprintRegion::sectionsUsing()`** for
  copy that comes from your own data.
- **`BindsToSite`** (`forSite()`): page blueprints, site blueprints and theme presets get the site
  before they build.
- **`ThemePresetApplied` and `ThemePresetRestored` events**, dispatched after the surrounding
  transaction commits; the page cache is cleared after listeners run.
- **Checkout hand-off.** `Storefront::placeOrder()` can return `OrderResult::redirect($number, $url)`
  to send the shopper to a payment provider (Mollie, Stripe Checkout…) after the order is
  recorded. See the e-commerce example.
- **Renaming a page keeps its links working.** Links to the page's old address in every page's
  draft and live version and in regions are updated to the new one, keeping their `#anchor` and
  `?query`. Typed and percent-encoded addresses (`/من-نحن`) both follow, and each changed page
  gets a new version in its history, so an editor with unsaved changes is warned before saving.

### Fixed

- Saving a header, footer or announcement draft over a version saved after you opened it now
  asks first, as pages do. Your own changes (renaming a page, adding a page to the menu) don't
  count as a conflict, and undo after a rename restores links to the new address.
- Under reduced motion the marquee track wrapped without a width and pushed the page sideways
  (in right-to-left pages the content opened shifted off-screen).
- The AI assistant's send bar no longer floats above a blank band at the bottom of the window.
- Tapping a section in the editor preview on iPad and iPhone Safari now selects it.

## [1.41.25] — 2026-10-28

### Fixed

- **AI assistant on Gemini with laravel/ai 1.x.** laravel/ai 1.0 moved Gemini to the Interactions
  API, which rejects the default `thinkingConfig` option ("Unknown parameter 'thinkingConfig' at
  'generation_config'"), so every Gemini request failed. Gemini's thinking options are now sent in
  the shape the installed laravel/ai speaks: `thinking_level` on 1.x, `thinkingConfig` on 0.x.
  Verified against the live Gemini API on laravel/ai 0.10 and 1.3.
- **AI assistant on Anthropic, OpenAI and other non-Gemini providers.** The default provider
  options (Gemini's `thinkingConfig`) were sent to whichever provider was configured, and
  `laravel/ai` merges them into the request body, so other providers could reject every request
  as having an unknown field. Provider options are now resolved per driver: each provider receives
  only its own. A flat `provider_options` array from an older published config keeps working,
  and its `thinkingConfig` still reaches Gemini only.

### Added

- **Per-site AI limits.** `aiLimits()` takes a closure for `monthlyTokens` and
  `requestsPerMinute`. It receives the site, so the budget and rate can follow a shop's plan or
  add-on; a budget closure that returns `null` gives that site no budget. The assistant's usage
  line and `filamentcraft:doctor` use the same values.
- **`Lab` enum for the provider.** `aiProvider()` accepts a `Laravel\Ai\Enums\Lab` case as well
  as a name, and `aiProviderOptions($options, Lab::Anthropic)` sets options for one provider
  without touching the others.

### Changed

- The shipped config now keys `provider_options` by driver
  (`'gemini' => ['thinkingConfig' => ...]`). Code that reads that config value directly sees the
  new shape.

### Breaking

- None.

## [1.41.24] — 2026-10-27

### Fixed

- **Test suite on newer Filament and Livewire.** The suite now passes on Filament 4.16 /
  Livewire 3.8 and Filament 5.11 / Livewire 4.4 as well as the locked versions. The failures were
  in the tests only: Filament 4.16 moved notifications into a mailbox and unmounts an action once it
  succeeds, Livewire 4 renamed its component registry and answers a missing record with a 404, and
  newer Livewire serves `livewire.min.js`. The package itself works unchanged on these versions.

### Breaking

- None.

## [1.41.23] — 2026-10-27

### Fixed

- **AI assistant on laravel/ai 1.x.** Every request failed with "The assistant couldn't finish
  this" because 1.x renamed the usage fields (`promptTokens`/`completionTokens` became
  `inputTokens`/`outputTokens`). Usage is now read from either shape, and the suite runs against
  laravel/ai 1.3 as well as 0.10.
- **Section names in the editor canvas.** The hover and selection chip showed the section's
  English slug ("Store hero") instead of its translated name; the canvas now gets the same label
  as the sidebar, custom sections included.
- **Page links survive a domain change.** Picking one of the site's own pages in the link picker
  stored the full URL with the current host, so links pointed at the old domain after a move and
  at production from a staging copy. Pages are now stored as root-relative paths (`/about`, `/`).
  Links saved before keep working and can be re-picked to make them relative.
- **Optional consent in the Form section.** A Consent field was always required; it now has a
  **Required** toggle (on by default, so saved forms are unchanged) for a "keep me posted" box.
- **Removed hero gradient is flagged.** `filamentcraft:doctor` now lists published pages whose
  hero still stores the Background gradient removed in 1.41.9, which no longer renders.

### Breaking

- None. From this release on, any change to a public or protected method's signature, or to what
  a built-in section's `blocks()` returns, is listed here.

## [1.41.22] — 2026-10-24

### Added

- **Header menus.** The header takes three kinds of item in one list: **Nav link**,
  **Dropdown** (a label with its own ordered links) and **Category menu** (the store's categories,
  one to three levels deep, updating on their own). Either can add a **View all** link. On desktop
  dropdowns open on hover or click, work with the arrow keys and `Escape`, and only one is open at
  a time; category trees lay out as columns. Dropdowns open from the item's start edge in right-to-left languages. On phones they become expandable groups in the menu
  and the bottom bar's **More** sheet.
- **`LinkList` setting type** (`link_list` in no-code definitions): an ordered list of labelled
  links using the searchable link picker. Reads back as `list<LinkValue>`.
- **`CategoryData::$children`** so a storefront can hand the category menu a tree.
- **Searchable link picker.** Every link field opens a search box that suggests the site's pages,
  the store's categories and products, and anything a host adds with
  `FilamentCraftPlugin::linkSources()` (blog posts, brands, events), grouped by kind. Arrow keys
  and `Enter` pick a result; a pasted path, URL, `#anchor`, `mailto:` or `tel:` link is one
  `Enter` away. The field shows the chosen target's name and where it lives, not a bare URL.
  Stored links stay plain URL strings.
- **Menus from your app.** Bind a `FilamentCraft\Navigation\Contracts\MenuSource` and the
  header can show one of its menus (items with children become dropdowns) while the footer's new
  **Menu** block lists them next to **Main menu (header)**. Menus are read on every render, so
  edits appear without republishing; a menu that disappears or a source that fails renders
  nothing instead of an error. See the new **Menus & links** guide.
- **Footer columns.** The footer takes **Link column** (a heading with its own links), **Menu**
  (a menu's items become columns) and **Text** blocks in one ordered list, so a three-column
  footer no longer needs a column name typed on every link. Footers saved in the old shape open
  as link columns and render unchanged.
- **Form section.** Build any form from eleven field blocks (short and long text, email, phone,
  number, date, dropdown, single and multiple choice, consent, file upload) in one ordered list,
  with four ready forms: contact, booking, quote and return request. Answers are validated on the
  server against the published fields, with messages in the visitor's language and an error
  summary that links to each field. Uploads are type- and size-checked, stored on a private disk,
  attached to the notification mail and downloadable from the inbox. Submissions land in the
  inbox as **Form submission** and fire `FormSubmitted`. New config: `forms.uploads.disk` and
  `forms.uploads.max_kb`.

### Changed

- **One navigation list behind the header.** Desktop links, the phone menu and the bottom bar
  now read the same resolved list, so a dropdown's link or a host menu shows the same way in all
  three. A dropdown or category menu with no items but a link now shows as a plain link.
- **One list for mixed block types.** A section that declares more than one block type now
  edits them in a single **Items** list: **Add item** asks which type to add, and items of any
  type can be dragged into any order (a link after a dropdown). The page renders them in that
  order. Each type's `limit` and the section's `maxBlocks()` total are enforced in the list.
  Stored blocks keep their `{id, type, settings}` shape, so existing pages render unchanged;
  sections with a single block type keep their per-type list.
- **Clearer block lists.** Rows in a mixed list name their type next to the title, and a block
  can show an icon with `Block::icon('heroicon-o-link')`. Clone and delete appear on hover or
  keyboard focus, the open item lifts from the list, and dragging shows where the item will
  land. An empty list says what to do, a full one says it is full, and **Add item** has a plus
  icon in every block list.

### Fixed

- **Header resilience.** A store whose categories fail to load no longer removes the header, a
  dropdown whose **View all** page is still a draft keeps its links, and category or host-menu
  links with unsafe schemes are dropped. The header and footer skip the fragment cache while a
  catalog or menu source supplies live data.
- **Undo after a block edit.** One block edit recorded two undo steps, so the first **Undo**
  appeared to do nothing. Block edits now record one step.
- **Form rate limit under load.** Two submissions arriving at the same moment could both pass
  the per-minute limit of the contact, newsletter and form sections. The limit is now counted
  atomically, and a submission over it stores no files.
- **Hand-edited footers and headers.** A footer or header whose stored settings hold the wrong
  kind of value (a list where text belongs, say) now renders and opens in the editor instead of
  failing.
- **Agent skills, JSON import and `filamentcraft:sections`** know the new footer blocks and the
  Form section. Importing a spec with old footer `link` blocks stores them as columns, and the
  retired block no longer appears in `filamentcraft:sections`.

## [1.41.21] — 2026-10-23

### Changed

- **Agent skills: fixes from a fifth fresh-agent round.** Missing `use` lines in several snippets,
  deploy notes (queue worker, no scheduler, cache commands), the product listing's URL filters
  (`?q=`, `?category=`, `?sort=`, `?min=`, `?max=`), and a pattern for related and recently-viewed
  product collections.

## [1.41.20] — 2026-10-23

### Changed

- **Agent skills: fixes from a fourth fresh-agent round.** `--replace` resets the target site's
  settings and redirects (partial import into a live site is not supported), the island scaffold needs
  `react`/`react-dom` installed, an island fallback example, keeping Studio's settings in a CSS-only
  theme, how to verify a Brand Kit, the newsletter form's method and flag, and the built-in cart
  pricing a mixed-currency cart in the first line's currency.

## [1.41.19] — 2026-10-23

### Changed

- **Agent skills: fixes from a third fresh-agent round.** Adding a field to a built-in section's
  block, what `--copy-view` does not copy, the `--livewire` scaffold being a stub, why a theme
  `cssVar()` on a scheme token has no effect, preset apply creating the theme row, the installer's
  single-site `HasTenants` hint, the expected first-run doctor warnings, deleting the skeleton
  `public/robots.txt`, what a signed-in or guest user sees at the editor home, `RestoreRevision`'s
  return value, ownerless imports, and wrapping phone numbers in `<bdi>` on RTL pages.

## [1.41.18] — 2026-10-23

### Changed

- **Agent skills: fixes from a second fresh-agent round on new tasks** (pricing section, bakery
  rebrand with dark mode, static-site migration, books storefront, subdomain tenancy, bilingual
  contact page). PHPUnit equivalent for section tests, presets may be fewer than four, the existing-site
  dark-mode toggle recipe, `FontCatalog::find()` returns an array, how to set a provisioned site's
  subdomain, why menu additions need existing locale buckets, an HTTP smoke test for forms, and
  several migration notes (short-page parity, `cta_enabled`, unlabelled footer links, `robots.txt`).

## [1.41.17] — 2026-10-23

### Changed

- **Agent skills: the dark-mode, Inertia/React/Vue, section-builder and visitor-data references were
  run command by command** on a fresh app and corrected where they failed: the installer does not add
  the `post-autoload-dump` upgrade hook, tenant routes renamed with `name:` need a different
  `route:list` filter, `EditorUrl::to()` needs a site with an owner in a tenant panel, a guest hitting
  the editor needs a `login` route, and `DynamicSectionRenderer::render()` is an instance method.

## [1.41.16] — 2026-10-23

### Changed

- **Agent skills: dark mode, Inertia/React/Vue usage, the no-code section builder and privacy.** New
  references cover the visitor dark-mode toggle (it always targets the `dark` scheme), rendering
  FilamentCraft alongside Inertia apps, section-builder limits and storage, and what the package
  records about visitors. Docs corrected to match the code for section-builder caps, the HTML block,
  `EditorUrl::to()` null cases and the editor-only panel 404s.

## [1.41.15] — 2026-10-23

### Changed

- **Agent skills: fixes from running the theming, storefront and migration skills on real tasks.**
  Rebrand recipe now brands the family schemes too, Brand Kit and preset caveats, a minimal commerce
  blueprint reference, dynamic-product-URL and adapter alignment, contact-detail mapping,
  redirect-aware link checks and a page-height warning in the migration visual diff
  (`--redirects=<site.json>`), plus macOS-safe snippets.

## [1.41.14] — 2026-10-23

### Changed

- **Agent skills: fixes from running them on real tasks.** The announcement-bar snippet is now
  self-contained and idempotent, the locale skill names the full `FilamentCraft\Seo\TemplateSeo`
  class, `tinker script.php` needs `</dev/null` outside a terminal, the section scaffold step warns
  about built-in slug collisions, and the tenant blueprint recipe uses the real generated class name
  and says to wire the home page into `pages()`.

## [1.41.13] — 2026-10-22

### Changed

- **Agent skills: completeness and accuracy pass.** Every skill was audited against the docs and the
  source. New references cover host matching and URLs, standalone editor and starter kits, config
  pitfalls and section pitfalls. Corrected claims: provisioning syncs theme rows itself, hreflang is
  emitted for every site locale, `fromPreset()->settings()` replaces the preset settings,
  `SiteSeoSettings::write` merges top-level keys only, and regions are created lazily
  (`firstOrCreate`, plus an announcement-bar recipe). Added: built-in slug collisions, fragment cache
  limits, public-route and tenant-mount traps, owner key types, plugin asset registration on
  non-default panels, preset leakage when migrating, image `srcset` behaviour, dynamic-template
  binding rules and embed allowlists.

## [1.41.12] — 2026-10-22

### Added

- **`filamentcraft-content` agent skill.** A sixth skill for changing a live site from code or
  artisan: pages and revisions (create, edit, publish, rename with a redirect, delete safely,
  restore history), adding a language and translating pages and header/footer, menus, page and
  site SEO, redirects, form submissions, the media library, events and backups. Every recipe in
  it was run against a real app.
- **`php artisan filamentcraft:clear-cache [site]`** clears one site's (or every site's) cached
  sections and sitemap without touching editor drafts and undo history, which
  `php artisan cache:clear` wipes.

- **Agent Skills docs page** (`/reference/agent-skills`): installing with Laravel Boost or the
  skills CLI step by step, checking what was installed, updating, what to ask each skill, the
  migration tools setup and troubleshooting. Getting started now mentions it.

### Fixed

- The site migration skill's setup command failed (`npm init` rejects the `.fc-migration` folder
  name), and its crawler, image downloader and visual check couldn't find Playwright when run
  from the app root. The setup now works as written and the scripts look in the app and in
  `.fc-migration`.
- Publishing a page from your own code (`Template::publishHead()`) or seeding a blueprint as
  published now flushes the site's cached sections, not only its sitemap, so menus and language
  switchers refresh like they do after an editor publish.
- The editor's empty Tabs and Sticky reveal sections showed a raw translation key instead of
  "Add items to show them here".
- `filamentcraft:install` no longer tells you to register the plugin when a panel already has it.
- `filamentcraft:doctor` gave the wrong autosave fallback (1500 ms; it is 3000 ms).
- Docs: about 35 corrections where the docs and the code disagreed, among them the model count,
  autosave defaults, where the active color scheme is stored, site-scoped editor fonts, the
  homepage section lists per starter family, `$settings->get()` for images, and section
  metadata the editor doesn't enforce. Agent skills: SEO titles are used exactly as written,
  and site lookups use `forOwner()`.

## [1.41.11] — 2026-10-22

### Added

- **Agent skills for AI coding agents.** The package now ships five skills and an always-on
  guideline through Laravel Boost (`php artisan boost:install`): `filamentcraft-sections`,
  `filamentcraft-theming`, `filamentcraft-site-migration`, `filamentcraft-storefront` and
  `filamentcraft-setup`. They teach Claude Code, Cursor, Codex and other agents how
  FilamentCraft is built: when a built-in section already fits, the house style for section
  classes and views, how to rebrand every section (including the ones pinned to `modern`),
  how to connect your own products, and how to append page revisions safely. Without Boost,
  `npx skills add filamentcraft/filamentcraft`; they're also published at
  `filamentcraft.dev/.well-known/agent-skills/`.
- **Migrate an existing website with an agent.** The migration skill bundles a crawler,
  an image downloader and a visual-diff checker (Node + Playwright), and walks the agent from
  crawl to a section plan, theme match, site spec, import, visual check, redirects and SEO.
- **Build a site from a JSON spec.** `php artisan filamentcraft:import site.json` creates a
  whole site (pages, sections, blocks, header and footer, translations, SEO, redirects, theme
  settings, local images with alt text) and validates it against your registered sections
  first. `--dry-run` reports unknown types, presets, setting ids and option values without
  writing; `--live` makes the new site live. Copy you don't set is stored empty, so no
  placeholder text reaches the page.
- **`php artisan filamentcraft:sections`** lists every registered section with its kind,
  blocks and presets. Pass a slug for the full schema (setting ids, types, defaults and allowed
  options) and `--json` for scripts.

### Changed

- The `make:filamentcraft-section` view stub now uses the `fc-title` / `fc-lede` type system
  and keeps empty fields live-editable, like the built-ins.

## [1.41.10] — 2026-10-22

### Changed

- **Simpler new pages.** New page is now the last item of the page switcher. The dialog asks
  only for a name; the address fills itself in and shows where the page will live, and **Add to
  the header menu** (on by default) links the page from every language of the header. The page
  opens on an empty canvas instead of the "Start authoring" screen. Type defaults to Page and
  stays editable in Page settings.
- **Link fields pick your pages.** Every `Link` setting (header and footer links, hero and CTA
  buttons) offers the site's pages first, drafts marked, with **Custom URL…** for anything else.
  Stored values are still plain URLs, so existing links keep working.
- Header and footer links to a draft page show in the editor but stay hidden from visitors until
  the page is published.
- The editor's "Set as homepage" button now asks for confirmation. One stray click used to swap
  the live homepage with no warning.

## [1.41.9] — 2026-10-21

### Added

- **Dutch (`nl`) translation** of the whole package, contributed by Studioweb (Starteenwinkel.nl).
- **Render hooks in the built-in views.** `->renderHook(RenderHook::HeaderNavEnd, fn ($section) => view(...))`
  adds markup to the header nav and actions, mobile menu, footer, hero, product detail (with the
  product in `$context`) and before/after any section, so hosts stop copying views.
- **Per-site form recipients.** `->formRecipientsUsing(fn (Site $site, SubmissionType $type) => ...)`
  mails Contact and Newsletter submissions to each site's own inbox; `null` falls back to `forms.notify`.
- **`SiteLocaleAdded` event**, fired once per locale a saved site gains, to fill in translated defaults.
- **Preset control without subclassing.** `->hidePresets(HeroSection::class, ['bold'])` and
  `->addPresets(HeroSection::class, [Preset::make(...)])`.
- **Custom editor fields per setting type.** `->settingComponentUsing(Link::class, fn ($setting) => Select::make(...))`
  replaces how a setting edits everywhere. Setting types (`Link`, `Text`, `Select`, …) are no longer
  `final`; a subclass edits like its parent unless you register a builder for it.
- **Catalog collections and filters.** `->catalogCollections(['sale' => 'On sale'])` adds options to the
  product carousel, which also gains Tag and Brand filters (`CatalogQuery::$tag` / `$brand`).
- **Hero background video.** YouTube (nocookie), Vimeo (background mode) or MP4 behind the hero content,
  muted and looped. Phones, reduced-motion visitors and Save-Data keep the background image as poster.
  A new overlay darkness setting replaces the default gradient when set.

### Changed

- **Platform license is now $799** (was $999), still with lifetime updates and 12 months of priority
  support. See [Pricing](https://filamentcraft.dev/pricing).
- **Two-panel editor on wide screens.** At 1280px and wider, selecting a section opens its settings
  in a dock on the far side of the canvas while the section tree stays on the left, as in Shopify's
  theme editor. The dock slides in and out, closes with its X button or Escape, and the Settings
  icon opens page settings there. The dock steps aside while Themes or History is open, so nothing
  can be edited during a preview. Narrower screens keep the single sidebar, and the drawer on
  phones is unchanged.
- **Ink editor accent you can change.** The editor's indigo accent is now a neutral ink (off-white
  in dark mode). Change it with `FilamentCraftPlugin::make()->editorPrimaryColor()`, which takes a
  hex, rgb() or oklch() color, a Filament palette such as `Color::Teal`, or a Closure, plus an
  optional dark-mode color. `->usePanelPrimaryColor()` matches the panel's own primary color.
  Button text, checkmarks, radio dots and toggle knobs pick black or white for contrast, so any
  color stays legible in both themes.
- The Section Builder's canvas selection now uses the same teal as the page canvas instead of indigo.
- **Icon picker cleanup.** The icon field spans the full panel width, its popover stays on screen,
  the set and style switchers are a compact segmented control, emoji values show as the emoji, and
  its text is readable in dark mode.
- **Quieter focus and safer Escape.** Text fields no longer draw a colored ring or outline when
  focused, and the phone drawer lost its side shadow. Escape now closes only the open menu, modal
  or add-section dialog instead of also deselecting the section behind it.
- **Section settings panel redesign.** Groups are slim one-line rows with a chevron and a dot when
  they hold a value changed from the section's starting defaults. Selects, numbers, colors and icons
  sit beside their label; option buttons are a compact segmented control; toggles sit on the label's
  row. Remove moved from the header toolbar to a pinned footer.
- **Shopify-style section tree.** Each section in the sidebar expands to list its blocks with a
  preview of their text ("Feature – Visual editor"); clicking one opens that block in Settings.
  The footer sits right after the sections and Add section is an inline link.
- **Choice tiles.** Option pickers whose enum implements `HasChoicePreview` (media placement,
  alignment, section height, shape, arrangement) show a small wireframe of each option. Hosts can
  use the same `ChoiceTiles` field and `ChoicePreview` helper for their own enums.
- **Section header menu and image fields.** Hide, move, duplicate and remove live in a ⋯ menu next to
  presets. Image settings show their label above one card with the library picker and a compact drop
  zone. Range units appear inside the input ("40 %") instead of in the label. Switches sit on the
  right of their label, help text is smaller, and Filament's panel colour no longer leaks into the
  editor's toggles and links.
- **Media library redesign.** Tiles show the file type and size, images without alt text carry a
  badge and get their own "Missing alt text" filter, a grid/list toggle remembers your choice, a
  floating bar handles bulk delete, and images can be dragged straight onto the panel to upload.
- **Eye-comfort dark mode.** The editor's dark theme is a neutral graphite with off-white text
  instead of slate blue.

### Removed

- The hero's Background gradient setting. A gradient already saved on a hero no longer renders.

### Fixed

- Dragging the sidebar edge saved a half-animated width, and double-clicking the edge never reset it.
- `visibleIf` on a setting now matches when the field it watches is an enum button group (it compared
  the enum case to a string and always hid the setting).
- Range settings now honour `visibleIf`; they were always shown.
- The hero's button links now use a host `settingComponentUsing(Link::class)` builder; they kept the
  built-in page picker before.

## [1.41.8] — 2026-10-19

### Added

- **Platform license tier.** A new `platform` tier for self-serve SaaS, where your customers create
  their own sites. `filamentcraft:doctor` reports Platform keys as unlimited, and on an Agency key
  with 25 or more sites it mentions the Platform tier. Nothing is ever blocked. See
  [Pricing](https://filamentcraft.dev/pricing).

### Changed

- New Agency licenses include 24 months of updates (renewal $149). Agency licenses bought before
  2026-10-19 keep lifetime updates and SaaS use.
- The pricing page and docs now share the home page's colors and type.

## [1.41.7] — 2026-10-17

### Added

- **React and Vue sections (islands).** Extend `IslandSection` and a component in your own Vite
  bundle renders the section. Settings, blocks and presets stay in PHP; the component gets them as
  props and keeps its state while the editor changes them. `php artisan make:filamentcraft-island`
  scaffolds the section, the component, the islands entry and the Vite input in one go, and
  `npm run dev` hot-reloads islands inside the editor canvas. Any Blade section can also mount one
  with `<x-filamentcraft::island>`. See [React & Vue Sections](https://filamentcraft.dev/guide/islands).

### Fixed

- The editor's page history no longer crashes in apps that switch Laravel's date factory to
  `CarbonImmutable` (the default in Laravel's starter kits).

## [1.41.6] — 2026-10-13

### Added

- **Export and import whole sites.** One `.zip` carries a site's pages, header and footer, theme,
  settings, languages, custom sections, fonts, redirects and images. Export or import from the
  editor's settings sheet, or with `php artisan filamentcraft:export` / `filamentcraft:import` for
  staging-to-production moves. Import creates a new draft site (domain never copied) or replaces
  the current one with an undo in the Themes panel. Bundles are validated before anything is written
  (safe paths, checksums, allowed file types, size cap `filamentcraft.transfer.max_mb`). See
  [Export & Import Sites](https://filamentcraft.dev/guide/export-import).

## [1.41.5] — 2026-10-13

### Changed

- **The four theme presets now look like finished websites.** Modern, Editorial, Bold and Elegant
  ship with curated photography, product shots and real wordmark logos instead of grey
  "Upload an image" placeholders and plain-text logo strips. Each starter home is composed for its
  family: Modern adds a product tour, Editorial a portfolio, Bold a bento grid and Elegant a gallery.
  Applies to new starter sites, the theme library's Full mode and every section preset.
- **Section presets use Heroicons instead of emoji** for feature, bento, steps, tabs, timeline and
  banner icons.
- Fixed uneven grids in the presets: bento tiles fill their rows, two-plan pricing is centred, logo
  strips and testimonials no longer leave an orphan card, and logo strips drop the oversized heading.

### Added

- **Hero media "Below".** Puts the hero image under the copy at its natural size, framed with a soft
  glow, for product screenshots.

### Fixed

- The theme library preview could show the previous preset's fonts and colours when several
  previews rendered in one request.
- Image settings now accept root-relative paths such as `/images/brand/hero.webp` instead of
  prefixing them with the disk URL.
- A blueprint section built from a preset with no blocks no longer falls back to the section's demo
  blocks.
- AI page generation no longer copies the presets' bundled demo photos into your pages; it uses your
  site's own photos.

### Upgrade

- Run `php artisan filamentcraft:upgrade` (or `filamentcraft:install`) to publish the new preset images
  to `public/images/filamentcraft/presets`.

## [1.41.4] — 2026-10-12

### Added

- **Translate with AI.** From the editor's language menu, translate the current page, or any pages
  and header/footer regions you tick, from one language into another. Only text is sent, each
  distinct string once; a per-site translation memory makes re-runs and later pages almost free and
  keeps terms consistent. Placeholders, HTML, links and number formats are protected and checked.
  Nothing is published: the open page lands in your draft (undoable), other pages get a "Translated
  to …" version in Page history. See [Translate with AI](https://filamentcraft.dev/guide/localization#ai-translation).

### Upgrade

- Run `php artisan filamentcraft:upgrade` to publish and run the new `filamentcraft_translation_memory`
  migration.

## [1.41.3] — 2026-10-12

### Added

- **Page history in the editor.** A new History tab (clock icon) lists every saved version of
  a page, grouped by day, with who saved it and what changed ("Hero, FAQ edited · Gallery
  added"). Click a version to preview it read-only in the canvas, step through versions with the
  arrows or ↑ / ↓, and **Restore this version** to make it the current draft. Restoring never
  publishes and never deletes anything, and the toast offers **Undo**. Save and Publish (and
  their shortcuts) pause while you preview. No migration needed: it reads the revisions every
  save already stores. See [Page history](https://filamentcraft.dev/guide/editor#history).

## [1.41.2] — 2026-10-08

### Added

- **Use FilamentCraft from an Inertia, React, Vue or Livewire app.**
  `php artisan filamentcraft:install --standalone [--owner="App\Models\Team"]` writes and
  registers an editor-only panel provider built on the new `EditorPanelProvider`, and prints the
  few steps left for your app. Nothing about Filament to configure; your users never see a
  Filament screen. See the [React, Vue & Livewire Apps](https://filamentcraft.dev/guide/inertia-react) guide.
- **Starter kits for React, Vue and Livewire.** `starter-react`, `starter-vue` and
  `starter-livewire` are Laravel's own starter kits with teams, where every team builds and
  publishes its own website. The guide also walks through adding FilamentCraft to an app
  already built from one. See [Starter Kits](https://filamentcraft.dev/guide/starter-kits#own-ui).
- **`HasWebsiteEditor` user trait.** Implements Filament's `canAccessPanel()`, `getTenants()` and
  `canAccessTenant()` from two methods you override: `canUseWebsiteEditor()` and
  `editableWebsiteOwners()`. `canUseWebsiteEditor()` returns `false` until you override it, so
  nobody can open the editor by accident.
- **`EditorUrl::to($siteOrPage, $region, $locale)`.** Editor links from anywhere (an Inertia
  controller, a mail), with the panel and tenant segment worked out for you.
- **`php artisan filamentcraft:uninstall`.** Removes the generated panel provider and its
  `bootstrap/providers.php` entry, the published assets and the config, then lists every file of
  yours that still uses FilamentCraft. `--drop-tables` also drops the FilamentCraft tables and
  their migrations. It asks first, and needs `--force` in production.
- **Editor-only panels.** `FilamentCraftPlugin::make()->editorOnly()` registers the editor page
  and nothing else (no dashboard, no Sites, Templates, Themes or Inbox resources), for apps whose
  own UI (Inertia, React, Vue, Livewire) lists sites and pages. See the new
  [React, Vue & Livewire Apps](https://filamentcraft.dev/guide/inertia-react) guide.
- **Choose where the editor's "All pages" link goes.** `editorExitUrlUsing($url, $label)` takes a
  URL or a closure that receives the page being edited. Links that leave the panel load as a full
  page instead of `wire:navigate`, so an Inertia page opens normally. A page with an unreadable
  saved format redirects there too.

### Fixed

- **An editor-only panel no longer redirects in a loop.** A panel without navigation sent its
  home URL to the panel path and back (Filament v4 and v5). Those URLs now answer 404.
- **Route-name tools work with the editor-only panel.** The editor route is named
  `filament.{panel}.pages.filamentcraft.editor.{template}`, and the braces made Laravel
  Wayfinder generate invalid TypeScript. In an `editorOnly()` panel it is now
  `filament.{panel}.pages.filamentcraft.editor`. Existing panels keep the old name, and the URL is
  unchanged everywhere.
- **Provisioning a site no longer needs `filamentcraft:sync-themes` first.** After a fresh
  `migrate`, `SiteProvisioner` (and `StarterSiteBlueprint::seed()`) creates the missing theme rows
  from the registered themes instead of throwing. `filamentcraft:sync-themes` uses the same new
  `ThemeRowSynchronizer`.
- **Sections, themes, theme presets and blueprints registered on the plugin now reach the public
  site and the console.** `registerSection()`, `discoverSectionsIn()`, `registerTheme()`,
  `themePresets()` and `registerBlueprint()` only loaded while a Filament panel booted, so a custom
  section showed in the editor but vanished from the published page, and
  `filamentcraft:seed-blueprints` / `sync-themes` saw nothing. They now load at app boot.
- **Locked sections stay put.** The settings panel's remove, move and duplicate buttons, and the
  AI assistant's remove, move and hide operations, now respect a section's `locked` flag like the
  section list already did.
- **Sealed pages refuse new sections on the server**, not only by hiding the button.
- **The AI assistant respects a locked Brand Kit palette**, caps how many operations one request
  can apply, and caps the business, audience and page-purpose fields at 1,000 characters.
- **Gallery and Team links are sanitised.** The gallery image link and the team member X,
  LinkedIn and GitHub links are now `Link` settings, so `javascript:` URLs are dropped. Saved
  plain-text links keep working.
- **Video file URLs** no longer accept protocol-relative `//host/...` paths.
- **Saving and publishing re-check for a conflicting edit inside the transaction**, so two editors
  publishing at the same moment can no longer silently overwrite each other.
- **`filamentcraft:seed-blueprints` reports failures** and exits non-zero instead of logging them
  quietly.
- **The host-normalising migration** no longer aborts when two sites' subdomains differ only by
  case.
- **The editor no longer leaks memory** across page switches in a long session.
- **`filamentcraft:install --standalone`** validates `--path`, rejects a path another panel uses,
  aliases an owner model whose name clashes with the provider's imports, and `--force` no longer
  overwrites a provider you have edited. Reinstalling over kept tables restores the real
  `key_type` (uuid/ulid) in the config. `EditorUrl::to()` prefers the editor-only panel.

## [1.41.1] — 2026-10-07

### Fixed

- **AI-generated pages now use the palette the assistant designed.** Section presets pinned
  their own colour scheme on every section, so the authored `ai-brand` scheme never rendered.
  Generated sections now follow the site's scheme.
- **No more repeated words in generated headlines.** Preset rotating words and highlight marks
  were appended after the AI-written heading ("…for accounting firms QuickBooks"). Generated
  heroes leave heading effects off.
- **No preset demo copy on generated pages.** A section the model skipped used to keep another
  business's sample copy. It is now asked for once more, and dropped if still missing.
- **No invented or placeholder facts.** Pricing plans, stats, quotes and team names that are
  placeholders (`[Price]`), numbers the brief never stated, or clock times posing as stats are
  removed, and a section left with nothing true to show is dropped.
- **Stuck model answers stop in seconds.** Every assistant task has an output budget, and an
  empty structured answer is retried once before falling back to the next model.

### Changed

- **Colours are chosen by voice and built in code.** The design step names two colours from a
  curated set (clay, cobalt, jade…); FilamentCraft builds the background, surface, button and
  accent in OKLCH with guaranteed contrast and no cream backgrounds. It also authors a soft and
  a bold variant (`ai-brand-soft`, `ai-brand-bold`) that sections alternate for page rhythm.
  A brand kit with a locked palette keeps choosing among its own schemes.
- **Generated sections keep their preset composition.** The writer picks each section's tone
  (base, soft or bold; the opening section is never bold) and, when the site's media library
  has photos, which photo goes where. Photos are offered by their alt text, and an empty photo
  slot gets the closest-matching unused photo.
- **Image layouts stay when a site has no photos yet.** Their empty frames show the owner
  where a photo belongs.

## [1.41.0] — 2026-10-06

### Security

- **Editor components re-check what they edit.** The editor page's template and region ids are
  now locked, and every editor component verifies on mount that its template belongs to the
  current tenant and its region to that template's site, so a forged region id can no longer
  reach another site's AI settings, custom sections or regions.
- **The media library only adopts files it owns.** An image path typed into a section is added
  to the library only when it sits in the uploads directory (fonts and SEO uploads excluded)
  and no other site's library or pages use it. Deleting a library image keeps any file
  another row still points at.
- **Custom fonts are scoped to a site.** Fonts added from the editor belong to the editing
  site. The font manager lists and changes only that site's fonts; existing fonts stay shared
  and can be managed only from an unowned (single-tenant) site. A font's uploaded files are
  only ever deleted from the font upload directory, and never while another font uses them.
- **Section settings can no longer break out of the canvas seed script** (`</script>` in a
  setting is now escaped).
- **Preview, section-refresh, region, definition and icon-picker routes require editor
  access.** They now authorise against the panel that hosts the editor, on that panel's guard
  (`canAccessPanel()` plus `canAccessUsing()`), instead of any logged-in account.
- **Checkout shipping signatures are bound to the site, the cart's catalogs and a 24-hour
  expiry.** Checkout forms rendered before this release fail once with the order-failed
  message; reloading the checkout page fixes it.
- Cart endpoints are throttled (60 requests a minute) and reject a variant the product does
  not offer.
- A public 404 explains the miss (site slug, unpublished pages) only while `app.debug` is on.
- Clicking an absolute link to another host in the editor canvas no longer opens a local page
  with the same path.
- The contact form caps the message at 5,000 characters and the email at 255; the newsletter
  email is capped at 255.
- **Font pickers and storefront CSS only offer a site's own and shared fonts.** Another
  site's custom fonts no longer appear in the editor's font pickers or brand-kit allow-list,
  and their `@font-face` rules are no longer emitted on your storefront.

### Fixed

- **Translations no longer inherit the default language's SEO copy.** A page's title, description,
  social copy and canonical override now apply to their own language only, so a French page never
  ships an English meta description or canonicalises to the English URL. The social image and the
  noindex switch still carry over, and saving a translation's SEO no longer pins them.
- **The site's default meta description is used for the default language only.** Translations fall
  back to text from the page itself, or to no description, never to copy in another language.
- **"Custom per-bot rules" in AI crawlers & GEO now shows the bot list.** It stayed hidden, so
  saving blocked every AI training crawler.
- **The SEO previews match the live page.** The description falls back to the page's own text, the
  share image to the page's first image, and the homepage title to the bare site name. Counters
  update while you type and count the full title, previews follow the content's direction (RTL), and
  the modal names the language being edited.
- **Unknown product URLs now return 404.** On a `{product}` page without a `bind()`, any slug used to
  answer 200 with an indexable page.
- **Hreflang tags are built from the canonical URL**, not the request URL, so `/home`, alias hosts and
  letter-case variants advertise the same alternates as the sitemap. No `x-default` is emitted when
  the default language is noindex, matching the sitemap.
- **Redirects keep the query string**, so `/old?locale=fr` lands on `/new?locale=fr`.
- **Publishing or renaming a page from the Pages resource** now goes through the same publish step as
  the editor (IndexNow ping, published revision), creates the 301 from the old slug and clears the
  page cache.
- **IndexNow** skips sites that are not live and reserved development domains (`.test`, `.local`, IP
  addresses), serves the key of every live site on a shared host, and stays off when the public routes
  are off (the key file could not be served).
- The sitemap lists nothing while page URLs are only the auth-gated preview, `llms.txt` skips pages
  canonicalised elsewhere and escapes Markdown, non-ASCII slugs are percent-encoded, Product schema
  never emits a non-ISO `priceCurrency`, and the breadcrumb's first item uses the site name.
- Undoing a theme preset keeps SEO settings edited after it was applied.
- The `home` page is treated as the homepage while the chosen homepage is unpublished, as `/` serves it.
- Share images accept JPG, PNG or WebP up to 5 MB, canonical and social URLs must be `http(s)`, and the
  X field accepts an `@handle`.
- The editor's SEO settings warn when `public_routes` is off or a static `public/robots.txt`,
  `sitemap.xml` or `llms.txt` shadows the dynamic one. `filamentcraft:doctor` now checks `llms.txt` too
  and counts section text as a description.
- **"Style only" theme presets keep your content settings.** Social links, WhatsApp, the
  announcement text, header layout and every other non-style site setting now survive a
  style-only apply; only fonts, sizes, radii, colours and other style values are replaced.
- Product carousel, category grid and store hero sections are no longer fragment-cached, so
  prices and stock are always live.
- **`robots.txt` can list every path-mounted tenant's sitemap.** On a host that mounts sites
  under `/{tenant}`, the `Sitemap:` line pointed at whichever single site the host resolved to.
  Register `RobotsTxt::sitemapsUsing()` to list the sitemap URLs yourself; without it nothing
  changes.
- **The editor preview no longer places real orders or sends real form messages.** Checkout and the
  contact and newsletter forms explain that they only send from the live site.
- **Checkout views published before this release keep working.** The old shipping signature is still
  accepted while `filamentcraft.commerce.legacy_shipping_signature` is `true` (the default), so a
  customised `sections/checkout.blade.php` neither errors nor fails orders. Update it to the new
  fields, then turn the option off; it is removed in 2.0.
- **Two editors can no longer overwrite each other's page silently.** Save and Publish now check
  whether someone else saved the page after your draft started, and offer "Overwrite anyway" or
  "Load latest" instead of replacing their work. Discard drops only your own draft and no longer
  rolls back a version another editor saved. Drafts from before this release save as before.

### Upgrade

- Run `php artisan filamentcraft:upgrade` to publish and run the new
  `add_site_id_to_filamentcraft_custom_fonts` migration. Until it runs, fonts stay shared and
  can be managed only from an unowned site.
- If you published and customised `sections/checkout.blade.php`, it keeps working for now. When
  convenient, add the hidden `site` and `shipping_expires` inputs and pass the new arguments to
  `ShippingSignature::sign()` (see the e-commerce example in the docs), then set
  `filamentcraft.commerce.legacy_shipping_signature` to `false`.
- `MediaLibrary::register()` and `replace()` gained an optional `directory` argument; a host
  that adopts paths outside `filamentcraft.uploads.directory` must pass it.
- If a user model does not implement `Filament\Models\Contracts\FilamentUser`, the editor's
  preview routes now return 403 outside the `local` environment, matching the panel itself.

## [1.40.24] — 2026-10-05

### Changed

- The editor's browser tab now reads `Site editor · <page>` so it is easy to tell apart from the admin panel. Hosts can change it with `editorDocumentTitleUsing()`.

## [1.40.23] — 2026-10-03

### Fixed

- **The editor preview now behaves like the live site.** Before, every plain link inside a
  section was cancelled, so sort, category filter and pagination links did nothing. Clicks on
  links outside a section (header, footer, phone bottom bar) were swallowed, and site-script
  triggers such as sheet/drawer openers never saw the click. Page scripts, Alpine and
  Livewire now handle every click first. Links within the page load in place, and links to
  another page switch the editor to that page, including tenant-prefixed URLs and links to
  unpublished pages. A link the site can't serve offers **Open in new tab**.
- **Add to cart in the preview no longer loses the item.** The section-select request raced
  the cart `POST` and saved a stale session over it. A form submit no longer selects its
  section, and a post that redirects to another storefront page moves the editor there.
- **Live edits keep the canvas's sort and filters**, and section refreshes now render against
  the preview page, so the links they build and their cart `return` values match the page.
- `data-fc-nav` links resolve by their real `href` before falling back to the section-based
  page-kind lookup, so hosts with custom checkout/cart sections still navigate.

## [1.40.22] — 2026-10-03

### Added

- **Sitemaps for path-mounted tenant sites.** `Route::filamentCraftTenant()` now also registers
  `/{tenant}/sitemap.xml` (and its `sitemap-{page}.xml` children), scoped to that tenant's live
  site and honouring the site's indexing switch. Pass `sitemap: false` to opt out.
- `SitemapIndex::for(iterable $sites)` builds a root `<sitemapindex>` for hosts that mount many
  sites; `SitemapIndex::urls()` / `urlFor()` expose the per-site sitemap URLs.
- `filamentcraft:doctor` warns when tenant routes are registered without a `publicUrlUsing()`
  resolver (canonicals would fall back to the preview URL).

### Changed

- `TenantSiteResolver` uses the owner's `primarySite()` when the owner implements `SiteOwner`,
  matching the site the tenant page route already renders.

## [1.40.21] — 2026-10-02

### Fixed

- **Canonical URLs on multi-panel hosts.** Outside a panel (public pages, queued jobs) `publicUrlUsing()`
  and `localeUrlsUsing()` closures registered by different panels are now all tried until one
  returns a URL. Before, only the last-registered panel's closure ran, so a site owned by another
  panel fell back to the auth-gated preview URL as its canonical, sitemap and JSON-LD URL.

## [1.40.20] — 2026-10-02

### Fixed

- **Record pages get their own SEO.** Product and other dynamic record pages now emit the URL
  actually served as canonical, `og:url` and `Offer.url`, with the record's name, description and
  image. Before, every record pointed its canonical at the template page.
- hreflang links keep only the `locale` query parameter, so `utm_*` / `gclid` no longer leak into
  alternates. Head hreflang and the sitemap share one rule: non-indexable locales are left out,
  and a page whose canonical points elsewhere gets no hreflang and no sitemap entry.
- A dynamic template's own slug (e.g. `/product`) answers `noindex` and is skipped by IndexNow.
- IndexNow respects the site-wide indexing switch, per-page noindex and canonical overrides.
- `JsonLd::encode` substitutes invalid UTF-8 instead of emitting an empty script.

### Changed

- Hidden pages emit `noindex, follow`; indexable pages emit `index, follow, max-image-preview:large`.
- Sites with indexing off no longer `Disallow: /` in robots.txt (that hid the noindex from
  crawlers); public pages send `X-Robots-Tag: noindex` instead.
- The homepage title defaults to the site name instead of "Home — Site".
- Organization and WebSite JSON-LD use the site home URL with `@id` links (`#organization`,
  `#website`); `og:locale` uses the territory form (`ar_AR`); `twitter:site` comes from the X link.
- Descriptions and share images fall back to the page's own section content before the site default.

### Added

- Product JSON-LD: all images, `brand`, `sku`, `mpn`, `gtin`, sale `StrikethroughPrice`,
  `priceValidUntil`, and `JsonLd::offerDetailsUsing()` for shipping / return policy details.
- Sitemap lists catalog products for product-detail dynamic pages, includes `<image:image>`
  entries, splits into a sitemap index past 50,000 URLs and is cached until the next publish.
  Other dynamic templates can list records via `DynamicTemplateDefinition::sitemap()`.
- `DynamicTemplateDefinition::seo()` returns a `RecordSeo` (title, description, image, type,
  author, dates); `OgType::Article` records emit `BlogPosting`.
- SEO checklist in the editor's SEO panel: title and description length, share image, noindex,
  canonical elsewhere, missing translations, multiple H1 sections.
- `filamentcraft:doctor` reports duplicate descriptions and checks every locale.

## [1.40.19] — 2026-10-02

### Added

- **Theme presets.** A preset is a ready-made site: colors, fonts and buttons, plus the pages,
  header and footer that go with them. Operators open **Themes** from the editor rail, settings
  panel or command palette, browse a library of full-page screenshots, preview any preset on their
  own site without saving, and apply it in one click.
  - **Full theme** (the default) applies the style and replaces the preset's pages, header and
    footer; the bar names exactly what it replaces before you apply. **Style only** keeps every
    page and changes colors, fonts and buttons.
  - Every switch records a restore point (the last ten are kept). **Undo** in the notification and
    **Restore previous design** in the panel put the site back exactly.
  - Four presets ship built in: Modern, Editorial, Bold and Elegant, each with screenshots.
  - New sites start from a **Start from** picker (Blank or any preset) in the editor's new-site
    dialog and the Sites resource.
  - Presets that break the panel's Brand Kit are shown disabled with the reason, and the server
    refuses them too.
- **Preset DX.** `php artisan make:filamentcraft-theme-preset Harbor --from-site=harbor` exports a
  site built in the editor into one readable PHP class (only non-default settings are written).
  Without `--from-site` it scaffolds a starter. Classes in `app/Themes/Presets` are discovered
  automatically; register others with `themePresets()`, `discoverThemePresetsIn()` or config, and
  hide the built-ins with `withoutBuiltinThemePresets()`. `filamentcraft:doctor` validates every
  host preset, and `ThemePresetTester::for(...)->assertValid()->assertRenders()` does the same in
  tests.

### Upgrading

- Run `php artisan filamentcraft:upgrade` to publish and run the `filamentcraft_site_snapshots`
  migration. Until then the Themes panel shows the command and **Apply** stays disabled.

## [1.40.18] — 2026-10-01

### Changed

- **A redesigned AI assistant panel.** Every state of the slide-over got a polish pass:
  - Generate and Ask are a two-way switch instead of underlined tabs, and the header carries an
    assistant mark.
  - The brief is split into three groups (the site, the look, what to write). Tone chips show a
    check when picked, style and scope cards gain a radio dot, the style swatches are larger, and
    "Also design the site" is a switch.
  - Finished steps turn solid green with a filled connector, and the done step no longer repeats
    "Done" as the current step.
  - Planned sections sit in icon tiles with an inline-editable intent, "Add a section" is a
    full-width target, and the design preview shimmers while colors and fonts are chosen.
  - Ask opens with suggestions anchored above the composer. Your request shows as a bubble, the
    reply carries the assistant mark, and applied changes sit in a card with Undo at its foot.
  - Every control has a visible keyboard focus ring, the brief's error state keeps a red ring
    while focused, the footer no longer overflows on phones, dark swatches stay visible in dark
    mode, and all motion respects reduced-motion.

## [1.40.17] — 2026-10-01

### Changed

- **A calmer editor toolbar with one main action.** Publish is the only filled button; Save and
  the Assistant are outlined. A "Saved" / "Unsaved changes" label replaces the three separate
  save indicators, and Discard only appears when there is something to discard. Auto-save moved
  into the settings sheet as an on/off switch.
- **Duplicate controls removed.** The page switcher no longer repeats the homepage badge, the
  sidebar toggle left the device controls (click the active rail icon to collapse the sidebar
  instead), template settings got their own icon instead of a second gear, and section presets
  use a swatch icon so they no longer look like the AI button.
- **Flatter sections sidebar.** Section rows, Header and Footer are plain rows with a hover
  background instead of bordered cards; "Add section" is an outlined button, and settings groups
  are tighter with consistent headers.

### Added

- **Hovering a section in the sidebar scrolls the canvas to it** and outlines it, after a short
  pause so sweeping the cursor down the list doesn't scroll the page.

### Fixed

- **Tapping header, footer or phone bottom-bar links no longer breaks live preview.** These links
  used to load the live page into the canvas, where edits (fonts, text, colors) stopped showing
  until a reload. They now stay in the preview, and the editor returns the canvas to the preview
  if anything else navigates it away.
- **Scrolling the canvas to a section clears a sticky site header** instead of hiding the
  section's top behind it, and corrects itself when images load mid-scroll.
- **Related-product rows drop the product being viewed** when the route binding is a string or
  `Stringable`, not only an Eloquent model.
- **Hero headings hyphenate only on narrow screens**, so desktop headings no longer break words.

## [1.40.16] — 2026-09-30

### Added

- **`->lockBlueprintPages()` keeps seeded pages in place.** Off by default. When on, a page seeded
  from a blueprint can't be deleted or unpublished, and its slug, type and status are fixed, in the
  dashboard, the Templates resource and the editor (settings menu, ⌘K, page settings). The server
  refuses these changes too, not only the UI. Content stays editable, pages editors create stay
  fully editable, and a copy of a blueprint page is not locked. Accepts a closure that receives the user.

## [1.40.15] — 2026-09-29

### Added

- **A real phone bottom bar for the header.** The header's `show_mobile_nav` bar gets rebuilt:
  - Up to five tabs, with each nav link choosing where it shows (`everywhere`, `header` only, or
    `bottom_bar` only; the last is the way to add a Home tab).
  - An icon per link, guessed from the label when none is picked.
  - A **More** tab that opens a native bottom sheet with the links that don't fit, header-only
    links, the call to action and the languages. The sheet can be dragged down to dismiss.
  - An optional call-to-action tab.
  - `docked` or `floating` styles, and labels that are always shown, shown on the active tab
    only, or hidden.
  - The bar hides while scrolling down and while the visitor types into a field. The header's
    hamburger steps aside on phones once the bar reaches everything it did.

### Fixed

- **Switching language from the canvas header works on every device.** Locale links in the
  editor preview (the phone menu's language chips, the desktop dropdown, `<x-filamentcraft::locale-switcher>`)
  now switch the editor's locale instead of navigating the preview to a storefront URL it can't
  serve, which showed a 404 in the phone view.

- **The bottom bar marks the right tab on every page.** The active tab was picked on the server
  while the header is cached per locale, so the first page rendered after a cache flush stayed
  active on every page. It's now marked in the browser, including `#section` links while their
  section is on screen.
- **A sticky header no longer drags fixed elements with it.** `.fc-header--sticky` put
  `backdrop-filter` on the header itself, which made it the containing block for anything
  `position: fixed` inside it, including the bottom bar. The blur now lives on a pseudo-element.
- **Floating buttons clear the bottom bar.** The back-to-top/WhatsApp buttons and the floating
  dark-mode toggle now read `--fc-bottom-chrome`, the same offset toasts and the watermark already
  used, so they sit above the bar instead of on it.
- **The newsletter email field no longer collapses on phones.** It used `flex-1` inside a column,
  so its flex basis overrode the input height and it shrank to its text height. When stacked on a
  phone it now matches the button's height.

## [1.40.14] — 2026-09-28

Run `php artisan filamentcraft:upgrade` after updating: this release adds the
`filamentcraft_submissions` migration.

### Added

- **Form submissions are stored and land in an Inbox.** Contact and Newsletter submissions are
  saved to `filamentcraft_submissions` and listed in a new **Inbox** in the panel, with an unread
  badge, type, read and site filters, a detail view, and read / unread / delete actions (one or in
  bulk). It only shows submissions for sites the signed-in user can reach. Turn it off with
  `->withSubmissionsInbox(false)` or `filamentcraft.forms.inbox`.
- **Email alerts for submissions.** `filamentcraft.forms.notify` takes an address, a
  comma-separated list or an array; each gets an email per submission, with Reply-To set to the
  visitor on contact messages. A mail failure never reaches the visitor.
- **Spam defence on the public forms.** Both forms have a hidden honeypot field and a per-visitor
  rate limit (`forms.honeypot`, `forms.throttle`, default 5 per minute).
- **More than one catalog.** Register extra catalogs (courses, events...) with a `Catalog`
  implementation through `->catalogs([...])` or `filamentcraft.commerce.catalogs`; the bound
  `Storefront` stays the `products` catalog, so existing stores change nothing. The product
  listing, carousel, detail, category grid and store hero get a **Catalog** select once more than
  one is registered. Cart lines remember their catalog, prices resolve from it on the server, and
  `placeOrder()` lines include `catalog` so a mixed basket can be routed.
- **A real toast stack.** `<x-filamentcraft::toast-host />` now has a close button, swipe and
  Escape to dismiss, a timer that pauses on hover, focus and background tabs, a drain bar, a
  count for repeated messages, and a cap on visible toasts (`:max`, default 3). New `position`
  prop. `CartEvents::TOAST` accepts an optional `action: {label, url}` link (paths and http(s)
  only) and `type` as an alias for `tone`.
- **Overlay and state components.** `<x-filamentcraft::sheet>` (a native dialog: bottom sheet with
  a drag handle on phones, bottom sheet or side drawer on wider screens),
  `<x-filamentcraft::empty-state>`, `<x-filamentcraft::pills>` (single-choice chips built on real
  radios, so arrow keys, forms and `wire:model` work) and `<x-filamentcraft::skeleton>`. All are
  styled from theme tokens, work right to left, and ship their CSS in `site.css`.
- **A visitor's language is remembered.** Choosing a language with `?locale=` now carries across
  plain links on the same site for the rest of the session. Switchers name the default language
  explicitly so switching back works; hreflang and canonical URLs never depend on the session.
  Turn it off with `filamentcraft.localization.remember`. `LocaleAlternate::forSwitcher()` gives
  host-built switchers the same links.
- **Safe areas on notched phones.** Page shells now use `viewport-fit=cover`, so the safe-area
  insets the package already uses work when a site is installed to a home screen. Override it
  with `filamentcraft.layout.viewport` or the layout component's `viewport` prop.
- `filamentcraft:doctor` warns when form submissions would be discarded, fails when storage is on
  but the table is missing, lists registered catalogs and warns about sections pointing at a
  catalog nothing registers.

### Changed

- Toasts stay 4.5 seconds by default (errors 2 seconds longer) and errors are announced with
  `role="alert"`. Error toasts carry a new `fc-toast--err` class alongside the old
  `fc-toast--error`.

### Fixed

- **Language switcher links inside Livewire sections** pointed at `/livewire/update` after a
  re-render. They now point at the page the section was loaded on (new `PinsPageUrl` trait for
  your own components).

## [1.40.13] — 2026-09-28

### Added

- **`.fc-page` for host pages.** A host route rendered in `<x-filamentcraft::layout>` puts `fc-page`
  on its outer element and its headings get the site's display font and heading scale, like every
  built-in section, instead of relying on a built-in class name.
- **A scripted open state for the filter sheet.** `.fc-filter-sheet.is-open` opens the mobile filter
  sheet from Alpine or any script; the checkbox still works with JavaScript off.
- **`.fc-icon-tile--stacked`** stacks two lines in an icon tile, such as a day over a month.
- **A payment note setting on the cart and checkout.** Leave it empty for the default, or say what
  fits a storefront that doesn't take payment on delivery.
- **Muted and sale ink tokens.** `--fc-color-on-background-muted`, `--fc-color-on-surface-muted` and
  `--fc-color-danger-ink` are derived per color scheme, with matching `text-*` utilities.

### Fixed

- **The cart badge and toasts ignored Livewire.** `CartEvents::UPDATED` and `CartEvents::TOAST`
  were heard only on `document`, but Livewire dispatches on `window`, so a host component's
  dispatch never updated the built-in badge or showed a toast. The listeners now catch the event
  wherever it is dispatched, once.
- **Muted copy failed WCAG AA.** Footer text and links, the cart and checkout notes, and the
  struck-through old price now use derived muted colors that clear 4.5:1 on every shipped surface,
  and a sale price uses a derived red ink instead of the badge fill color (2:1 before).
- **The cart assumed cash on delivery.** Its note now says only that nothing is charged yet; the
  checkout keeps its cash-on-delivery note, without the em-dash.
- **The checkout section threw outside the `web` middleware.** It read the session's validation
  errors unguarded, so rendering it in a test, a cache warm or a preview without that middleware
  failed.
- **The imageless media placeholder read as a broken image.** Its monogram is smaller and fainter.

### Docs

- The custom-sections guide explains that the public `site.css` only carries the utilities the
  built-in sections use, and why a value that changes between Livewire renders must stay out of
  `x-data`. The e-commerce example documents the cart and toast events and the filter sheet's
  `is-open` hook.

## [1.40.12] — 2026-09-28

### Changed

- **`filamentcraft:install` starts you with an example site.** After the migrations it seeds the
  published `filamentcraft:starter` site (header, footer and a seven-section homepage), attached to
  your first owner record when tenancy is configured, with no prompt. Pass `--family=` to pick its
  style or `--no-example` to start empty. Install skips the example when any site already exists,
  so re-running it never duplicates one. `--example` still works but is no longer needed; the
  smaller three-section "Studio Demo" seed it used to create is gone.

### Fixed

- **"Create Site" on an empty dashboard opened nothing.** The dashboard is a table page, and Filament
  renders a table page's action modals inside the table, which the no-site state never draws. The
  empty state now renders its own modal container, so both "Create Site" buttons open the form.
- **The dashboard used a Blade Icons component.** Apps that disable Blade Icons components for
  performance broke on `<x-heroicon-o-paint-brush>`; the view now uses `@svg()`. The icon's tint also
  read Filament v3's RGB-channel variables, which are full colors in v4, so it rendered untinted.
- **Carousel dots counted slides instead of pages.** Four slides with three visible drew four dots,
  three of which scrolled to the same end and none of which then showed as current. Dots are now one
  per page, the current one carries `aria-current="true"` after a click or swipe, and their labels
  read "Go to page N of M" in every shipped language. A dot also scrolled with `scrollIntoView()`,
  which dragged the whole page sideways; it now scrolls the track only.

## [1.40.11] — 2026-09-28

### Fixed

- **In-page links reach their section.** Every section wrapper now carries its section id as an
  HTML `id`, so a button or link set to `#plans` or `#contact` scrolls to that section. Ids are
  sanitised and escaped; ids starting with `fc-` get no anchor, since that prefix is reserved for
  the package's own elements.
- **Brand Kit is scoped to the panel that sets it.** `->brandKit()`, `->brandFonts()`,
  `->brandPalette()` and `->withoutBuiltinSchemes()` wrote to `config('filamentcraft.brand')`, so in
  an app with several panels the last panel registered locked the fonts, palette and schemes of all
  of them. The kit now lives on the plugin instance and only applies on its own panel; config stays
  the app-wide default for panels without a kit. `filamentcraft:doctor` and `php artisan about`
  report each panel's kit separately. Code-registered fonts (`->registerFont()`) stay global.

## [1.40.10] — 2026-09-28

### Added

- **Section scheduling.** Every section has a Schedule group with Show from and Show until, and
  the published page only shows it inside that window. Use it for campaigns, seasonal banners and
  time-boxed header announcements. The editor canvas keeps showing every section. The sidebar
  and the canvas toolbar mark upcoming, live and ended sections. A campaign section can
  **replace** another one (the everyday hero while the Black Friday hero is live), and
  **Preview on start date** shows the page as visitors will see it when the campaign starts.
  Times follow Filament's timezone and are stored as UTC. Blueprints get
  `->schedule(from:, until:)`. Turn it off with `sections.scheduling`.

### Fixed

- A hidden FAQ section no longer emits `FAQPage` JSON-LD.

## [1.40.9] — 2026-09-27

### Changed

- **Team section thumbnail.** The preview image in the add-section picker now shows four men
  in the same illustrated style; the other thumbnails show no people.

## [1.40.8] — 2026-09-26

### Added

- **UUID and ULID primary keys.** Set `database.key_type` to `uuid` or `ulid` (or run
  `filamentcraft:install --keys=uuid`) and every FilamentCraft table and model uses them. No
  `HasUuids` needed on your side. `sites.owner_id` and the `user_id` columns follow your owner and
  `User` models' key types. An interactive install asks, preselecting your `User` model's type.
  `filamentcraft:doctor` fails when the config and the migrated tables disagree. Existing installs
  keep integer keys.
- **Swap any model for your own subclass.** Register it under `models` in the config, or run
  `php artisan make:filamentcraft-model Site`. Every package query, relation, Filament resource,
  route binding and factory then returns your class, with its scopes, casts and events.
  Overrides must extend the FilamentCraft model; anything else throws at boot.

### Changed

- FilamentCraft models are no longer `final`.

### Fixed

- Editor drafts, undo history and the autosave preference now key on the real user id. They cast it
  to `int`, so users with UUID or other string ids could share one draft slot (`'0190a…'` and
  `'0190b…'` both became `190`), and the canvas preview ignored their drafts.
- Duplicating a custom section named the copy `… filamentcraft::filamentcraft.actions.duplicate_suffix`
  instead of `… copy`.
- **Postgres:** a malformed id (a hand-edited URL, a tampered editor request) no longer throws a
  database error. Postgres rejects comparing a `bigint` or `uuid` column with `'abc'` where
  SQLite and MySQL just find nothing; FilamentCraft now treats it as "not found" everywhere.
- **Postgres:** the page search in link pickers is case-insensitive again (`LIKE` is
  case-sensitive on Postgres, so "pric" missed "Pricing Page").
- `filamentcraft:doctor` reports a `single_site_id` that isn't a valid key instead of crashing, and
  skips its content checks when the key type doesn't match the tables.

## [1.40.7] — 2026-09-26

### Fixed

- **`filamentcraft:upgrade` now applies migrations in production.** It ran `migrate` without
  `--force`, so with `APP_ENV=production` a non-interactive deploy (Forge, CI) cancelled at
  Laravel's confirmation prompt and published migrations were never applied. Both `upgrade` and
  `install` (after its own prompt) now pass `--force`.

## [1.40.6] — 2026-09-26

### Fixed

- **Catalog thumbnails for the newest sections.** Bento, Marquee, Steps, Showcase, Scroll showcase
  and Sticky reveal showed a bare placeholder icon in the **Add section** catalog. They now ship
  preview images in the same style as the rest of the catalog, and a test fails if a built-in
  section ever ships without one.

## [1.40.5] — 2026-09-24

### Added

- **AI assistant in the editor.** A topbar **Assistant** button (⌘J, also in the command palette and on
  every selected section) opens an assistant that writes a page or a whole site from a short brief
  and applies plain-language requests — "change my main color to deep teal", "add a FAQ about
  shipping after the features", "make this section punchier" — as validated, undoable edits to the
  draft. Generation is two small structured calls (plan the section types from a one-line-per-type
  catalog, then write only the copy fields of the chosen types over the picked style preset), so a
  homepage costs ~500 prompt tokens per step. Runs on the optional `laravel/ai` package; editors
  pick a *Fast / Balanced / Advanced* tier while the models behind them, per-site encrypted keys,
  usage tracking (`filamentcraft_ai_usages`) and section/page limits are all developer-configured
  under `filamentcraft.ai` — or fluently on the plugin (`->aiModels()`, `->aiDefaultTier()`,
  `->aiSiteKeys()`, `->aiUsage()`, `->aiProviderOptions()`, `->aiLimits()`). A generation also
  designs the site in one extra call: an existing scheme or a custom palette (authored as the
  `ai-brand` scheme with derived, readable text colors), a type pairing, theme settings and the
  look every written section starts from — reviewable on a card next to the plan, switchable off.
  The assistant is a slide-over with the step's actions pinned to the bottom, an edit log on the
  Ask tab (your request, a one-line reply, then one row per change; a section row selects that
  section in the canvas), and an inline "Ask AI" bar on every selected section; a request sent from
  that bar closes the assistant once it has applied. A whole-site run is one model call per request,
  chained back to back, with each page shown as queued / writing / done / failed, a retry on the
  failed one, and no duplicate page if a response is lost mid-run. Overloaded providers and
  connection timeouts get one retry inside a single deadline, then the fast tier. Ask requests
  carry the site's last brief and each section's heading, so rewritten copy stays on-brand.
  New migration: `create_filamentcraft_ai_usages`.

  <p>
    <img src="https://filamentcraft.dev/images/ai-brief.png" width="260" alt="The Generate tab's brief: business, audience, tone, style and scope">
    <img src="https://filamentcraft.dev/images/ai-plan.png" width="260" alt="The planned sections under a design card naming its reference">
    <img src="https://filamentcraft.dev/images/ai-ask.png" width="260" alt="The Ask tab as an edit log with three change rows and Undo">
  </p>
- **AI access and spending controls.** `->aiAccess(bool|Closure)` decides who may use the assistant
  (the closure gets the user and the site); `limits.requests_per_minute` (default 30) caps model
  calls per user, and `limits.monthly_tokens` sets an optional token budget per site, shown next to
  the month's usage and flagged by `filamentcraft:doctor` when usage tracking is off. `timeout` is
  now the model time one web request may spend, shared by every call in it; the design step runs
  as its own request after the plan, and sections added by one Ask request are written in a single
  call. Ask sends the last three exchanges, so follow-ups like "shorter" land, and keeps edits made
  in the settings panel while it waits for the model.
- **Generated sites no longer look generated.** The design step now reasons from a scene, a
  named real-world reference and a colour strategy before choosing colours; picks fonts from a
  curated set described by voice instead of the Inter/Playfair defaults; and a cream, sand or beige
  background is corrected in code. Plans skip sections that would need invented facts, copy uses
  `[placeholders]` instead of made-up names, quotes, clients and phone numbers, invented external
  links fall back to `#`, only one eyebrow survives per page, and feature cards get a real icon.

  <img src="https://filamentcraft.dev/images/ai-design-card.png" width="520" alt="A design card: fir green and rust, after a 1960s Oregon seed-packet label">
- **Write your own prompts.** `->aiInstructions()` adds house rules to every task or to one
  (`AiTask::PlanDesign`, `FillSections`…); a closure gets the site and task, so rules can follow a
  tenant's plan or industry. `->aiVoice()` replaces the copywriting style while the no-invented-facts
  and language rules stay. `->aiPromptUsing()` takes the last word over every request before it is
  sent, including its tier. Rules and a voice can also live in `filamentcraft.ai.prompts`, and they
  reach `FakeAiRunner` so your tests can assert on the final prompt. See
  [Your own prompts](https://filamentcraft.dev/guide/ai-assistant#your-own-prompts).
- **AI fallback steps down one tier and remembers slow models.** A failed or silent model hands the
  request to the next tier down, and any model that failed or took over 12 seconds is tried last
  for two minutes. Failed Ask requests stay in the thread with **Try again**, a note appears after
  8 seconds of waiting, and the error banner closes instantly.

  <p>
    <img src="https://filamentcraft.dev/images/ai-ask-working.png" width="260" alt="An Ask request in progress with its elapsed seconds">
    <img src="https://filamentcraft.dev/images/ai-plan-pending.png" width="260" alt="The design being chosen as its own step while the write button waits">
    <img src="https://filamentcraft.dev/images/ai-done.png" width="260" alt="The Done step as a list of changes">
  </p>

- **Four new built-in sections: Marquee, Steps, Bento grid and Showcase.** An endless logo or word
  ticker (pure CSS, pauses on hover, reduced-motion aware), a numbered "how it works" sequence, an
  asymmetric grid of mixed-size tiles, and alternating media-and-copy feature rows. Each ships the
  four preset families and is translated into every bundled language.
- **Motion effects, inspired by Aceternity UI and rebuilt in pure CSS.** The Hero and Call to
  action take a background effect (aurora, spotlight, twin spotlights, light beams, meteors, grid,
  dots, lamp, starfield) and a moving-border or glow-border button; the Hero adds a word-by-word
  reveal, a highlighted phrase and rotating words. Features cards can glow or highlight,
  Testimonials gain endlessly moving rows, Gallery and Team a focus effect, and the Timeline a
  scroll beam. Two new sections: **Scroll showcase** (a screenshot that settles flat as you scroll)
  and **Sticky reveal** (a pinned panel that follows the step being read). Everything is off by
  default, uses the theme's colours, runs right-to-left, respects reduced motion and adds no
  JavaScript to the site. See [Effects](https://filamentcraft.dev/guide/effects).
- **Hero secondary button.** The hero takes an optional outlined second button next to the main
  call to action; it shows once both its label and link are set.
- **Section builder feedback.** The preview shows a progress line while a change is on its way and
  says so when an update fails instead of failing silently; Save reads "Saving…" while it runs.
  Blocks now stack with a built-in rhythm (a Spacer replaces the gap rather than adding to it), the
  desktop preview fills the canvas instead of shrinking a 1440px page to unreadable text, and
  reopening a section lands on its structure.

### Fixed

- **An unknown tenant subdomain served another tenant's site.** Once any site is served by
  subdomain, a request for `{unknown}.{primary}` now returns 404 instead of falling through to the
  first live site.
- **Saving a custom section could silently do nothing.** If the section was deleted in another tab
  while you were building it, Save now keeps your layout as a new section; any other failure says
  so. A re-save no longer claims the section was just added to the catalog.
- **Section builder polish.** Layer names use the whole row (the hidden row actions no longer
  reserve their space), row actions and the drag handle meet the 24px target size, focus rings are
  solid, small text is 12px, the Discard changes button only appears on saved sections and says
  what it keeps, the back arrow mirrors in right-to-left layouts, and deleting a custom section
  names it. Two starter layouts used values the inspector could not show.
- **A site could take over another site's subdomain.** Custom domains were only checked against
  other custom domains, so a site could claim `acme.myapp.com` while another site owned the `acme`
  subdomain — and because a domain claim outranks a subdomain match, it served that address
  instead. Custom domain and subdomain are now checked against each other, and the platform's own
  host, its `www.` twin and the `www` subdomain are reserved.
- **The sitemap judged every language by the default one.** A page marked noindex only in its
  default language disappeared from the sitemap in every language, and a translation marked
  noindex was still listed as an alternate. Each language URL now gets its own sitemap entry, and
  only languages that are indexable are listed.
- **Changing a column count in the section builder could exceed the block limit.** Adding columns
  now respects `section_definitions.max_nodes` and warns instead of dropping the extra blocks from
  the live page.
- **The canvas toolbar vanished after restyling a section with a preset.** Applying a preset from
  the section header's **Browse presets** left the selected section with no Edit / Move / Duplicate
  / Hide / Delete toolbar until a page reload. The full canvas refresh discarded the toolbar while
  the overlay survived, and the repaint only rebuilt it when the section node itself changed.
- **The header CTA arrow pointed the wrong way on right-to-left sites.** The arrow next to the
  header's call-to-action label now mirrors under `dir="rtl"`, like the arrows on every other
  section's buttons.

## [1.40.4] — 2026-09-23

### Fixed

- **The editor topbar no longer crushes or overlaps on smaller screens.** Between 1280px and 1440px
  the view controls ran under the language picker, and below 768px button labels spilled over the
  next button. The bar now sizes itself from the space it actually has (a CSS container query, so a
  narrow window or a docked panel behaves the same), and controls leave it in priority order: first
  labels, then undo/redo, auto-save, hover controls and focus mode, then search, settings and the
  live-page link, and on phones the device switcher. Everything that leaves the bar is in a new
  **More** menu, so no action becomes unreachable. Page and language names truncate instead of
  pushing the bar wider.
- On phones the section drawer's close button no longer covers the Header card, the closed drawer
  no longer casts a shadow over the canvas edge, and it can no longer be reached with the keyboard
  while it is off-screen.

## [1.40.3] — 2026-09-23

### Changed

- **Built-in sections share one type system.** Every section heading now sits on a single fluid
  scale (`fc-title`, and `fc-title--display` for heroes) in the theme's heading font, with a
  readable lede (`fc-lede`) under it. Twelve sections — articles, comparison, contact, countdown,
  gallery, locations, newsletter, portfolio, tabs, team, timeline and video — were missing from the
  heading-font rule and fell back to the body face; they now match the rest of the page. Kickers
  are sentence case instead of tracked capitals, and card titles pick up the heading face too.
- **Image heroes are full-bleed covers.** A hero with a background image grows to most of the
  viewport, anchors its copy to the bottom over a gradient scrim, and keeps its kicker legible on
  the photo. Hero proof points are a hairline-divided fact row instead of small cards.
- **Layouts that read better by default.** Contact and newsletter are two-column (heading beside the
  form) instead of a narrow centred card, image-and-text gives the image a taller frame with no
  padded card around it, the featured testimonial is set large in the heading face, stats lay four
  items on four columns instead of orphaning the last, and the two projects under a featured
  portfolio project share the full row.

### Fixed

- The header language menu marks the active language with `aria-current`.
- Contact form message fields were one line tall; they now open at about five lines and resize vertically.

## [1.40.2] — 2026-09-08

### Fixed

- **Text settings stopped persisting and the preview stopped following typing (v1.40.1 regression).**
  v1.40.1 changed the rendered binding to `wire:model.unintrusive.blur`, but the editor bundle
  recognised only four literal `wire:model` spellings, so it no longer saw text settings at all: the
  debounced draft commit never ran, and an edit typed without clicking away was lost on reload. The
  bundle now reads the binding off whatever modifier tail the compiler renders — any `wire:model*`
  bound to a `data.*` path — so no future modifier can break the pairing again.

## [1.40.1] — 2026-09-08

### Fixed

- **A save landing mid-typing can no longer revert the field.** v1.40.0 stopped the editor's own
  debounced commit from overwriting a focused input, but the same clobber reached the field through
  any other door — an auto-save tick, or a sibling component's draft sync re-hydrating the panel.
  Livewire patches a changed property back into its input regardless of focus. Text inputs and
  textareas in the settings panel now render `wire:model.unintrusive.blur`, so Alpine skips that
  write while the element is focused. Discrete-event widgets (select, toggle, checkbox, colour
  picker) and the entangled rich editor keep their existing bindings.

## [1.40.0] — 2026-09-08

### Added

- **The section builder has the media library.** Picking an image inside a custom section now opens
  the same site-scoped gallery, upload and image editor the settings panel uses, instead of a bare
  file input. A pick that carries an alt text commits both keys, so the alt reaches the draft with
  the image. The picker, uploader, editor and usage tracking moved into a shared
  `InteractsWithMediaLibrary` concern that both the settings panel and the builder use.

### Fixed

- **Typing in a section setting no longer loses characters.** The editor commits a focused field to
  the draft 400 ms after the last keystroke, and that commit wrote the value straight back onto the
  panel's wire-modelled `data` property. Livewire diffs the property against its snapshot and
  patches the result into the input — focus or no focus — so every character typed between the
  request leaving and the response landing was overwritten. Two characters per round-trip locally,
  more on a slow connection. The commit now persists the draft without touching the property, and
  runs renderless, so the DOM stays the source of truth until the field blurs.
- **The section builder's block toolbar follows the selection, not the pointer.** Passing over a
  block armed the drag, duplicate and delete actions for a block the author had not chosen, and a
  stack of short blocks flickered a different toolbar under every pixel of pointer travel.
- **The section builder's modals opened behind its backdrop.** The backdrop's `backdrop-filter`
  became the containing block for the modal's fixed positioning and its `z-index` buried it, so an
  action modal was clipped and unreachable.

### Changed

- **The docs nav reads its version label from the changelog.** It was hand-written and had rotted
  five minors behind.

## [1.39.2] — 2026-08-08

### Changed

- **The sidebar's FilamentCraft item opens the editor in a new tab.** The editor is a full-screen
  surface that replaces the panel chrome, so it now gets its own tab and leaves the panel where the
  operator left it. The first-run fallback — no homepage yet, so the item points at the dashboard
  itself — still navigates in place.

## [1.39.1] — 2026-08-08

### Fixed

- **Section builder: select dropdowns opened onto nothing.** The builder's form skin clipped
  `.fi-input-wrp` to its rounded box, and Filament renders a non-native select's option list — plus
  a colour picker's swatch panel and a date picker's calendar — *inside* that wrapper. Any host app
  that calls `Select::native(false)` (or `searchable()`) therefore got a dropdown with the search
  box visible and every option cut off. Only the rich editor is clipped now.
- **Section builder: the hover toolbar covered short blocks.** Buttons, badges and eyebrows are
  shorter than the drag/duplicate toolbar, which sat *inside* the block and hid the content being
  edited. It now rides just above the block, dropping below only when the block is against the top
  of the viewport.

## [1.39.0] — 2026-08-05

### Added

- **`siteRoutingFields()` — hide host settings the app never reads.** A site's **Custom domain**
  and **Subdomain** are matched only by the package's own fallback route, so with
  `filamentcraft.public_routes` off — the shape every host that owns its routing runs — they now
  hide themselves in both the editor's site settings and `SiteResource`, and the slug field drops
  its "fallback when no domain is set" helper text for one that describes what the slug actually
  does. `FilamentCraftPlugin::make()->siteRoutingFields()` forces them back for apps that apply
  the `SiteContext` middleware to their own routes; `siteRoutingFields(false)` forces them off,
  and a closure receives the authenticated user. `filamentcraft:doctor` now warns when sites
  carry a host nothing will ever serve.

### Fixed

- **Enum labels are translatable.** `SiteStatus`, `TemplateStatus`, `TemplateType`, `Device`,
  `RegionName`, `RegionPlacement`, `AiCrawlerPolicy`, `RedirectStatus`, `FontCategory`, and
  `FontStyle` returned hardcoded English, so an otherwise fully-translated panel rendered
  **Draft / Live / Archived** chips in English with no key a host could override. All ten now
  resolve through `filamentcraft::filamentcraft.enums.*`, with entries in all seven shipped
  locales.

## [1.38.0] — 2026-08-04

### Added

- **`allowSiteCreation()` — withhold site creation from a panel.** Hosts where a tenant owns
  exactly one site can now close the "New store" flow: `FilamentCraftPlugin::make()
  ->allowSiteCreation(false)`. It takes a closure too
  (`fn (?Authenticatable $user) => $user?->isPlatformAdmin() ?? false`), so a platform admin can
  still create sites while tenants cannot. The gate closes every entry point rather than hiding
  buttons — the editor's action (a hand-mounted one is refused server-side), the dashboard's
  create-site header action, and `SiteResource`'s create page and route. Defaults to `true`, so
  existing panels are unchanged.

## [1.37.1] — 2026-08-04

### Added

- **A media library, scoped to the site.** A third **Gallery** tab in the editor sidebar lists every
  image the site has uploaded. Every upload a section makes is captured into it automatically, so
  the library fills itself — there is no separate "add to library" step. From the tab an author can
  upload, search, rename, write alt text, and delete; from any image setting, **Media library** opens
  a picker that reuses an image already there, and an image's saved alt text seeds the setting's alt
  field on pick. Hovering a tile reveals edit and delete; a checkbox on each tile drives multi-select
  and a bulk delete. Deleting shows how many places still use the file first — saved revisions,
  regions, and the draft currently open.
- **Filament's own image editor edits the stored image in place.** Crop or rotate an image and save,
  and the library row is repointed at the new file instead of gaining a second row that looks like
  the first. Title and alt text survive the edit.
- **`php artisan filamentcraft:media-sync`.** Backfills the library from images already placed in
  saved revisions and regions, so an existing site's gallery is not empty on first open. Takes
  `--site=` to limit it to one site.

Run `php artisan filamentcraft:upgrade` after updating — this release adds a
`filamentcraft_media` table.

## [1.37.0] — 2026-08-03

### Added

- **Every image setting now carries author-written alt text.** An **Alternative text** field sits
  under each upload — in section settings, inside repeated blocks (team members, logos, gallery
  items, portfolio projects, article cards, locations) and in theme settings. It is stored per
  locale alongside the image, so a translated page gets translated alt text. Nothing to migrate:
  existing images keep rendering, and the field falls back to today's derived text (heading, member
  name, product title) until an author fills it in. Package authors can opt a decorative image out
  with `Image::make('bg')->alt(false)`, or relabel the field with `->altLabel()` / `->altInfo()`.
- **`LocalBusiness` structured data from the Locations section.** Name, address, phone, email,
  opening hours and — when the coordinates parse — `geo`, emitted per location block. Blocks
  missing a name or address are skipped rather than published as a partial entity.
- **`VideoObject` structured data from the Video section.** Emitted only when the section has a
  cover image, which Google requires for video rich results. The pasted watch URL goes in `url` and
  the derived player URL in `embedUrl`, so a `youtube.com/watch?v=…` value no longer lands in a
  field that expects a player.

### Fixed

- **Images below the fold no longer compete with the one above it.** Every image the built-in
  sections render now carries `loading` and `decoding` hints, and the hero / store-hero cover — the
  page's largest paint — is loaded eagerly at high fetch priority instead of lazily.
- **An empty image slot no longer covers its placeholder.** `.fc-media img` forced `display: block`,
  which beat the `hidden` attribute the editor uses for an unfilled slot and painted a blank box
  over the monogram.
- **A second upload no longer lingers beside the first.** Picking a new image for a setting that
  already held one kept both in the field's state; only the newest is kept.

### Removed

- **The Timeline step icon gate shipped in 1.36.0 is not in this release.** It was reverted on
  `master` before this release was cut, so `Setting::visibleIfSection()` and the gated step Icon
  picker are absent here.

## [1.35.0] — 2026-08-03

### Added

- **`php artisan filamentcraft:upgrade`.** One command to take a newer release: it publishes the
  migration stubs added since your install, runs them, re-syncs the built-in themes, and refreshes
  the published editor assets. `composer update` only replaces `vendor/`, so a host could previously
  run a new version against an old schema and find out from a runtime error. Run it after every
  update — `--no-migrate` and `--no-assets` are there if you stage those separately. The README now
  has an **Upgrading** section.
- **`filamentcraft:doctor` names migrations you never published.** The schema check only saw missing
  columns, which meant a data-only migration could be skipped invisibly. Doctor now diffs the stubs
  this release ships against your `database/migrations` and lists exactly what is missing.
- **Host-owned fields on catalog data — `ProductData::$meta` / `CategoryData::$meta`.** A bag carried
  through untouched, read with `$product->meta('seats_left')`, for everything the typed
  physical-goods properties have no room for: seats, schedules, pricing plans, age groups.
- **Swap the product card without forking the section — `filamentcraft.commerce.card_view`.** Point
  it at your own Blade view and the product listing, the carousel and the related-products rail all
  render it, keeping the grid, filters, pagination, mobile filter sheet and empty state. A view that
  does not exist falls back to the built-in card. The README documents which of `ProductData`'s
  properties the built-ins actually render.
- **A section that fails on the live site now says so.** Published pages still drop a throwing
  section rather than break the page, but the failure is recorded per site: the editor warns once
  when you open it, and `filamentcraft:doctor` lists the section, message and count. Reports also
  carry the site, section type, mode and locale, so an error tracker names the page that lost
  content. Set `filamentcraft.rendering.show_errors` (or `FILAMENTCRAFT_SHOW_RENDER_ERRORS=true`) to
  render the failure card publicly on staging instead of a hole.
- **`CHANGELOG.md` now ships with the package.** Release notes are readable in `vendor/` instead of
  being withheld from the dist, and the shipped docs no longer link to files that were not there.

### Fixed

- **A published page can no longer lose its revision.** Publishing a template with nothing saved is
  refused instead of marking it published against no revision (a live 404 that every admin screen
  reported as healthy), and deleting a live revision demotes its template to draft rather than
  leaving the pointer dangling. A repair migration heals installs already in that state.
- **The 404 for a missing page names the actual remedy.** "Publish a template with that slug" was
  printed even when the template existed as a draft, or when the site's homepage pointed at one. Each
  case now gets its own message, and a dynamic page whose record is missing says that instead.
- **Writing a `LivewireSection` no longer costs a day.** Its view must open with the root element —
  a section is mounted as a Livewire component — and breaking that rule does not reliably throw:
  Blade's conditional markers above the root leave Livewire morphing the wrong subtree, so controls
  render but stay inert. The rule is now documented in the README with the working idiom, and with
  `APP_DEBUG=true` both shapes throw naming your class and view path.

## [1.34.0] — 2026-08-02

### Changed

- **Built-in sections now ship with a restrained visual baseline.** Default output removes ornamental glows, sheens, gradient borders, blur layers, heavy card shadows and hover lifts, while preserving purposeful imagery, content hierarchy and explicit opt-in styles.
- **Studio rounding defaults are extra-small.** Buttons, inputs and boxes/cards now default to a 4px radius across the theme tokens and built-in section primitives.
- **Hero defaults are contained and solid.** Gradient backgrounds and glass surfaces remain available as deliberate settings rather than the default presentation.

### Fixed

- **Built-in sections are covered by an anti-slop regression suite.** Every registered built-in renders with defaults and is checked for generic ornamental effect layers, preventing the catalog from drifting back toward template-like AI styling.
- **Eloquent local scopes remain available on Laravel 11.** Built-in model queries now use the compatible `scope*` convention across the supported Laravel 11/12 matrix.

## [1.33.0] — 2026-08-01

### Added

- **`filamentcraft:customize-section`.** A guided command that searches the
  built-ins and generates an application-owned subclass — either an additive
  variant with its own slug, or an explicit application-wide replacement with
  `--replace`. The subclass inherits the built-in's settings, blocks, presets,
  defaults and behaviour, so only what you override changes. `--copy-view` takes
  ownership of the Blade markup too; leave it off and upstream view improvements
  keep applying.
  - `filamentcraft:doctor` no longer warns about a slug override when the
    replacement is a subclass of the built-in — that is the supported shape.

### Changed

- **A section is only offered the look knobs its markup can answer to.** All five
  knobs used to be appended to every section, so a stats row was asked for an
  image frame and a gallery for a card style even though those classes reach no
  element in that markup. Each built-in now declares its applicable set through
  the new `Section::lookKnobs()`, and the editor's Look panel is the intersection
  — banner, footer and gallery show no Look panel at all. A custom section keeps
  all five unless it narrows them.
  - Arabic: the Look group read المظهر, the same label as every section's own
    style group, and is now الطابع; the image-frame knob reads نسبة الصورة, and
    the team section's style field no longer collides with the card-style knob.

## [1.32.0] — 2026-08-01

### Added

- **The Locations section draws a real map.** Give a location a latitude and
  longitude — pasted straight from Google Maps or OpenStreetMap, in either field,
  as a `48.8584, 2.2945` pair, a place link, a `#map=` fragment or a `geo:` URI —
  and the section plots every one of them on a live slippy map with numbered pins
  that match the numbers on the cards. No API key, no account, no third-party
  JavaScript.
  - The server resolves the zoom that frames every pin, the tiles that cover the
    canvas and where each pin lands, then emits them as percentages. The map is
    correct with JavaScript switched off and never shifts layout; the site bundle
    then re-tiles at the element's real pixel width and adds drag-to-pan, zoom
    buttons, <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + scroll and double-click zoom. Plain
    scrolling always scrolls the page.
  - Clicking a card's pin number centres the map on that location.
  - A location with coordinates and no directions link gets one built from them.
  - `map_tone` re-skins the raster from the section's own palette: `muted`,
    `tinted` (duotoned into the scheme's primary and accent) or `night`.
  - `map_source` is `auto` by default and falls back coordinates → embed URL →
    image, so a site that only ever set an embed URL renders exactly as before.
  - The map now also renders in the cards-only layout, not just the split one.
- **`filamentcraft.maps`** config: `tile_url`, `attribution`, `attribution_url`
  and `max_zoom`. The default is OpenStreetMap because it needs no setup, but its
  [tile policy](https://operations.osmfoundation.org/policies/tiles/) is
  best-effort with no SLA and warns that commercial access may be withdrawn — so
  the URL template is config, not a constant, and understands `{z}`, `{x}`, `{y}`,
  `{s}` and `{r}` for Stadia, MapTiler, Thunderforest or a self-hosted renderer.
  Set `tile_url` to an empty string and coordinates fall back to OpenStreetMap's
  own embed, still interactive, one marker.

## [1.31.0] — 2026-08-01

### Fixed

- **The theme's color scheme is finally global.** The "Default scheme" picker sits
  in the editor's *global* settings next to fonts, buttons and spacing — but it was
  the only value there that persisted onto the page you happened to have open, so
  picking a scheme restyled that one template and nothing else. It now lives on
  `Site.settings_json['color_scheme']` alongside every other global setting, and
  every template, region and host-rendered shell page renders on it. Per-page
  variation stays where it belongs: a section's own `scheme` setting.
  An idempotent upgrade migration promotes the scheme a live site already chose
  (its home page's, else the first page that carries one) onto the site row, so
  existing sites keep their look.
- **Host shell pages inherit the site scheme.** `<x-filamentcraft::layout>` and
  `RendersInSiteShell` read `Site.settings_json['color_scheme']` — a key nothing
  wrote until now, so cart, checkout and account pages always rendered on the
  package default no matter what the operator picked. Passing `:color-scheme`
  still pins one page to something else.
- **The header / footer region editor previews on the site's scheme** instead of a
  hardcoded default, so chrome is no longer authored against the wrong palette.
- **The editor canvas repaints on a scheme change.** A canvas refresh morphs
  `<body>` only, so the scheme attributes on `<html>` kept their initial value —
  the same gap `dir` / `lang` were already patched for. All four attributes now
  sync from the refreshed document.

### Added

- `filamentcraft:doctor` warns about **stranded per-page color schemes** — a site
  whose pages still ask for a scheme its own row doesn't carry never ran the
  promotion migration, so it is silently rendering on the package default. The
  warning names the site, the page and the scheme it wanted.
- `SiteColorSchemes::activeFor()` / `::setActive()` for reading and writing a
  site's global scheme from migrations, seeds, and host code.

### Upgrading

Package migrations are published, not auto-loaded, so run this once to promote the
scheme your sites already chose:

```bash
php artisan vendor:publish --tag=filamentcraft-migrations && php artisan migrate
```

`filamentcraft:doctor` tells you whether you need it.

## [1.30.0] — 2026-07-31

### Added

- **Hover-inspector toggle in the editor topbar.** Switches the whole canvas
  overlay layer off — hover outlines, the selected outline, both toolbars and
  click-to-select — so the preview reads as a plain page. The choice persists per
  browser and is re-sent on every iframe handshake, so a preview reload keeps it.
- **Delete on sidebar section rows.** A trash action on row hover, with a
  confirmation naming the section. Hidden rows keep their actions visible; locked
  rows get none.

### Fixed

- **The desktop canvas fills the available width** instead of sitting in a fixed
  1440px box between gutters. A window wider than the device width previews at its
  own width; a narrower one still lays out natively and scales down.
- **Dark mode persists across pages inside the editor.** The canvas now stores the
  visitor scheme override under an `:editor`-suffixed `sessionStorage` key, so the
  choice survives a page or region hop without ever touching the visitor's own
  `localStorage` key.
- **A republished preview bundle no longer serves stale JavaScript.** The injected
  iframe script was versioned by package version while the parent editor script
  used file mtime, so republishing assets without an upgrade left the two halves of
  the bus at different vintages — a working feature read as completely dead in an
  open tab. It is now cache-busted by mtime.
- Repository prose (reports, docs) no longer leaks class names into the shipped
  `site.css`; Tailwind's auto-detected sources are scoped to real render surfaces.

## [1.29.0] — 2026-07-31

### Added

- **Per-section look variants.** Five knobs on every section — card style, image
  frame, arrangement, corners and button weight — each emitting one class on the
  section wrapper so the built-in primitives re-skin from CSS alone. Two sites on
  the same section library can now look nothing alike. Every knob defaults to
  "Theme default", so nothing changes appearance until you pick one. Turn the
  panel off with `sections.look_variants => false`; a section can also declare
  its own subset with the `HasLookSettings` concern.
- **Mobile filters on product listings.** The filter rail becomes a sticky column
  on desktop and a bottom sheet on phones, with a Filters trigger carrying the
  active-filter count, a live result count, and clear-filters in both. Previously
  a phone visitor could not filter a catalogue at all. The sheet opens from a
  checkbox, so it works with JavaScript disabled; JavaScript adds the scroll lock,
  `Escape`, focus trap and keyboard activation.
- **Optional mobile bottom navigation on the header.** `show_mobile_nav` (default
  off) renders the header's first four nav links as a fixed bottom tab bar on
  phones, respecting `env(safe-area-inset-bottom)`. It publishes a
  `--fc-bottom-chrome` variable that the watermark and toast host read so nothing
  stacks on top of it.
- **Cart event and toast bus.** `FilamentCraft\Commerce\CartEvents` owns the
  browser event names, so a host section and a built-in header can finally talk to
  each other. `CartService` dispatches a `CartUpdated` event on every change, any
  `[data-fc-cart-count]` updates itself, and `<x-filamentcraft::toast-host />`
  ships the announcement region.
- **`RendersInSiteShell` for host-owned Livewire pages.** Applies the same locale
  rule the public renderer uses (honour `?locale=` only when the site has that
  locale, never the browser's) and pins it across Livewire updates, so a visitor
  mid-checkout is no longer dropped back onto the site default.
- **Whole-card click affordance.** `.fc-card--clickable` + `.fc-card__hit-area`:
  a card clickable as a whole that still contains its own buttons, without nesting
  interactive elements in an anchor or faking it in JavaScript.
- **`SectionData::currentRecordKey()`** — what record the page is about. The
  product carousel now drops it by default, so a "related" row on a product page
  no longer leads with the product you are already looking at.
- `--fc-card-media-ratio`, `--fc-cat-ratio` and `--fc-gallery-ratio` so card and
  gallery frames can be re-themed by inheritance instead of inline styles.
- `.fc-tag--inline` for reusing the pill as an ordinary in-flow chip.
- `FILAMENTCRAFT_SOFT_DEGRADE` env switch for the attribution link.

### Fixed

- **Livewire sections now repaint in the editor preview.** A `wire:id` root was
  skipped wholesale by the canvas morph, so every `LivewireSection` ignored colour
  scheme, preset and setting changes until the iframe was reloaded by hand. The
  canvas now adopts the server's freshly rendered node and re-registers the
  component, and leaves it alone when only Livewire's own bookkeeping differs.
- **Dark mode survives a `wire:navigate` hop.** The pre-paint restore ran once and
  never again, so the first internal link dropped the visitor's choice back to
  light. It now re-applies on `livewire:navigated` — and clears the override when
  nothing is stored, so a page can get back to light too.
- **Two scrollbars in the editor's settings rail.** Filament renders toggle-button
  radios as `position: absolute` inside a static wrapper, so their containing block
  fell through to the rail, which then never clipped them and grew a second
  scrollbar next to the panel's own as soon as a settings group was expanded.
- **Card badges survive a hidden image frame.** "Sale" / "New" / "Sold out" are
  anchored to the card instead of the media frame, so a card variant with no
  photography keeps its badge.
- **Header icon controls meet the 44px touch target** both platform vendors ask
  for, without changing their painted size.

## [1.28.4] — 2026-07-30

### Fixed

- **Preview iframe now truly clips to the phone's rounded corners.** The device
  shell is CSS-scaled, and under a transformed ancestor Chromium promotes the
  iframe to its own layer that ignores `border-radius` clipping — so the bottom
  bar still spilled over the bezel. The frame now uses `clip-path`, which clips
  the composited iframe layer reliably. Supersedes the 1.28.3 attempt.

## [1.28.3] — 2026-07-30

### Fixed

- **Mobile/tablet preview no longer spills past the phone's rounded corners.**
  Browsers don't clip an `<iframe>` to its parent's `border-radius`, so the
  site's bottom bar and buttons overflowed the device mockup's rounded chin. The
  preview iframe now carries its own bottom corner radius.

## [1.28.2] — 2026-07-30

### Fixed

- **Carousel arrows now point the right way in RTL.** The prev/next chevrons
  were hard-coded left/right, so on Arabic and other RTL sites they contradicted
  the (already RTL-aware) scroll direction. The icons now mirror in RTL.

## [1.28.1] — 2026-07-30

### Fixed

- **Tier reporting now works on installs that published the config file.**
  `filamentcraft:install` publishes `config/filamentcraft.php`, and a file
  published before 1.28.0 has no `public_key` entry — which shadowed the
  package default and left every key reading as untiered. The signing key now
  lives in code, with config as an override for anyone self-signing.

## [1.28.0] — 2026-07-30

### Added

- **Your license key now tells you which tier it is.** Keys issued from today
  carry their tier, signed so it cannot be edited, and
  `php artisan filamentcraft:doctor` reports it — `License allowance (Studio —
  2 of 5 sites)`. Verification happens locally against a key shipped in the
  package; nothing contacts a server, as before.
- Doctor warns when an install holds more sites than its tier covers, so an
  agency can see at a glance whether a project needs its own license.

### Notes

- **Nothing is enforced from this and nothing is blocked.** Project counts are
  license terms. The count is per install, so it cannot see sites a license
  runs elsewhere — a ceiling would penalise a single multi-tenant install while
  missing an install-per-client setup entirely.
- Keys issued before this release carry no tier and report no ceiling. They
  keep working exactly as they did, forever; there is no need to reissue.

## [1.26.1] — 2026-07-27

### Added

- **Edit a block straight on the canvas.** Pointing at a block raises a small
  toolbar on it — drag to move, add space above or below, duplicate — each
  labelled on hover, so the common edits no longer need a trip to the structure
  tree.
- **Dropping a layout onto a canvas that already has content adds a spacer
  between them**, instead of stacking the two flush as one run-on section.

### Fixed

- **A custom section's settings are listed flat.** Each block used to get its
  own collapsible group, so editing a three-card feature section meant opening
  nine cards to reach nine fields. Fields now sit in document order with the
  block's name on the field itself — `Heading`, or `Button · Label` for a block
  with several editable props. Existing sections pick this up the next time they
  are saved.
- **An image uploaded in the builder now shows in the preview.** Livewire reports
  a finished upload at its nested state path, which no control owned, so the file
  was discarded before it reached the draft — the section only picked the image
  up once it had been saved and placed on a page.
- **The canvas drag handle sits on the block it drags.** It is fixed-positioned
  but was offset from its static flow position, so it parked near the foot of
  the document no matter which block was selected.
- **A custom section's hover label drops the type namespace** — the canvas
  toolbar read `Custom::Get Started` where the section is just "Get Started".

## [1.26.0] — 2026-07-27

### Added

- **No-code section builder.** Editor users can now design their own section
  types in the browser — no PHP, no release. They compose one from 25 block
  primitives (or start from one of 24 curated layouts), arrange it on a live
  canvas or in a structure tree, style each block from theme tokens, and save
  it. The result lands in the **Add section** catalog beside the built-ins and
  can be placed as many times as you like, each instance holding its own
  content.
- **The settings panel writes itself.** Every editable prop bound while building
  becomes a setting on the saved section, grouped by the block it came from, so
  the person who builds a section and the person who fills it in do not have to
  be the same person. Rich text gets a rich editor, images an upload, icons the
  picker.
- **Custom sections behave like built-ins.** They are cacheable, honour colour
  schemes and Brand Kit limits, render per locale, and re-saving one bumps a
  version counter that folds into the fragment-cache key — so a section
  invalidates its own cached HTML without a manual flush.
- **Fenced for untrusted operators.** Definitions resolve only within their own
  site, trees stop at four levels and a configurable node cap, the HTML block's
  markup runs through the shared sanitizer with `<script>` behind an opt-in
  `allow_custom_code`, and every control value is validated against its declared
  option set or numeric bounds before it reaches the tree. Deleting a definition
  that pages already place tells you how many first.
- **New docs page** at `/guide/section-builder`, with `filamentcraft:doctor`
  auditing stored definitions.

### Fixed

- **Storefront layouts no longer collapse when the host ships its own Tailwind
  build.** Both bundles emit the same utility names, and unlayered, a host's
  `.grid-cols-1` landed after our `lg:grid-cols-4` at equal specificity and won
  on source order — flattening every responsive section to a single column. The
  stylesheet now declares an explicit cascade-layer order, so our utilities beat
  a host's layered output while any **unlayered** host CSS still overrides us and
  deliberate storefront overrides keep working.
- **Abandoned builder drafts no longer consume a site's section allowance.** A
  closed browser tab used to leave a draft row that counted against the limit
  forever; only saved sections count now, and stale drafts are swept.
- **Uploading a file into a setting that cannot hold one no longer 500s** with
  `Serialization of 'TemporaryUploadedFile' is not allowed`. Draft values are
  sanitized through one shared path for both the builder and the settings panel.
- **An off-shape section icon can no longer take the editor down.** The icon
  renders in the section rail on every load, so an unresolvable name is coerced
  back to the default rather than trusted.
- **Closing a saved section from the builder no longer discards it.** The back
  control is non-destructive once a section has been saved, and confirms only
  when there is unsaved work to lose.

## [1.25.0] — 2026-07-24

### Fixed

- **The preview stays where you are working.** Reordering, moving, hiding, or
  restyling a section no longer snaps the canvas back to the top of the page —
  the preview re-anchors to the section you are editing after every refresh.
- **Auto-save is now off by default**, with a longer debounce when you turn it
  on, so an editing session no longer writes a draft on every keystroke.

## [1.24.0] — 2026-07-23

### Added

- **Per-locale headers, footers, and announcement bars.** Regions are now
  locale-bucketed exactly like page content: each locale of a multi-locale site
  gets its own header/footer/announcement, editable independently through the
  same locale switcher, copy-from-locale, and empty-locale states the page
  editor already has. A locale you have not translated yet falls back to the
  default locale's region on the public site, so nothing renders blank.

### Fixed

- **Existing regions upgrade in place.** A shipped migration wraps every stored
  region's current content into its site's default-locale bucket, so live sites
  keep rendering unchanged and pick up per-locale editing without data loss. The
  renderer also tolerates an un-migrated region, so a host that updates the
  package but delays `php artisan migrate` never 500s. `filamentcraft:doctor`
  now flags any region still on the legacy shape.

## [1.23.0] — 2026-07-23

### Added

- **Gate who can open the builder.** A new `canAccessUsing()` plugin setter
  takes a closure — passed the authenticated user — that decides whether the
  builder is reachable. When it returns `false` the dashboard, the editor, and
  the advanced resources all drop out of navigation **and** return `403` on
  direct URL access, so a plan/licence/Gate check has a single wiring point with
  no bypass. Omitting it leaves the builder open to every panel user, as before.

### Fixed

- **A missing `filamentcraft_sites` table no longer 500s the whole panel.** On a
  host that registered the plugin but had not yet run `filamentcraft:install`,
  navigation rendering resolved a site on every page and threw an uncaught
  `QueryException`, taking down every panel route — not just the builder. Site
  resolution now probes the table first and degrades to "no site" instead.

## [1.22.0] — 2026-07-18

### Added

- **In-editor preview link navigation.** Clicking a storefront link in the
  editor canvas — a product card, a category tile, or a Shop / Cart / Checkout
  button — now switches the editor to the page that renders it and previews the
  clicked record, instead of the click being swallowed. The destination page is
  resolved from the sections each page contains (a Product Detail section marks
  the product page, Cart the cart page, Product Listing the shop/category page),
  so it needs no configuration; product and category links carry the clicked
  slug so the destination previews that exact record, and the topbar page
  dropdown re-syncs automatically.

## [1.20.1] — 2026-07-16

### Fixed

- **Doctor's primary-domain warning was misleading.** It claimed an empty
  `filamentcraft.domain.primary` degrades "subdomain resolution". Inbound
  subdomain matching reads `APP_URL`'s host and never touches that key —
  `domain.primary` only affects *generated* public URLs. The warning now says
  so.
- **`install --folio` overstated what it does.** Its help text and console
  output claimed it wires Folio routing; it scaffolds
  `resources/views/storefront/` and prints the `Folio::path(...)` line for you
  to register yourself. Text corrected — behaviour unchanged.
- Stale docblocks on `SiteThemeSettings` (reserved keys) and `FontCatalog`
  (font count).

### Documentation

- Audited every docs page against source and fixed 35 false or misleading
  claims. The material ones: the install guide promised Templates/Editor
  sidebar entries that need `->showAdvancedResources()` (off by default); the
  public-routing guide told you to set `domain.primary` for wildcard
  subdomains, which silently resolves the wrong tenant when `APP_URL`
  differs; the cache reference had taggable stores backwards (`array` caches,
  `file` — Laravel's default — does not); the editor guide documented a right
  settings column and "New page"/"Manage" controls that don't exist; and
  `only([...])`, `FontCatalog::flush()`, and `Range::unit()` were documented
  with signatures that throw or don't reach CSS.

## [1.20.0] — 2026-07-16

### Added

- **SEO & GEO pack.** Server-rendered SEO and AI-search optimisation as a
  first-class feature: `/sitemap.xml` (honest lastmod + hreflang alternates),
  `/robots.txt` with a per-site AI-crawler policy, `/llms.txt`, and IndexNow
  submission on publish — all registered only when `public_routes` is on and
  each toggleable under `filamentcraft.seo`. Per-page SEO lives in the editor
  (Search engine + Social tabs with live SERP/share-card previews, canonical
  override, indexing toggle) and is stored per locale on `templates.seo_json`.
  Site defaults (title suffix, description, share image, organisation
  profiles, staging noindex) live in Site settings → Search & AI. All head
  output flows through one `SeoResolver` chokepoint (Open Graph, Twitter
  card, hreflang, JSON-LD). Renaming a slug offers a chain-collapsing 301
  redirect. Answer bots are never blocked — only training bots are
  toggleable.
- **Doctor overhaul.** `filamentcraft:doctor` now runs ~35 grouped checks
  (Environment / Database / Panel / Configuration / Themes / Sections /
  Content / SEO / Assets / License) with `--json` for CI and `--strict` to
  fail on warnings. New diagnostics include: upgrade-migration columns,
  wrong-typed config values (quoted `.env` booleans), tenancy wiring
  (mode / owner model / `single_site_id`), cache store existence + tag
  support, uploads disk + php.ini upload limits, published pages and regions
  referencing unregistered section types, legacy payloads, published
  templates without a revision, commerce sections without a `Storefront`
  binding, stale published assets after an update, missing Vite manifests,
  and the SEO gaps above. Doctor also boots each panel's plugin so console
  runs see the same section/theme registries as browser requests.
- **`Color::allowAlpha()` now works.** The modifier switches the compiled
  `ColorPicker` to `rgba` format so end users can set an opacity; the color
  transformer reads `rgba(…)` / `rgb(…)` strings back into a `ColorValue`
  (with `->alpha`). It was previously a no-op.
- **`RichText::inline()` now works.** An inline rich-text setting compiles to
  a `RichEditor` with a reduced toolbar (bold, italic, underline, strike,
  link) and no block-level tools — for short fields like an eyebrow or
  caption. It was previously indistinguishable from the full editor.

### Fixed

- **Host section shadows are now stable across panel and public boots.** A
  host section sharing a builtin slug used to win on public routes but lose
  on panel routes (the editor rendered a different class than the live
  site), because panel boot blindly re-registered every builtin. Builtins now
  register only when the slug is free, and disabling them only forgets slugs
  the builtin itself still holds.
- **A misconfigured `filamentcraft.cache.store` name degrades to uncached
  rendering** instead of erroring on every cached section render. Doctor
  reports the bad store name.
- **An unknown public path now 404s** instead of falling back to the home
  template, so a typo'd URL can never be indexed as duplicate homepage
  content.

### Removed

- **Dead `enable_dark_mode_toggle` setting on the Studio theme.** The checkbox
  affected nothing — the visitor scheme toggle is gated by each section's
  `show_scheme_toggle` — so it and its translations were removed.

## [1.19.1] — 2026-07-11

### Fixed

- **No per-request log noise for valid configurations.** The v1.19.0 runtime
  warnings for unregistered theme slugs and section slug overrides fired on
  every render for legitimate setups (token-only Theme rows, intentional
  built-in shadowing). Both diagnostics now live in
  `php artisan filamentcraft:doctor` instead: orphan theme rows keep their
  WARN (with a note that token-only rows are fine), and the section registry
  records slug overrides that doctor reports with both class names.

## [1.19.0] — 2026-07-11

### Added

- **`php artisan filamentcraft:doctor`.** One command that diagnoses the whole
  installation — migrations, panel plugin wiring, registered themes vs. Theme
  DB rows, orphaned theme slugs, live sites (and published homepages when
  `public_routes` is on), the storage symlink, and published editor assets —
  printing a remediation hint under every failed check.
- **`php artisan about` integration.** The Laravel about screen now reports the
  installed FilamentCraft version, registered theme/section counts, tenancy
  mode, public-routes state, and whether a license key is set.
- **Enum options for `Select` and `Radio`.** `->options(MyEnum::class)` now
  works the way Filament's own fields do — values come from the backed enum,
  labels from `HasLabel` (falling back to headlined case names).
- **`->helperText()` on every setting** as a Filament-familiar alias of
  `->info()`.
- **Interactive example seed.** A bare interactive `filamentcraft:install` now
  offers to seed the example site so first-time users land on a working page.

### Changed

- **A broken section can no longer take down the whole page.** If a registered
  section throws while rendering (missing Blade view, bad code), the editor
  preview shows a "failed to render" card naming the error; published pages
  report the exception and skip the section. Intentional `abort()`s still
  propagate.
- **Silent failures now speak.** Unknown theme slugs log a warning naming
  `filamentcraft:sync-themes`; section slug collisions log both class names;
  the public 404s explain what to publish/create; `Setting`/`Block` id
  validation errors describe the rule in plain language with an example.
- **Install and make-commands guide the next step.** Install names the exact
  panel-provider file to register the plugin in, points to
  `filamentcraft:starter` and `doctor`, and skips DB-dependent steps when
  migrations are declined; `make:filamentcraft-section` only claims
  auto-discovery when the class actually lands in `app/Sections`;
  `make:filamentcraft-theme` prints the required `sync-themes` follow-up.
- **Config cleanup.** Removed five dead keys (`prefix`, `route_prefix`,
  `routes.public_locale_fallback`, `assets.dist`, `themes.paths`) and
  documented `editor.enabled`, `cache.ttl`/`tag_prefix`, and `domain.primary`.
- **Complete IDE autocomplete.** The `FilamentCraft` facade docblock now covers
  the navigation setters, blueprint registration, advanced-resources toggle,
  and the correct `viteBuild()` signature.

### Fixed

- `Section::defaults()` implementations that omit the `settings` or `blocks`
  key no longer crash the Add-section modal or blueprint seeding.
- `LivewireSection` without a `$view` now fails with the same descriptive
  `LogicException` as `BladeSection` instead of a framework error.

## [1.18.0] — 2026-07-11

### Added

- **Host locale URL strategies (`localeUrlsUsing`).** Hosts that resolve the
  visitor locale from their own routing (locale-prefixed paths, sub-domains)
  can now register a closure —
  `FilamentCraftPlugin::localeUrlsUsing(fn (Site $site, string $locale, bool $isDefault): ?string)`
  — and the built-in header language switcher plus every `LocaleAlternate`
  consumer (hreflang tags, the `<x-filamentcraft::locale-switcher>` component)
  emit those URLs instead of the default `?locale=xx` query strategy. The
  header section turns fragment caching off while a resolver is registered,
  since host URLs are path-dependent.

### Fixed

- **Sections now render (and cache) in the requested locale.** `__()` calls in
  section views that omitted the explicit locale argument resolved against the
  app locale, so a `?locale=fr` page rendered — and per-locale fragment caching
  then froze — English strings ("Most popular", "Learn more", nav aria labels).
  `SectionRenderer` sets the app locale for the duration of every section
  render and restores it afterwards.
- **Header locale dropdown closes on outside click and Escape** instead of
  staying open until the trigger is clicked again.
- **Checkout shipping fee can no longer be tampered with.** The shipping fee /
  free-shipping threshold the checkout section posts as hidden inputs are now
  HMAC-signed (`ShippingSignature`); a devtools edit that zeroes the fee (or
  strips the fields) rejects the order instead of placing it with free
  shipping.
- **Checkout re-validates the cart against the live catalog.** Lines whose
  product disappeared after add-to-cart no longer reach the host's
  `placeOrder()` (previously they could crash checkout or place mismatched
  orders), and a line that has gone out of stock since being added rejects the
  order — mirroring the guard `add` already enforced.
- **Checkout form field ids are namespaced per section instance**
  (`fc-co-name-{sectionId}`), so two checkout sections on one page keep valid
  label associations.
- **A paused site's custom domain fails closed.** `DomainResolver` no longer
  falls through to the subdomain lookup when a non-live site claims the exact
  domain — previously an unrelated live site with a matching subdomain could be
  served under the paused site's host.
- **In-flight setting edits survive editor navigation.** A settings-field edit
  still inside its 400 ms commit debounce was lost when the next click switched
  the locale, page, or site; pending commits now flush on pointerdown before
  any navigation handler runs.

## [1.17.1] — 2026-07-09

### Fixed

- **Checkout success page 500 on newer Blade compilers.** The checkout view
  mixed `@php(...)` inline directives with `@php … @endphp` blocks; on recent
  Laravel versions two consecutive inline directives after a block mis-compile
  into a `ParseError`. All inline `@php(...)` in the checkout view now use the
  block form.

## [1.17.0] — 2026-07-09

### Added

- **Visitor dark-mode toggle.** The Header and Footer sections gained an opt-in
  sun/moon switcher (`show_scheme_toggle`) with inline or floating-button
  placement. Clicking it flips a `data-fc-scheme-override` attribute on
  `<html>` — `DesignTokenCompiler` now pre-renders a pure-CSS override layer
  for every scheme, so the whole page (pinned sections included) re-tokens to
  the dark scheme with no framework JS. The choice persists in `localStorage`
  and a pre-paint script in the layout head restores it before first paint (no
  light flash). Accessible (`aria-pressed`, focus ring), RTL/safe-area-aware
  floating variant, reduced-motion-friendly transitions, translated in all
  seven locales, and documented in the Color Schemes guide. The persisted
  choice is scoped per site, the editor canvas ignores it (authors always see
  the authored scheme), and floating buttons reparent to `<body>` so a sticky
  header's `backdrop-filter` can't trap them.

## [1.16.2] — 2026-07-08

### Fixed

- **Banner/announcement section wrapped awkwardly on narrow screens.** The
  icon broke onto its own line above the text and the floating pill's
  `rounded-full` deformed once the copy wrapped. The icon now stays inline
  with the (centered) text, and the floating card hugs its content with a
  softer radius on small screens (`rounded-2xl` → `rounded-full` from `sm:`).

## [1.16.1] — 2026-07-08

### Fixed

- **Mobile/tablet preview squashed on short screens.** The device mockup was
  sized with `min(100%, …)`, so a small viewport height shortened the phone
  and distorted its aspect ratio. The mockup now renders at its native size
  and CSS-scales down uniformly to fit the canvas (the same transform
  approach the desktop shell uses), with a small gutter for its drop shadow.
  Tall screens still cap at the device's native size.

## [1.16.0] — 2026-07-08

### Added

- **Canvas section hover toolbar.** Hovering a section in the editor preview now
  draws a teal outline with a floating toolbar — section name chip plus edit,
  move up/down, duplicate, hide, and delete — so sections can be managed
  directly on the canvas without the sidebar. Move buttons disable at the
  first/last position, locked sections expose only the name and edit, and the
  selected section keeps a persistent outline + toolbar (the editor now sends
  `section:select` to the iframe; its handler previously never received it).
- **`section:toggle-hidden` protocol message** and a `data-fc-section-locked`
  wrapper attribute backing the new toolbar.

### Changed

- **Sidebar section rows slimmed down.** The per-row hover actions (hide, move,
  duplicate, delete) moved to the canvas toolbar; rows show just the drag
  handle and label. Hidden sections don't render in the canvas, so their row
  keeps an always-visible "show" toggle as the way back.

### Fixed

- **Settings panel crashed for image settings stored as URL strings.** Stored
  image values support a plain URL string or a `{path, alt}` map, but both
  reached Filament's `FileUpload` raw state unwrapped and fataled in
  `BaseFileUpload::getUploadedFiles()` (`foreach` on a string). Image-typed
  values — in section settings and repeater blocks — are now coerced to the
  file-list shape on hydration, with regression tests for both shapes.

## [1.15.0] — 2026-07-04

### Fixed

- **Cart quantity update crashed with a `TypeError`.** The storefront cart's
  quantity stepper posts `qty` as a string; `CartController::update()` passed it
  straight into `CartService::setQty(int $qty)`, and under `declare(strict_types=1)`
  PHP refused the coercion. Quantities now cast at the boundary (matching `add()`
  and `checkout()`), with regression tests covering both the increment and the
  quantity-zero-removes-the-line paths.

### Improved

- **Every built-in section now honours every setting it exposes.** A full audit of
  all 32 sections closed the gaps where a control was declared but did not change the
  render: the four `shape` values (clean / contained / layered / wireframe) now render
  four visibly distinct treatments in every section and are independent of
  `surface_style` / `surface` / `media_placement`; product-listing `columns` honours
  its `4` option; the logo wall's `tone` applies to text logos, not only images;
  `density` now scales card padding on mobile, not just desktop; and several other
  option values that previously rendered identically are now differentiated.
- **Cleaner empty states.** Clearing a heading, label, or announcement no longer leaves
  a broken empty element — primary text nodes across the pack collapse gracefully,
  matching the established `data-fc-hide-empty` pattern.
- **Contrast, accessibility, and polish.** Removed hardcoded hex colours in favour of
  theme tokens (contact, store-hero, video); the store-hero banner stays legible when
  no image is set; product galleries show an active-thumbnail state; disabled buttons
  no longer animate on hover; the eyebrow hairline is RTL-correct; and imageless media
  tiles share one refined monogram placeholder instead of a faint icon. The site header
  CTA now uses the primary-button primitive, and a sticky header respects surface shapes.

## [1.14.0] — 2026-07-03

### Added

- **Eleven new built-in sections — the most-used blocks from every major builder.**
  **Team** (profile cards / large portraits / minimal list, socials, initials fallback),
  **Gallery** (grid / masonry / carousel, ratio + caption controls),
  **Timeline** (horizontal steps / vertical rail / alternating sides, number / icon / dot markers),
  **Video** (YouTube / Vimeo / file; privacy-friendly `youtube-nocookie` embeds, lazy-loaded,
  with a JS-free `srcdoc` cover facade), **Articles** (card grid or featured + list),
  **Portfolio** (grid or featured case study, result-metric badges),
  **Tabs** (underline / pills / boxed, top or side placement, full W3C APG tablist semantics
  with a stacked no-JS fallback), **Comparison** (semantic 2–3 column table, highlightable
  "us" column, yes/no/free-text cells), **Countdown** (live-ticking tiles, expired state,
  cache-exempt), **Locations** (map embed with a strict URL allowlist + location cards), and
  **Announcement Bar** (full-width bar or floating pill, brand / surface tones, dismissible
  with per-section persistence). Every section ships Content / Layout / Style controls,
  four family presets (`modern` / `editorial` / `bold` / `elegant`), believable defaults,
  and names translated into all seven bundled languages.
- **Reusable carousel primitive.** `<x-filamentcraft::carousel>` +
  `<x-filamentcraft::carousel.slide>` wrap any section content in the same accessible,
  dependency-free scroll-snap carousel the product carousel uses: W3C APG region/slide
  semantics, arrow controls, new dot pagination (grouped-button pattern), keyboard-scrollable
  track, `scroll-snap-stop`, RTL-aware navigation, and reduced-motion support. Slides-per-view
  and gap are per-instance CSS variables.
- **Carousel layouts for existing sections.** Testimonials and Logo Cloud gained a
  `Carousel` layout option, and the Team, Gallery, and Product Carousel sections ride the
  same primitive.
- **Storefront JS modules** (all progressive enhancement, zero dependencies): APG tabs
  (roving tabindex, RTL-aware arrow keys, Home/End), countdown ticker, and banner dismissal
  backed by `localStorage`.

### Changed

- **Style-control parity for commerce and form sections.** Cart, Checkout, Contact,
  Newsletter, Category Grid, Product Listing, Product Carousel, and Product Page now expose
  the same `Density` control as the content sections (their vertical rhythm was previously
  hardcoded), and the Contact textarea now uses the `.fc-input` primitive.
- **Stats `Band` layout is now a real band** — a single shared surface with divided,
  centered figures — instead of rendering identically to the grid.
- **Carousel slides upgraded to APG semantics** (`role="group"` + `aria-roledescription="slide"`,
  labelled track) and the track is keyboard-focusable.
- **Leaner settings-panel helper text.** Field hints now appear only where the behaviour is
  non-obvious (magic values, constraints, hidden interactions) and are kept to one short line,
  instead of restating the label. Trimmed or removed across Hero, Store hero, Video, Cart,
  Gallery, Banner, Comparison, and Locations.
- **Stronger defaults for the new sections.** Gallery blocks that carry a caption but no image
  now render as designed gradient tiles on the live site (fully empty blocks are still skipped;
  the dashed upload hint remains editor-only), gallery ships six starter tiles, and Tabs panels
  default to the contained card frame with the tab's icon leading image-less panels.

### Fixed

- **Locations split layout no longer overflows the section.** Cards in the map + cards layout
  stretched to the full grid-row height and painted over whatever came after the section;
  full-height cards now apply only in the cards-only grid.

### Removed

- **The hero's `Custom padding` control.** Vertical rhythm is owned by the `Height` presets
  (compact / comfortable / airy) like every other section; a per-section free-form padding
  override fought the page rhythm and the theme's section-spacing token. Stored values from
  existing sites are ignored harmlessly. (The `Spacing` setting type itself is unchanged and
  remains available to custom sections.)

## [1.13.1] — 2026-07-01

### Added

- **Accessible product-carousel controls.** The product carousel now ships keyboard- and
  screen-reader-friendly previous/next controls (labelled, focus-managed, `aria`-wired and
  translated into all seven bundled languages), with a config toggle and the supporting CSS/JS.

## [1.13.0] — 2026-06-28

### Added

- **E-commerce section pack — turn any FilamentCraft site into a storefront.** Seven new
  built-in sections: **Store hero**, **Category grid**, **Product carousel**, **Product
  listing** (with server-side category / price / sort / search filters), **Product page**,
  **Cart**, and **Checkout**. They are fully **data-driven** — you choose *what* to show
  (a collection, a category, a limit), never the product data itself.
- **`Storefront` contract + DTOs** (`ProductData`, `CategoryData`, `CatalogQuery`,
  `OrderResult`, `CustomerDetails`). Bind your own implementation over your Eloquent models
  to feed the sections; the package ships `NullStorefront` as the default so the sections
  degrade to a tidy "connect your catalog" empty state until a store is wired.
- **JS-free session cart + cash-on-delivery checkout.** `CartService` (session, namespaced
  per site) stores only product references — **prices always resolve server-side from the
  `Storefront`**, never the client. Plain form-POST cart routes
  (`filamentcraft/cart/{add,update,remove,checkout}`) work with no client runtime and never
  trip Livewire's stateless-update 419. Checkout places the order via `Storefront::placeOrder()`.
- **Commerce CSS primitives** in `site.css` (`fc-product-card`, `fc-price`, `fc-tag`,
  `fc-ratingstars`, `fc-qty`, `fc-option`/swatch, CSS-only `fc-gallery`, `fc-filter`,
  `fc-chip`, `fc-summary`, `fc-cartbar`, `fc-pay`, `fc-steps`) — token-driven, RTL-safe,
  reduced-motion aware, no hover-scale. Images degrade to a designed gradient placeholder.
- Storefront UI strings (`commerce.*`) translated across all seven locales.

### Added (core)

- **`Section::cacheable()`** (default `true`). The renderer skips the fragment cache for
  sections whose output depends on the request (filters), the session (cart), or a fresh
  CSRF token (forms) — the listing, product, cart and checkout sections opt out.

## [1.12.2] — 2026-06-27

### Changed

- **The `elegant` starter family now has a simple header and richer content.** The header
  is a single-row split layout (brand left, nav + one CTA right) instead of a tall stacked
  centered block; the capabilities section is six considered editorial cards instead of
  three sparse tiles; and the testimonials section shows three quotes instead of one. Only
  the elegant family changes.

## [1.12.1] — 2026-06-27

### Fixed

- **The `elegant` starter family read as sparse and empty.** It now uses comfortable (not
  airy) density, contained section shapes (real card structure instead of borderless
  surfaces), and a cards features layout — so the minimal premium aesthetic looks
  intentional rather than unfinished. The other three families are unchanged.

## [1.12.0] — 2026-06-27

### Added

- **Preset-driven starter sites in four style families.** Every built-in section now ships
  four aligned presets — `modern`, `editorial`, `bold`, `elegant` — sharing slugs across all
  sections, so picking one family yields a cohesive, on-brand site. A new parametric
  `StarterSiteBlueprint::seed(StarterFamily::Modern, $owner)` provisions a complete, published
  seven-section homepage (hero → logo cloud → features → stats → testimonials → pricing → CTA)
  plus matching header and footer regions in a single line — the one-liner DX for a
  tenant-created hook.
- `StarterFamily` enum (value doubles as the shared preset slug; ships label/color/icon
  contracts and `::options()` for Filament selects), the `filamentcraft:starter` command, the
  idempotent `StarterSiteSeeder`, and the `filamentcraft.starter.family` config key.
- `BlueprintSection::fromPreset()` and `Preset::findIn()` — fill a blueprint section from a
  section's own family preset; the editor's preset picker reuses the same lookup.
- **Multilingual storefront primitives.** New `<x-filamentcraft::hreflang>` (emits
  `rel="alternate"` + `x-default` SEO tags) and `<x-filamentcraft::locale-switcher>` (a
  visitor-facing, RTL-aware, theme-token-styled language switcher with native labels), backed by
  the `FilamentCraft\Support\LocaleAlternate` value object / builder and `Locales::nativeLabel()`.
  Both render nothing for single-locale sites and support custom URL strategies via an `urlFor`
  closure (path-prefix, query-param, sub-domain).
- **Reworked editor language switcher.** Full keyboard accessibility (Arrow/Home/End,
  type-ahead, Escape-returns-focus, roving `tabindex`, `role="menu"`), `aria-current` on the
  active locale, live translation-status (an _Empty_ tag on untranslated locales, an
  "N of M translated" header, an amber pip on the trigger), an RTL badge, an unsaved-changes
  confirmation before switching, a copy-content-from-any-language modal, and a Manage-languages
  shortcut.
- **Localization & RTL guide** in the docs, plus a multilingual feature card and differentiator
  keywords on the docs home page.

### Changed

- The six bundled translation files (`fr`, `es`, `de`, `pt`, `ja`, `ar`) are back to full key
  parity with English (they had drifted ~46% behind, rendering raw translation keys in the
  editor for non-English admins). A new parity test guards against future drift.
- Active-locale resolution is centralised in a shared `InteractsWithLocale` editor concern,
  removing the same logic that was duplicated across six Livewire components.

### Security

- The editor active locale (`?locale=`) is now re-clamped to a site-opted-in code on **every**
  request, not just on mount — closing a vector where a tampered locale could persist an
  unsupported locale bucket into a template's `sections_json`. Copy-source locales are validated
  against the site's configured languages as well.

## [1.10.2] — 2026-06-24

### Added

- **Configurable editor control density.** A new `filamentcraft.editor.control_size` config
  (`compact` | `comfortable` | `spacious`, default `comfortable`) sizes the settings-panel
  enum/toggle-button controls. The value is projected onto the editor root as
  `data-fc-control-size` and drives `--fc-ctl-*` CSS tokens.

### Changed

- **Settings-panel enum buttons are more compact by default.** Filament's full-size toggle
  buttons made a 4-option enum (e.g. section Shape) dominate the narrow rail; the comfortable
  default is tighter while staying readable, and `control_size` lets you go smaller or larger.

### Fixed

- **Save / Publish actions were pushed off the right edge.** Below 1100px the editor topbar
  reserved ~6.75rem of right padding for the fixed focus-exit button — but the topbar is
  `display:none` in immersive mode (the only state where that button shows), so the reservation
  just left the Discard/Save/Publish buttons floating ~100px short of the edge. They now sit flush
  at the end at every width.

### Fixed

- **Single-site dashboard empty state rendered a full-screen icon.** The Website Builder
  dashboard's "set up your first site" empty state styled its heroicon with Tailwind utility
  classes (`h-7 w-7`, etc.). Filament v4 ships precompiled CSS and does not run Tailwind over a
  plugin's published Blade views, so in a consuming app those classes no-op'd and the icon (an SVG
  with no intrinsic size) filled the viewport. The dashboard view is now self-contained with inline
  styles (and Filament's primary CSS vars), so it renders correctly without the host compiling the
  plugin's Tailwind. Multi-tenant panels were unaffected because a tenant always resolves a site.

## [1.10.0] — 2026-06-22

### Added

- **Premium section design layer.** A reusable, token-driven set of `fc-*` primitives now powers a
  master-grade default look across every built-in section: premium card surfaces with a hairline ring
  and soft hover lift, tinted icon tiles, badge-style eyebrows, gradient stat numbers, a gradient-ring
  "most popular" pricing card, decorative radial/mesh/dot-grid backgrounds and aura glows, premium
  primary/secondary buttons with a focus ring, a pure-CSS logo marquee, and load-in reveal animations.
  Every effect derives from the `--fc-color-*` theme tokens (so it tracks any palette and per-section
  color scheme), is pure CSS (the storefront ships no JS), is gated behind `prefers-reduced-motion`,
  uses no hover `scale()`, is RTL-safe, and defaults to a light/modern look.
- **Logo-cloud "Marquee (auto-scroll)" layout** — an infinite, seamless, hover-pausing logo strip with
  edge fade, alongside the existing grid and single-row layouts.

### Changed

- **Every built-in section redesigned to a master-grade default.** Hero (aura glow, badge eyebrow,
  premium CTA, refined split-media frame), Features (icon tiles, hover-lift cards, staggered reveal),
  Stats (gradient numerals, tabular figures), Logo cloud (correct monochrome→color hover + marquee),
  Pricing (elevated gradient-ring "popular" card, bottom-aligned CTAs, tinted check rows),
  Testimonials (quote-mark accent, avatar ring), FAQ (refined accordion with open-state highlight and a
  progressive `::details-content` height animation), CTA (glow + gradient-ring card), Image-Text
  (premium media frame), Newsletter/Contact (glow card, focus-ring fields), Rich-text and Footer polish.

### Fixed

- **Emoji / short-glyph section icons now render.** The icon component called `svg()` for every value
  and silently dropped anything that wasn't a registered icon name, so emoji-based icons (e.g. ⚙️) in
  built-in section defaults rendered as empty boxes. Short non-icon glyphs now fall back to a centered
  text glyph; longer unresolved names still render nothing (to avoid printing a mistyped icon name).
- **Focus mode no longer squashes tablet/mobile previews.** Entering full-page focus mode hides the
  editor topbar via `display: none`, which dropped it as a grid item and let the canvas body auto-flow
  into the `auto` row and collapse to content height — shrinking tablet/mobile device frames (whose
  height resolves from `min(100%, …)`) to the iframe's intrinsic ~150px. The outer-grid children are
  now pinned to their rows so the body always fills the `1fr` track. Desktop was unaffected.

## [1.9.3] — 2026-06-20

### Changed

- **Command palette polish.** Typing now jumps the highlight back to the best match (so Enter runs
  the right command), recently-used commands surface at the top when the search is empty, Tab /
  Shift+Tab move the selection, long labels truncate instead of wrapping, and the panel sizes down
  on small screens.

### Accessibility

- The command palette is now a proper combobox/listbox (`aria-activedescendant`), so the highlighted
  command is announced as you arrow through it; its results list has an accessible name. The editor
  settings slide-over's Page/Site groups are wired to their labels (`role="group"` +
  `aria-labelledby`). Fixed a brief sun-icon flash on the color-scheme toggle during light-mode loads.

## [1.9.2] — 2026-06-20

### Changed

- The ⌘K command palette now shows a per-command icon next to each entry, making it quicker to
  scan.

## [1.9.1] — 2026-06-20

### Added

- **The ⌘K command palette is now discoverable.** A search button in the editor toolbar opens it
  (with a `⌘K` tooltip), and the keyboard-shortcuts help panel (`?`) now lists it.

## [1.9.0] — 2026-06-20

### Added

- **A ⌘K / Ctrl+K command palette in the editor.** Press ⌘K to fuzzy-search and run any of the
  editor's actions from one place — add a section, change theme, page/site settings, new/duplicate/
  delete page, new site, all pages, open live, save, publish, undo/redo, switch device, toggle
  auto-save. Full keyboard control (↑/↓ to move, Enter to run, Esc to close), focus-trapped, and
  styled in the builder's own dark UI. Built on the existing actions — no new server behaviour.

## [1.8.0] — 2026-06-20

### Changed

- **The builder-native dialog skin now covers the editor's toasts and dialog section cards too.**
  Filament notifications (save/publish/auto-save toasts) and the section cards inside action
  dialogs now use the builder's panel tokens, so nothing in the editor's chrome falls back to
  default Filament styling. Still scoped to the editor only and light/dark-aware.

### Accessibility

- The ⚙ settings slide-over now **traps focus** while open (focus moves into the panel and stays
  there until you close it), matching expected dialog behaviour for keyboard and screen-reader users.

## [1.7.0] — 2026-06-20

### Changed

- **The editor toolbar's page/site actions are consolidated behind one ⚙ Settings control.**
  The separate "New page" (`+`) and "Manage" (`⋯`) buttons are replaced by a single gear that
  opens a **builder-native slide-over** grouping every page and site action (page settings,
  new/duplicate/delete page, all pages, site settings, change theme, new site). Save, Discard, and
  Publish stay as labelled buttons.
- **Action dialogs now match the builder.** Filament's modals and slide-overs opened from inside
  the editor are skinned with the builder's own design tokens (scoped to the editor only, so the
  rest of the panel is untouched), so changing a theme or editing site settings no longer drops
  you into a differently-styled dialog. The skin tracks the editor's light/dark scheme.


### Changed

- **The "Website builder" nav item now opens the editor directly on the site's homepage.**
  The builder already owns page/site/theme management, so the intermediate list page is no longer
  the landing — `getNavigationUrl()` routes to the homepage template's editor, falling back to the
  dashboard for first-run (no homepage yet). The list remains reachable from the editor's
  **Manage (⋯) → All pages**.
- **The editor's "Open live page" control is now icon-only** to reclaim toolbar space; the
  destination URL is shown on hover (tooltip + `aria-label`) instead of as always-on text.

### Added

- **Change theme and All pages in the editor's Manage (⋯) menu** — switch the site's theme
  (reloads the canvas) and jump to the page-management list without leaving the builder.
- **Editor toolbar polish**: equal square hit-areas for the icon-only URL controls, a pressed/open
  state on the New-page and Manage menu triggers, a subtle press feedback and a unified
  focus-visible ring across all toolbar icon buttons, and a hover cue on the live-page icon. The
  disabled (unpublished) live link keeps its explanatory tooltip. The view-controls toolbar group
  gained an accessible name.

### Accessibility

- **Newsletter + Contact sections**: form errors are now programmatically associated with their
  inputs (`aria-invalid` / `aria-describedby`), success messages are announced via
  `role="status"` live regions, the submit button keeps a stable accessible name while loading,
  and inputs carry `autocomplete` / `inputmode` hints.

### Developer experience

- Section stubs (`make:filamentcraft-section`) now ship commented `category()` / `description()` /
  `blocks()` / `presets()` examples so those features are discoverable from the generated file.
- The testing reference gains a concrete `Event::fake()` assertion snippet for the shipped
  section events.

## [1.5.0] — 2026-06-19

### Fixed

- **`LivewireSection` wire actions now hydrate on the published storefront instead of failing
  with a 419 "page expired".** A `LivewireSection` renders via `Livewire::mount()`, which stamps
  the snapshot with the component's conventional (FQCN-derived) name — but that name was not
  resolvable back to the class on the stateless `/livewire/update` request, so the first
  `wire:click`/`wire:submit` returned 419 and the section appeared frozen on the live site. The
  section registry now registers every `LivewireSection` under a stable Livewire alias
  (`filamentcraft-section.{slug}`) at registration time (which runs on every request), so mount
  and update agree and the round-trip hydrates. Affects any interactive section, built-in or
  host-app.

### Added

- **Two shipped interactive sections — Newsletter (`newsletter`) and Contact form (`contact`).**
  FilamentCraft previously shipped only static `BladeSection`s; these are the first built-in
  [`LivewireSection`](https://filamentcraft.dev/guide/custom-sections#interactive-sections-livewire)s.
  Both validate their input, show a success state, and are enabled by default in the Add Section
  catalog (honoring the `builtin_sections_enabled` opt-out). They double as the canonical copyable
  reference for building your own interactive sections.
- **Event extension points for the interactive sections.** On submit, Newsletter dispatches
  `FilamentCraft\Events\NewsletterSubscribed` and Contact form dispatches
  `FilamentCraft\Events\ContactFormSubmitted`. With no listener they are harmless no-ops (the
  visitor still sees the success message); add a listener to persist the subscriber, send mail, or
  forward to a CRM. Each event carries the submitted values, the resolved `Site` (if any), and the
  section id.
- **`SectionDataFactory::test()` testing helper.** Builds the `SectionData` and mounts a
  `LivewireSection` as a Livewire `Testable` in one call, so consumers can drive a section's wire
  actions without the explicit `Livewire::test(..., ['section' => ...])` wiring. Throws for static
  sections (use `make()` there). Documented in the testing reference.

## [1.4.0] — 2026-06-18

### Fixed

- **The storefront shell now ships Livewire's frontend runtime when a page needs it.**
  Published pages render through a plain `view()->render()` (not a full-page Livewire
  response), so Livewire's automatic asset injection never fired — a `LivewireSection`
  (or a `BladeSection` that embeds a Livewire component) painted its initial HTML but had
  no `livewire.js`/Alpine to hydrate it, leaving `wire:click`, `wire:loading`, and
  `wire:model` dead on the live site. The renderer now detects interactivity (`wire:` or
  `x-data`) in the assembled header/body/footer and conditionally emits `@livewireStyles`
  + `@livewireScripts` (Alpine ships inside the Livewire bundle, so Alpine-only sections
  work too). Purely static marketing pages stay JS-free. Manual injection also suppresses
  Livewire's auto-injection, so there is no double-load.

### Added

- **`<x-filamentcraft::layout>` injects the Livewire/Alpine runtime by default.** Custom
  dynamic pages mounted in the shell (cart, checkout, account, full-page Livewire
  components) are interactive by nature, so the component defaults to injecting the runtime.
  Pass `:livewire="false"` to opt a purely static custom page out.

## [1.3.0] — 2026-06-16

### Fixed

- **Interactive `LivewireSection`s now round-trip.** A section extending `LivewireSection`
  could render its first paint but threw *"Property type not supported in Livewire"* on the
  first wire action, because the injected `SectionData` (and its nested `RenderContext`) was
  not Livewire-serializable. Both now implement `Livewire\Wireable`: `SectionData` dehydrates
  to a primitive payload and rebuilds through `SectionData::fromArray()` (re-resolving the
  section class, `Site`, settings, blocks, locale, and color scheme), and `RenderContext`
  round-trips route-model bindings as a morph alias + key. `wire:click`/`wire:submit` actions
  on a `LivewireSection` now work, with `$section` intact after every request.

### Added

- **Docs + test coverage for interactive sections.** New
  [Interactive sections (Livewire)](https://filamentcraft.dev/guide/custom-sections#interactive-sections-livewire)
  guide (including the Livewire/Alpine asset story) and a
  [testing recipe](https://filamentcraft.dev/reference/testing#testing-interactive-sections)
  that drives a wire action with `Livewire::test()`, plus suite coverage that exercises a
  `LivewireSection` round-trip and the new `Wireable` serializers.

## [1.2.1] — 2026-06-13

### Changed

- **Spacing input — faithful to the Bagisto Visual spec.** The four-sided control now infers
  its link state from the data when no link flag is stored (all sides equal ⇒ linked), so a
  plain `{top, right, bottom, left}` map (the Bagisto storage shape) imports without silently
  re-syncing asymmetric values. Negative values are fully supported for margin controls
  (`Spacing::make('margin')->min(-80)`), and `SpacingValue` exposes each side as a raw `float`
  property (`$pad->top`) alongside the unit-suffixed `->top()` method and `->css()` shorthand.

## [1.2.0] — 2026-06-13

### Added

- **Self-contained editor — in-editor page & store management.** The editor
  topbar gains a **New page** button and a **Manage** menu to create, edit,
  duplicate, and delete pages and edit store settings without leaving for the
  Sites/Templates resources. Built on Filament action modals wired into the
  topbar (`<x-filament-actions::modals/>`), with a safe delete that reassigns
  the homepage pointer, refuses to remove the last page, and redirects to a
  sibling.
- **Spacing setting type.** Four-sided padding/margin control with per-side
  inputs, a link/lock toggle, and min/max/unit options; renders to a CSS
  shorthand value.
- **Gradient setting type.** Linear/radial gradient editor with a live preview,
  angle dial, and color stops. Stop colours are restricted to hex or
  `var(--fc-color-*)` token references so a gradient can track the active scheme.
- **Hero** now exposes a background gradient and custom section padding, and its
  accent override genuinely recolours the eyebrow and call-to-action.

### Fixed

- **Settings panel could discard a sibling's structural change.** It now reloads
  the shared draft before persisting a setting/block/page-style edit, so a
  just-added/removed/reordered section is never clobbered.
- **Dashboard cross-tenant write.** The resolved site is now `#[Locked]` and
  re-verified through the tenancy resolver before any create/theme write.
- **Tenancy resolution** no longer throws in panel-less contexts (console,
  queue, tests).
- **Keyboard-shortcut help** no longer opened-then-closed on a single keypress,
  and **Escape** now closes the help overlay.
- **Discard** now asks for confirmation when there are unsaved changes, and
  several hardcoded editor strings (add-section clear, iframe title) are now
  translatable.

## [1.1.0] — 2026-06-12

### Added

- **Light Northline-brand presets** across all 12 built-in sections, so a fresh
  site can be assembled entirely from light-scheme presets.
- **Light/dark editor switcher** at the bottom of the editor icon rail.

### Fixed

- **Auto-save never fired.** The scheduler checked the server-side `hasUnsaved`
  computed property through the JS `$wire` proxy, where it does not exist.
  Dirtiness is now tracked client-side in Alpine state (fed by `draft-synced` /
  `fc:live-edit`) and armed on load when a dirty draft already exists.
- **Public catch-all route shadowed host and Livewire routes.** The
  `GET /{path?}` public route is now registered via `Route::fallback()`, so
  host-app routes and Livewire 4's frontend asset route always win.
- **Guaranteed 404 after a minimal (no-tenancy) install.**
  `templateBelongsToCurrentTenant` now authorises unowned template sites when
  the host has no tenancy configured, fixing "Open in Editor" out of the box.
- **Dist archive was missing runtime JS fallbacks.** `.gitattributes`
  export-ignored all of `resources/js`, so consumer installs failed in
  `filament:upgrade` (`copy(): No such file or directory`). Only the
  TypeScript sources are excluded from the archive now.

### Docs

- Legal pages (terms, privacy, refund policy), regions and blueprints guides,
  fresh editor screenshots, `APP_URL` + fallback-routing notes.

## [1.0.0] — 2026-06-10

First commercial release. Sold at filamentcraft.dev (Paddle checkout), installed
from the private Composer registry at `packages.filamentcraft.dev`.

### Added

- **Soft-degrade licensing.** `FilamentCraft\Licensing\License` reads
  `FILAMENTCRAFT_LICENSE_KEY`; unlicensed installs keep every feature and
  render a small "Built with FilamentCraft" link on public pages (both the
  template renderer and the `<x-filamentcraft::layout>` shell). Nothing is
  ever blocked, no network calls are made — install-time enforcement happens
  at the private Composer registry. `softLicense(false)` /
  `license.soft_degrade => false` disables the attribution link. The unused
  `license.cache_ttl` config key was removed.

- **Site blueprints + tenant provisioning.** `SiteBlueprint` (theme, pages,
  regions, locales, publish, site settings) + `BlueprintRegion` +
  `SiteProvisioner` create a complete live site in one transaction —
  `MyBlueprint::provision($owner)` from a model observer is the whole
  tenant-onboarding story. `make:filamentcraft-blueprint {name} [--site]`
  scaffolds page and site blueprints. Documented in the "Seeding &
  Blueprints" guide.

- **Release pipeline.** `release.yml` now gates a `v*` tag (dist parity +
  `composer check`) and creates a GitHub release; the distribution hub
  imports new tags automatically. `.gitattributes` export-ignores were
  extended so customer dist archives stay lean (~590 KB).

- **Dual Filament 4 + 5 / Livewire 3 + 4 support.** `composer.json` constraints
  broadened to `filament/filament: ^4.0|^5.0`, `livewire/livewire: ^3.0|^4.0`,
  `pestphp/pest: ^3.0|^4.0`, `pestphp/pest-plugin-laravel: ^3.0|^4.0` and
  `pestphp/pest-plugin-livewire: ^3.0|^4.0`. Filament v5 ships zero API changes
  versus v4 (it only exists to allow Livewire 4); the editor's JS now uses the
  version-agnostic `Livewire.hook('morph.updated', …)` API alongside the legacy
  `document.addEventListener('livewire:morph.updated', …)` listener so
  post-DOM-patch reboots fire on both Livewire 3 and 4. `phpunit.xml.dist`
  sets a deterministic `APP_KEY` so Laravel 12 + Pest 4 boots without an
  encryption-key error. CI matrix in `tests.yml` runs the full Pest suite
  against both Filament/Livewire pairs (with `filament/blueprint` auto-removed
  on the v5 leg, since Blueprint v1.x caps `filament/support` at `^4.0`).

- **Custom dynamic pages — four idiomatic doors, one shell.** Host apps can
  now render any non-template page (cart, checkout, account, lesson player,
  search results, blog comments, gated downloads) inside the same theme +
  header region + footer region + fonts + tokens that FilamentCraft templates
  use. Each adopter picks the door that matches their style:
  - **`#[Storefront]` Livewire attribute** — `FilamentCraft\Attributes\Storefront`
    extends `Livewire\Attributes\Layout` with the layout name pre-set. Drop it
    on any full-page Livewire component for zero-ceremony shell wrapping. The
    raw `#[Layout('filamentcraft::layout')]` form also works.
  - **`Route::filamentCraftStorefront(Owner::class, fn () => …)` route macro** —
    registers prefix + tenant middleware + Site binding for a whole group in
    one line. Reads the owner model from `filamentcraft.tenancy.owner_model`
    when omitted.
  - **`<x-filamentcraft::layout>` Blade component** — the explicit escape
    hatch with full prop control (`:site`, `:title`, `:color-scheme`, `:mode`,
    `:locale`). Aliasable via `Blade::component('your-name', Layout::class)`.
  - **Laravel Folio integration** — `php artisan filamentcraft:install --folio`
    scaffolds a starter `resources/views/storefront/cart.blade.php` and prints
    the FolioServiceProvider wiring. Zero PHP boilerplate per page after that.

- **`ResolveSiteFromTenant` middleware** (alias `filamentcraft.tenant`) —
  resolves the current tenant from a route-param slug, sets it as the Filament
  tenant when a panel is bootable, and binds the matching live `Site` to the
  container. Config-driven so `'filamentcraft.tenant'` with no arguments works
  when `filamentcraft.tenancy.owner_model` is set.

- **`TenantSiteResolver`** (`src/Resolvers/`) — singleton that centralises
  "owner-by-slug → `Filament::setTenant()` → live `Site`-by-morph" so the
  middleware and the Layout component's URL fallback share one implementation
  instead of duplicating ~30 lines each.

- **`Site::forOwner(Model $owner)` local scope** — polymorphic owner-match
  helper used by the resolver, replacing two raw
  `->where('owner_type', …)->where('owner_id', …)` chains.

- **`TemplateRenderer::buildShell()`** — extracted public method that returns
  the shell payload (tokens, header, footer, stylesheets, scripts, fonts,
  locale, dir, color scheme). Both `renderPayload()` and the new Layout
  component funnel through it so there's a single source of truth for the
  document chrome.

- **Auto-scroll preview on section selection.** Opening a section in the
  editor sidebar (or visiting an editor URL with `?section=…`) now smooth-
  scrolls the preview iframe to that section, using Livewire's
  `morph.updated` hook (version-agnostic) for post-patch reboots.
  Visibility-guard in the iframe handler suppresses the scroll if the
  section is already in the upper half of the viewport, so clicking a
  section inside the iframe doesn't snap-back. Consecutive same-id
  selections are deduped parent-side to skip the per-iframe `postMessage`
  fan-out.

### Fixed

- **Editor sidebar resize stopped working after page morphs.** `layout-resize.ts`
  keyed split-grid instances on the body element only — when Livewire /
  Filament navigation morphed the page tree and replaced the
  `[data-fc-layout-gutter]` node, the resize handle silently lost its
  `mousedown` listener. Now tracks the gutter element identity in a parallel
  `gutterByBody` WeakMap and rebinds when it changes.

- **`Route::filamentCraftTenant()` shadowed Filament `/admin/*` routes.** The
  default `tenantPattern` was `^(?!admin$)[A-Za-z0-9-]+`. Because PHP regex
  `$` anchors to end-of-input (the whole URL path), the negative lookahead
  only blocked the literal segment `admin` — multi-segment URLs like
  `/admin/acme` passed the lookahead, the FC tenant route captured
  `tenantSlug=admin` + `path=acme`, and every Filament panel route at
  `/admin/{tenant}/...` 404'd in real integrations. Default pattern is now
  `^(?!admin\b)[A-Za-z0-9-]+` (word boundary), which correctly rejects both
  the bare `admin` segment and `admin/anything`. Hosts that mount Filament at
  a non-default path should pass a custom `tenantPattern` to the macro that
  excludes their panel prefix too — see `docs/guides/custom-dynamic-pages.md`
  §Gotchas. New regression test in
  `tests/Feature/Routing/AdminRouteCoexistenceTest.php`.

### Changed

- `<title>` in `filamentcraft::renderer.layout` now accepts an optional
  `$title` variable, falling back to `$site->name` (used by the new Layout
  component for per-page titles in dynamic pages). No behaviour change for
  existing template renders.

- PHPStan grew a `phpstan-bootstrap.php` that registers the
  `filamentcraft::` view namespace + the `Route::filamentCraftTenant()` and
  `Route::filamentCraftStorefront()` macros at analysis time, so namespaced
  view paths and macro calls resolve cleanly without per-file `@phpstan-ignore`
  noise.

### Known caveats

- The v5 + Livewire 4 PHPStan leg is currently marked `continue-on-error` in
  `static.yml`. Pest 4 + Livewire 4 ship stricter generic stubs whose
  `@template TComponent` does not propagate through the `Livewire` facade's
  `@method static test()` declaration, surfacing ~26 false-positive errors in
  test files (`Unable to resolve template type`, `#[Computed]` properties
  missing on `instance()`). The Filament 4 + Livewire 3 leg remains the strict
  static-analysis gate. Tracking upstream: re-enable the v5 PHPStan gate once
  `larastan/larastan-livewire` ships v4 support or the Livewire facade
  propagates the template parameter.

- The `--folio` install flag scaffolds the starter file and prints the
  FolioServiceProvider snippet but does NOT auto-edit the host's
  service provider — Folio's path/uri/middleware wiring is currently a copy-
  paste step. Track for full automation once a Folio adopter asks.

### Tests

- 719 / 3098 (was 692 / 3041 in 0.1.0). New coverage: layout component
  rendering + alias support + custom-title + colour-scheme,
  `ResolveSiteFromTenant` middleware happy path + config defaults +
  not-found cases + invalid-owner errors, `Route::filamentCraftStorefront`
  route macro behaviour, URL-parameter fallback inside the Layout component
  with and without custom param names, `#[Layout]` and `#[Storefront]`
  attribute rendering through Livewire's full-page pipeline, `--folio`
  flag warning path. v4 leg PHPStan-clean, v5 leg test-clean.

## [0.1.0] — 2026-05-12

First public release. Covers phases 0–6 of the master plan.

### Added

- **Scaffolding** — `FilamentCraftServiceProvider`, `FilamentCraftPlugin`,
  package config, install command, stubs.
- **Data layer + tenancy** — `Site`, `Theme`, `Template`, `TemplateRevision`,
  `Region` Eloquent models with circular FK split (templates ↔ revisions);
  `TenancyResolver` that works without a tenancy package; `SiteStatus`,
  `TemplateStatus`, `TemplateType`, `RegionName`, `Device` enums.
- **Section DSL + registry + transformers** — `AbstractSection`,
  `BladeSection`, `LivewireSection`, `Setting` value object, `Field`
  descriptors, `SectionRegistry`, JSON ↔ runtime transformers, locale buckets.
- **Public renderer + fragment cache** — `TemplateResolver` (exact + dynamic
  routes), `TemplateRenderer` with per-section fragment caching, `Region`
  rendering, `PublicSiteController`, `SiteContext` middleware.
- **Livewire editor shell** — `EditorPage`, plus Livewire components
  `Topbar`, `SectionList`, `SettingsPanel`, `Canvas`, `AddSectionModal`,
  `PresetPicker`; `DraftStore`, `UndoStack`, `TemplateState`,
  `LocaleBucket`, `BroadcastPayloadBuilder`, `AutoSavePreference`.
- **Iframe preview + postMessage bus + morphdom** —
  `Editor/Protocol/Message` + `MessageType`; `resources/js/postmessage-bus.ts`,
  `iframe-injected.ts`, `editor.ts`, `keybindings.ts`, `layout-resize.ts`,
  `protocol.ts`, `tooltips.ts`; `AllowSameOriginIframe` and
  `InjectEditorScript` middleware; `PreviewController`,
  `SectionRefreshController`, `TemplateRefreshController`.
- **Filament resources** — `SiteResource`, `TemplateResource`,
  `ThemeResource` (each with List / Create / Edit pages), the
  `FilamentCraftDashboard` page, and the form components
  `ColorSchemeTokensField`, `ColorSchemeGroupField`,
  `ColorSchemeGroupEditor`, `ColorSchemePicker`, `FontPickerField`,
  `IconPicker`, `TemplateUrlPicker`.
- **Blueprints** — `AbstractBlueprint`, `BlueprintRegistry`,
  `BlueprintSection`, `BlueprintSeeder`, `SeedResult`,
  `filamentcraft:seed-blueprints` artisan command, plugin-level
  registration API, locked / hidden section flags with sealed-list guards.
- **Theming** — `ThemeRegistry`, `ThemeContract`,
  `filamentcraft:sync-themes` command, default token sets, font-picker
  integration with Bunny Fonts.
- **Multi-locale** — `Locales` helper, `LocaleAwareSections` state slice,
  empty-state UX (sidebar hint + canvas card), built-in `Header` section
  with locale switcher.
- **Built-in section catalog** — `Header` section with mobile-safe wrapping
  classes.
- **Make commands** — `make:filamentcraft-section`,
  `make:filamentcraft-theme`.
- **Testing & gate** — Orchestra Testbench base case, in-memory SQLite,
  692 Pest unit + feature tests at 3043 assertions; Pint + PHPStan level 6
  + Pest wired through `composer check`; CI workflows for tests, static
  analysis, and committed JS/CSS dist parity.
- **Demo app integration** — end-to-end browser test suite running against
  `filamentcraft-demo` via Pest 4 + `pest-plugin-browser`, covering the
  editor shell, save / publish, section CRUD, drag reorder at 3 viewports,
  device switcher, keyboard shortcuts, layout resize, breakpoints, file
  upload, public renderer, multi-tenant isolation, and locked / hidden
  Blueprint sections.

### Notes

- This release ships **without** Anystack licence enforcement. The
  soft-degrade SDK + UX will land in 0.2.0. Until then the package is
  delivered as-is via the path repository in `filamentcraft-demo` for
  internal verification.
- Documentation (`filamentcraft.dev/docs`) is not part of this release.
