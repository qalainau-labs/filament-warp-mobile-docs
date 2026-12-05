# Warp Mobile for Filament

**Make a Filament v5 panel feel like an app on a phone. A bottom tab bar, a back button for home-screen apps, tables that turn into cards, swipe actions on every card, pull to refresh, modals that slide up as bottom sheets, a floating action button and bigger tap targets — and nothing changes on wider screens. Install it and the tab bar is already there.**

<a href="https://demo.warpui.com/mobile"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-mobile-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/mobile" width="592"></a>

Open the demo on your phone (or make the window narrow), swipe a delivery to mark it as delivered, pull the page down to refresh it and open a form as a bottom sheet — at **[demo.warpui.com/mobile](https://demo.warpui.com/mobile)**. No sign-up needed; the data is reset every hour.

<p>
<img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-mobile-docs/main/art/readme-cards.png" alt="A table as cards, with the bottom tab bar" width="240">
<img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-mobile-docs/main/art/readme-swipe.png" alt="A card swiped to the right: Mark as delivered" width="240">
<img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-mobile-docs/main/art/readme-sheet.png" alt="A form as a bottom sheet" width="240">
</p>

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Installation](#installation)
  - [AI coding assistants (Laravel Boost)](#ai-coding-assistants-laravel-boost)
- [Quick start](#quick-start)
- [Bottom tab bar](#bottom-tab-bar)
- [Back button](#back-button)
- [Card lists](#card-lists)
- [Swipe actions](#swipe-actions)
- [Long press](#long-press)
- [Pull to refresh](#pull-to-refresh)
- [Bottom sheets](#bottom-sheets)
- [Floating action button and touch targets](#floating-action-button-and-touch-targets)
- [Widths, tenancy and the look](#widths-tenancy-and-the-look)
- [Plugin methods](#plugin-methods)
- [Translations](#translations)
- [Testing](#testing)
- [Support](#support)
- [License](#license)

## What it does

A Filament panel is made for a desk. On a phone the sidebar is hidden behind a button, tables scroll sideways, modals float in the middle and every button is small. Warp Mobile changes the panel only below a width you choose (768px by default) and keeps your resources, pages, permissions and actions as they are.

| You want… | Use |
| --- | --- |
| Your main pages as tabs at the bottom, with badges | [Bottom tab bar](#bottom-tab-bar): `FilamentWarpMobilePlugin`, `MobileTab` |
| Open the panel as a full-screen app when it is added to an iPhone's home screen | [Home screen app](#home-screen-app): `->homeScreenApp()` (on by default) |
| A way back on edit and create pages when the app runs from the home screen | [Back button](#back-button): `->backButton()` |
| Table rows as cards with a title, a subtitle, a badge and a photo | [Card lists](#card-lists): `$table->mobileCards()`, `->mobileTitle()` and the other roles |
| Swipe a card sideways to reveal *Mark as delivered*, *Edit*, *Delete* | [Swipe actions](#swipe-actions): `$table->swipeActions()` |
| Pull the page down to reload its data | [Pull to refresh](#pull-to-refresh): `->pullToRefresh()` |
| Modals that slide up from the bottom and close with a drag | [Bottom sheets](#bottom-sheets): `->bottomSheets()` |
| *New order* as a round button in the corner | [Floating action button](#floating-action-button-and-touch-targets): `Action::floatingOnMobile()` |
| Buttons, links and checkboxes that are easy to hit with a thumb | [Touch targets](#floating-action-button-and-touch-targets): `->touchTargets()` |

And it:

- **needs no configuration.** `->plugin(FilamentWarpMobilePlugin::make())` is enough for the tab bar, the back button, pull to refresh, bottom sheets and the home screen app.
- **does not touch wide screens.** Above the breakpoint, the panel looks exactly as before.
- **respects your rules.** Tabs follow `canAccess()`, swipe buttons are your own actions with their own visibility, authorization and confirmation.
- **keeps the keyboard in mind.** The tab bar hides while the on-screen keyboard is open.
- **speaks ten languages** (English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese), works in dark mode and in right-to-left languages, and respects `prefers-reduced-motion`.

## Requirements

- PHP 8.3+
- Filament 5.11 or later
- Laravel 12 or 13

Warp Mobile has no database tables.

## Installation

> **Warp Mobile is a commercial plugin.** A license is required. After purchase you receive credentials for the private Composer repository.

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"

composer require qalainau/filament-warp-mobile
php artisan filament:assets
```

> Run `php artisan filament:assets` again after every update of the package.

Register the plugin on the panel:

```php
use Qalainau\FilamentWarpMobile\FilamentWarpMobilePlugin;

$panel->plugin(FilamentWarpMobilePlugin::make());
```

### AI coding assistants (Laravel Boost)

Warp Mobile ships instructions for AI coding assistants such as Claude Code, Cursor and Codex. If your app uses
[Laravel Boost](https://laravel.com/docs/boost), the assistant learns from them how tabs, card roles and swipe actions are written, and which mistakes to avoid.

- **Guidelines** (`resources/boost/guidelines/core.md`): a short summary that Boost adds to `CLAUDE.md`, `AGENTS.md` and the other agent files. It also points the assistant to this README in `vendor/`, so it reads the documentation of the version you have installed.
- **Skill** `warp-mobile-development` (`resources/boost/skills/`): examples for tabs, cards, swipe actions, pull to refresh, bottom sheets and tests. The assistant loads it when it works on the phone layout.

When `php artisan boost:install` asks "Which third-party AI guidelines/skills would you like to install?", select `qalainau/filament-warp-mobile`. To do it without the question, add the package to `boost.json` and run the command again:

```json
{
    "packages": ["qalainau/filament-warp-mobile"]
}
```

```bash
php artisan boost:install --guidelines --skills -n
```

## Quick start

```php
use Qalainau\FilamentWarpMobile\FilamentWarpMobilePlugin;

return $panel
    ->id('admin')
    ->plugin(FilamentWarpMobilePlugin::make());
```

On a phone (below 768px), for people who are logged in:

- a **tab bar** at the bottom shows the first four pages of the panel's navigation (with their icons and badges) and **More**, which opens the panel's menu;
- on edit, create and view pages, a **back button** appears in the top bar when the app is opened from the home screen (full screen, where the browser has no back button);
- **pull to refresh** reloads the page's Livewire components when you pull the page down at the top;
- Filament's **modals slide up** from the bottom as sheets.

Tables do not change until you add `->mobileCards()` ([Card lists](#card-lists)). Wider screens are not changed at all. The tab bar is not drawn on the login page, nor, in a panel with tenancy, on pages before a tenant is chosen (registering or choosing a tenant), like Filament's own menu.

## Bottom tab bar

**When you need it:** people open the app many times a day and want to move between four or five main pages with a thumb, without opening the sidebar.

By default the tabs are the first four pages of the panel's navigation, in the order of the sidebar (groups are read in order). The fifth place is **More**. With the default tabs, More opens the panel's sidebar menu, which holds all the other pages.

To choose your own tabs, pass `MobileTab`s:

```php
use App\Filament\Pages\ClockIn;
use App\Filament\Resources\Deliveries\DeliveryResource;
use App\Models\Delivery;
use Filament\Pages\Dashboard;
use Filament\Support\Icons\Heroicon;
use Qalainau\FilamentWarpMobile\FilamentWarpMobilePlugin;
use Qalainau\FilamentWarpMobile\MobileTab;

$panel->plugin(
    FilamentWarpMobilePlugin::make()
        ->tabs([
            MobileTab::make('deliveries')
                ->resource(DeliveryResource::class)
                ->badge(fn (): int => Delivery::query()->where('status', 'out')->count(), color: 'warning'),
            MobileTab::make('clock')->page(ClockIn::class),
            MobileTab::make('home')
                ->page(Dashboard::class)
                ->icon(Heroicon::OutlinedHome)
                ->activeIcon(Heroicon::Home),
            MobileTab::make('help')
                ->url('https://warpui.com', openInNewTab: true)
                ->label('Help')
                ->icon(Heroicon::OutlinedLifebuoy),
        ])
        ->hideOnScroll(),
);
```

A tab that points at a resource or a page uses what Filament's navigation already knows: its label, icon, active icon, badge, badge color, URL (with the tenant in it), `canAccess()` and whether it is the current page. Anything you write on the tab replaces it.

### Search tab

Add `MobileTab::search()` to open Filament's global search in a bottom sheet on phones:

```php
->tabs([
    MobileTab::make('orders')->resource(OrderResource::class),
    MobileTab::search(),
    MobileTab::make('reports')->page(Reports::class),
])
```

This reuses Filament's global search, so the panel needs resources that support global search. The tab is hidden when global search is disabled with `->globalSearch(false)` or no resource can be searched. It is never added to automatic tabs. Its label, icon, active icon and visibility can be customized like other tabs; badges are not shown. It also works inside **More**.

Below the plugin's breakpoint, the top bar search field is hidden when this tab is present. Tap the tab to focus the search field and open the keyboard. Results appear above the field; close with the backdrop, Escape or the close button. Navigation and browser back also close the sheet. Wider screens keep Filament's normal search.

### Plugin methods for the bar

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `tabs()` | `array\|Closure\|bool $tabs = true` | `true` | The tabs. `true` builds them from the navigation; an array of `MobileTab`; `false` shows no tab bar. |
| `moreTab()` | `bool\|Closure $condition = true` | `true` | The **More** button on the right. |
| `hideOnScroll()` | `bool\|Closure $condition = true` | `false` | Hides the bar while the page scrolls down and shows it when you scroll up. |

The bar holds five places. With More, that is four tabs and More; without More (`->moreTab(false)`), five tabs. If you write more tabs than fit, the rest go into a small list above the bar that opens from **More** (with a link to **All pages**, the panel's menu). Without More they are not shown.

### `MobileTab` methods

| Method | Arguments | What it does |
| --- | --- | --- |
| `MobileTab::search()` | `?string $name = 'search'` | A button tab that opens Filament's global search in a bottom sheet on phones. |
| `MobileTab::make()` | `string $name` | A new tab. The name is only an identifier; it is the label (made into a headline) when nothing else gives one. |
| `->resource()` | `string $resource` | Points at a resource's list page. |
| `->page()` | `string $page` | Points at a page. |
| `->url()` | `string\|Closure\|null $url, bool\|Closure $openInNewTab = false` | Points at any address. |
| `->label()` | `string\|Htmlable\|Closure\|null` | The text under the icon. |
| `->icon()` | `string\|BackedEnum\|Htmlable\|Closure\|null` | The icon. |
| `->activeIcon()` | `string\|BackedEnum\|Htmlable\|Closure\|null` | The icon of the current tab (usually the solid version). |
| `->badge()` | `string\|int\|float\|Closure\|null $badge, string\|array\|Closure\|null $color = null` | A small number at the top right of the icon. `null` or an empty value hides it. |
| `->badgeColor()` | `string\|array\|Closure\|null` | A Filament color name (`'danger'`) or a `Color::Red` array. |
| `->visible()` / `->hidden()` | `bool\|Closure $condition = true` | Show or hide the tab. |
| `->isActiveWhen()` | `?Closure $callback` | Decide yourself when the tab is the current one, for example `fn (): bool => request()->routeIs('filament.admin.pages.today*')`. |
| `MobileTab::fromNavigationItem()` | `NavigationItem $item` | A tab from a Filament navigation item. |

Closures can ask for `$tab`, the tab itself.

### Notes

- A tab is shown only when its resource or page allows access (`canAccess()`), when it is visible and, for tabs made from navigation, when the navigation item is visible.
- Tabs that point at a resource or page get their URL from Filament, so in a panel with [multi-tenancy](#widths-tenancy-and-the-look) the tenant is already in it.
- The bar is hidden while the on-screen keyboard is open, so it never covers what people type.
- Sticky save buttons and notifications move up to sit above the bar.
- With Filament's SPA mode (`->spa()`), the current tab is kept right after each page change.
- **More** is marked as the current tab when none of the tabs on the bar is current and the page is one of the tabs inside More's list, or a page of the panel's navigation (the menu that More opens). For example, with the default tabs, the fifth page of the navigation marks More.

## Home screen app

**When you need it:** people add your panel to their phone's home screen and use it like an app. On an iPhone, a page without a web app manifest is opened as a plain shortcut: every link you tap in it opens in a Safari window on top of the app (with a close button and the address), so people cannot move around inside the app. With a manifest, the whole panel stays in the app's window. It is on by default; you do not have to write anything.

When it is on, the panel's pages get, in the `<head>`:

- `<link rel="manifest">` to `warp-mobile/manifest.webmanifest` under the panel's path (name, short name, `start_url` and `scope` = the panel's URL, `display: standalone`, theme color = the panel's primary color, icon),
- `apple-mobile-web-app-capable` and `apple-mobile-web-app-title`,
- `apple-touch-icon`.

If you give no icon, a square in the panel's primary color with the first letter of the name is drawn for you.

```php
FilamentWarpMobilePlugin::make()
    ->homeScreenApp(
        name: 'Bluebird Deliveries',
        shortName: 'Bluebird',
        icon: asset('images/app-icon.png'),   // 512×512 PNG, or an SVG
        themeColor: '#0ea5e9',
    );
```

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `homeScreenApp()` | `bool\|Closure $condition = true, string\|Closure\|null $name = null, string\|Closure\|null $shortName = null, string\|Closure\|null $icon = null, string\|Closure\|null $themeColor = null` | on | `$condition: false` turns all of the above off. `name` is the app's name (default: the panel's brand name, then `config('app.name')`), `shortName` is the label under the icon (default: the first 12 characters of the name), `icon` is a URL, `themeColor` is a hex color. |

**Full screen and the safe areas.** When the panel is opened from the home screen (and only then; not in a Safari tab), a small script in the `<head>` adds `viewport-fit=cover` to the page's viewport. The page then reaches the very bottom and top edges of the phone, and the tab bar, the floating button, bottom sheets and the top bar keep clear of the home indicator, the status bar and (in landscape) the notch through `env(safe-area-inset-*)`. Without it, `env(safe-area-inset-bottom)` is 0 and the tab bar sits on the home indicator. It adds the viewport again after every `wire:navigate` page change (`->spa()` panels), so the space does not disappear after the first tap on a tab. In landscape, the page, the sidebar and modals also keep clear of the notch or the Dynamic Island on the left and right.

### App icon badge

Show the number of deliveries still due today on the app's home-screen icon. This is opt-in and independent of screen width.

```php
$dueCount = fn (): int => Delivery::query()
    ->whereDate('due_on', today())
    ->where('done', false)
    ->count();

FilamentWarpMobilePlugin::make()
    ->appBadge($dueCount)
    ->tabs([
        MobileTab::make('deliveries')
            ->resource(DeliveryResource::class)
            ->badge($dueCount),
    ]);
```

The same closure can supply `MobileTab::badge()` and the app icon badge; each evaluates it independently.

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `appBadge()` | `int\|Closure\|null $count, bool\|Closure $condition = true` | off | A positive count sets the badge; zero, a negative count or a closure returning null clears it. A null argument or a false condition disables updates. |

The count is read when the page opens, after SPA navigation and once per Livewire update request, even when that request updates several components. Keep the count closure's query lightweight. It is not evaluated on the login screen or before a tenant is selected. `hasAppBadge(): bool` reports whether configured and enabled; `getAppBadge(): ?int` returns the evaluated count (at least zero), or null when disabled.

Applications that already know the count, including broadcast listeners, can update the icon directly:

```js
window.dispatchEvent(new CustomEvent('warp-mobile:app-badge', {
    detail: { count: 3 }, // 0 clears the badge
}))
```

This uses the Badging API for installed home-screen apps: iOS 16.4+ home-screen apps, Android Chrome and supported desktop PWAs. Some devices require notification permission; on iOS, the badge is not shown without it. Warp Mobile does not request permission or create push notifications. Unsupported browsers do nothing, rejected API calls are ignored, and consecutive identical counts are sent only once.

### Notes

- **Own manifest?** If your app already has a manifest (or another package adds one), use `->homeScreenApp(false)` so that two are not output.
- **With Warp Offline.** When the same panel uses Warp Offline's `->pwa()` (on by default), Warp Offline's manifest is used and Warp Mobile outputs no manifest and no `<link>`. The full-screen script above is still added. Warp Mobile does not need Warp Offline.
- The manifest is public: the browser may fetch it without a session cookie, so it works on the login page too. It contains only the name, the colors and the panel's URL; nothing about the tenant or the user. For a panel with tenants, `start_url` and `scope` are the panel's path (`/admin/`), so every tenant's pages are inside the app.
- Add to the home screen again after changing `name` or `icon`: a phone keeps the manifest it saw when the app was added.
- It does not add a service worker, so the app does not work offline by itself (see Warp Offline for that).

## Back button

**When you need it:** a panel added to the home screen runs in its own window with no browser back button. After opening a record, people need a way back.

The back button appears at the start of the top bar on pages that are not main pages: any page whose address is not one of your tabs, a navigation item or the panel's home page — edit, create and view pages, for example.

```php
FilamentWarpMobilePlugin::make()
    ->backButton(always: true);
```

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `backButton()` | `bool\|Closure $condition = true, bool\|Closure $always = false` | `true`, `false` | `$condition: false` removes the button. `always: true` shows it in the browser as well, not only in the home-screen app. |

Where it goes: if there is a history to go back to (or the visitor came from the same site), the button goes back; otherwise it opens the resource's list page, or the panel's home page when there is none.

### Notes

- **By default the button is shown only in full-screen mode** (an app added to the home screen). In a normal browser tab it is not drawn, because the browser has its own back button. Use `always: true` to see it while you build.
- The button lives in the top bar. A panel with `->topbar(false)` has no place for it, so it cannot be shown there.
- When the plugin shows **More**, the panel's menu button (≡) in the top bar is hidden on phones (More does the same job) and the panel's logo is shown instead; on pages with a back button, the back button takes that place. This holds for panels with `->topNavigation()` too, and with Warp Mega Menu: its own ≡ (the menu drawer) is hidden as well. With Warp Mega Menu, **More** opens Mega Menu's drawer (search, favorites, groups) instead of the panel's sidebar, as the ≡ did; if the drawer is off (`->mobileDrawer(false)`), More opens the sidebar. With `->moreTab(false)` the ≡ stays, because it is then the only way to the menu.
- The arrow turns around in right-to-left languages.

## Card lists

**When you need it:** a table with six columns does not fit a phone. As cards, each row shows what matters (who, where, what state) and the rest as small labeled lines.

```php
use Filament\Tables\Columns\ImageColumn;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

public static function table(Table $table): Table
{
    return $table
        ->mobileCards()
        ->columns([
            ImageColumn::make('photo')->circular()->mobileAvatar(),
            TextColumn::make('recipient')->searchable()->mobileTitle(),
            TextColumn::make('address')->mobileSubtitle(),
            TextColumn::make('status')->badge()->mobileBadge(),
            TextColumn::make('scheduled_at')->time('H:i'),
            TextColumn::make('driver'),
            TextColumn::make('number')->mobileHidden(),
        ]);
}
```

Below the breakpoint every row becomes a card: the avatar on the left, the title and subtitle next to it, the badge on the right and every other column as a small line with its label. Tapping anywhere on a card opens the record (the title's link). The row actions (⋮) sit on their own line at the bottom right of the card, so the labelled lines above them use the card's whole width.

### Table method

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `$table->mobileCards()` | `bool\|Closure $condition = true` | on when called | Turns the rows into cards on phones. |
| `$table->hasMobileCards()` | | | Whether cards are on. |

### Column roles

Give a column a role with one of these methods. Each takes `bool|Closure $condition = true`; `false` removes the role, and a closure is evaluated for each row.

| Method | Role |
| --- | --- |
| `->mobileTitle()` | The first, large line. |
| `->mobileSubtitle()` | A quieter line under the title. |
| `->mobileBadge()` | Shown at the right, next to the title. Combine with `->badge()` for the colored pill. |
| `->mobileAvatar()` | A picture on the left. |
| `->mobileMeta()` | A small labeled line (the same as a column with no role). |
| `->mobileHidden()` | Not shown on the card. |

A column without a role is a small line with its label. If **no** column has a role, the first column is the title.

### Notes

- Cards are a CSS layout of Filament's own table, so sorting, searching, filters, grouping, bulk selection, pagination and column toggling keep working. Sorting is offered in a row above the cards.
- `mobileCards()` turns on Filament's `stackedOnMobile()` for you. Do not turn it off again afterwards with `->stackedOnMobile(false)`: the cards need the labels it draws. Filament's own `stackedOnMobile()` stacks only below 640px; with `mobileCards()` the table becomes cards below your breakpoint (768px by default), and cards also work at 700px.
- **Column roles are added to the cell with `extraCellAttributes` in merge mode.** If you call `extraCellAttributes([...])` on the same column *afterwards* without `merge: true`, the role is lost. Write `->extraCellAttributes([...], merge: true)`.
- On a card whose table has no `recordUrl()` and no `recordAction()`, tapping it does nothing, since there is nothing to open.
- Wide screens show the normal table.

## Load more

Use a single growing list on phones instead of numbered pages:

```php
$table
    ->mobileCards()
    ->mobileLoadMore();

$table->mobileLoadMore(auto: true); // Also load when the button approaches the viewport.
$table->mobileLoadMore(max: 200);   // Bound the number of records loaded at once.
```

`mobileLoadMore(bool|Closure $condition = true, bool|Closure $auto = false, int|Closure $max = 500)` is opt-in. `hasMobileLoadMore()` reports whether it is enabled for a paginated table with a numeric default page size. Closures are evaluated in the table context.

Each press increases the page size by the table's default page size and rereads the first page, up to `max`. This bounds the growing query and rendering cost; it does not append a separately fetched page. Search, applied filters, sorting, grouping and resource tab changes reset the size. Selected rows remain selected when more rows are loaded. Expanded sizes are kept in signed Livewire state, never the session, and reopening the page starts at its normal size.

Below the panel breakpoint (default `md`), the full-width **Show more** button replaces the pagination navigation. It stays available with `auto: true`, which observes it 200px before it enters the viewport and pauses offline or during a request. Loading disables the button; updates keep scroll position and announce how many additional rows appeared. A total is shown only when the paginator knows it. At `max`, loading stops even if more records exist. Set `max` at least as high as the normal page size; it bounds expansion and does not reduce the initial page.

Wide screens retain normal pagination; returning to a wide screen clears the expanded size. Simple and cursor pagination work too. Tables with `paginated(false)` or a default page size of `'all'` keep their existing behavior. With Warp Table, combine `mobileCards()` and `mobileLoadMore()` so `warpNativeBelow` supplies Filament's table below the breakpoint.

## Filter sheet

Use `$table->mobileFilterSheet()` to open the existing filter dropdown as a bottom sheet on phones, with a backdrop, a drag handle and a sticky action row. It works with or without `mobileCards()`.

```php
$table
    ->mobileCards()
    ->mobileFilterSheet()
    ->filters([
        SelectFilter::make('status')->options(['open' => 'Open', 'closed' => 'Closed']),
    ]);
```

`mobileFilterSheet(bool|Closure $condition = true)` accepts a condition evaluated on the table; `hasMobileFilterSheet()` reports whether it applies to the current dropdown layout. The sheet follows the panel breakpoint (`md` without the plugin). Extra table attributes are merged; use `extraAttributes(..., merge: true)` for attributes added afterwards.

Deferred filters keep Filament's Apply and Reset actions. With `deferFilters(false)`, filters update immediately and a **Show results** button fixed at the bottom closes the sheet. Drag the handle or heading down, tap the backdrop, or press Escape to close. Filament's existing active-filter badge is reused.

`FiltersLayout::Modal` continues to use the plugin's **Bottom sheets** setting. Inline layouts and wide screens keep their existing presentation. Sorting keeps Filament's native `<select>` and the operating system's picker.

## Swipe actions

**When you need it:** the quick things people do many times a day — *Mark as delivered*, *Call*, *Delete* — should be one swipe, not a tap on ⋮ and a tap on a menu item.

Swipe a card sideways and its buttons slide in from behind it. You name the actions of `recordActions()` that should appear; the buttons *are* those actions.

```php
use Filament\Actions\Action;
use Filament\Actions\ActionGroup;
use Filament\Actions\EditAction;
use Filament\Notifications\Notification;
use Filament\Support\Icons\Heroicon;
use Filament\Tables\Table;

public static function table(Table $table): Table
{
    return $table
        ->mobileCards()
        ->swipeActions(leading: 'delivered', trailing: ['edit', 'notHome'])
        ->columns([/* … */])
        ->recordActions([
            ActionGroup::make([
                Action::make('delivered')
                    ->label('Mark as delivered')
                    ->icon(Heroicon::OutlinedCheckCircle)
                    ->color('success')
                    ->requiresConfirmation()
                    ->visible(fn (Delivery $record): bool => $record->status !== 'delivered')
                    ->action(function (Delivery $record): void {
                        $record->update(['status' => 'delivered']);
                        Notification::make()->title('Delivered')->success()->send();
                    }),
                Action::make('notHome')
                    ->label('Not home')
                    ->icon(Heroicon::OutlinedHome)
                    ->color('danger')
                    ->requiresConfirmation()
                    ->action(fn (Delivery $record) => $record->update(['status' => 'not_home'])),
                EditAction::make(),
            ]),
        ]);
}
```

Swiping the card toward the end of the line (to the right in English) shows `leading` buttons; swiping toward the start (to the left) shows `trailing` buttons. Swipe all the way and the **first** button of that side runs (a confirmation still asks first).

### Table method

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `$table->swipeActions()` | `string\|array\|Closure\|null $leading = null, string\|array\|Closure\|null $trailing = null, bool\|Closure $fullSwipe = true` | | The names of the record actions behind each side. A closure receives `$record`. `fullSwipe: false` turns off running the first button by swiping all the way. |
| `$table->hasSwipeActions()` | | | Whether swipe actions are set. |

### Notes

- **Swipe works only on a table with `mobileCards()`.** On tables that are only `stackedOnMobile()`, or use Split / Stack layouts or `contentGrid()`, nothing is shown (the swipe column is hidden by CSS).
- **A name points at an action in `->recordActions()`**, the one you gave to `Action::make('delivered')`. It can be inside an `ActionGroup` or outside of it. A name that is not found throws a `LogicException` that lists the record actions of the table; it is raised when the table is drawn. More than **three** per side throws an `InvalidArgumentException` (when you write it, or when the closure is evaluated).
- **The buttons are your actions.** Visibility (`visible()`, `hidden()`), authorization, `requiresConfirmation()`, URLs, colors, icons and `disabled()` work exactly as defined; the buttons of a side are only those that are visible for that row. An action that is not visible for a row does not appear: if a side has no visible action, that swipe does nothing.
- An action inside an `ActionGroup` is evaluated with the record, also the group's own `visible()` condition.
- The swipe buttons are an extra copy of the same actions, so keep `recordActions()` as the one place where actions are defined. Keep them in `recordActions()` even when they appear only as swipe buttons.
- The call can come before or after `->columns()`.
- Swiping is off while rows are being reordered and while rows are selected for a bulk action. Only one row stays open; scrolling, searching or paging closes it. Tapping an open row does not open the record.
- Group headers and summary rows are not swiped.
- Inside a box that scrolls sideways (a code block, a wide table in a column), a sideways move scrolls the box and does not swipe the card.
- A short vibration confirms a full swipe on phones that support it.
- Swipes read the reading direction: in right-to-left languages the sides are mirrored.
- Each button is as wide as its label needs, between 72px and 112px; a longer label wraps. With two or three buttons on a side, they take at most 80% of the row together. The row stops open at the edge of the buttons, and a full swipe starts past that.
- With a mouse, swiping needs [`->mouseGestures()`](#plugin-methods).

### With Warp Table

`mobileCards()` and `swipeActions()` also work on a [Warp Table](https://warpui.com/table) (`->warp()`, version 1.5.0 or later). Below the breakpoint, Warp Table shows Filament's own table, so the cards and swipes are the same as on any table; on wider screens it is Warp Table's canvas. Nothing needs to be set: `mobileCards()` tells Warp Table the breakpoint with its `warpNativeBelow()`. With Warp Table 1.4 or earlier, screens between 640px and the breakpoint show the canvas table squeezed by the card CSS; update Warp Table, or use `->breakpoint('sm')`.

### Tables drawn by other code (Warp Offline)

The swipe also works on tables that are not drawn by Filament, so another plugin can give its own list the same cards and swipes. [Warp Offline](https://warpui.com/offline) uses it: when both plugins are installed, its offline list (drawn on the device while there is no signal) shows the `mobileCards()` of the resource and swipes with the names of `swipeActions()`. Nothing needs to be set for that; see the README of Warp Offline.

For your own code, the names can be read back with a public static method:

```php
use Qalainau\FilamentWarpMobile\Support\SwipeActions;

SwipeActions::namesFor($table);
// ['leading' => ['delivered'], 'trailing' => ['edit', 'notHome'], 'fullSwipe' => true], or null without swipeActions()
```

A side whose names come from a closure is returned as an empty list (the names depend on the record). The names are not checked against `recordActions()`: map them to what your table can do.

The script and the styles of Warp Mobile pick up these attributes (the buttons themselves are yours; the script only moves the row and clicks the first button on a full swipe):

| Element | What to put on it |
| --- | --- |
| The table, or any element around the rows | `data-fi-warp-mobile-swipe-table` and the class `fi-warp-mobile-bp-sm`, `-md` or `-lg` (the width below which rows swipe, like `->breakpoint()`) |
| Each row | `data-fi-warp-mobile-swipe-row`, and `data-selected="true"` while it is selected (nothing swipes while a row is selected) |
| One direct child of the row | the class `fi-warp-mobile-swipe-cell`; it is laid over the row. The other children of the row move with the finger |
| Inside it | `<div data-fi-warp-mobile-swipe data-full-swipe="true" class="fi-warp-mobile-swipe">` with up to two trays: `<div inert data-side="leading" data-count="1" class="fi-warp-mobile-swipe-tray fi-warp-mobile-swipe-leading">` (and `trailing`) |
| Each button in a tray | a `<button>` with the class `fi-warp-mobile-swipe-btn`, plus `fi-color fi-color-<color>` for a colored button (gray without them). An icon with the class `fi-icon`, then the label |

Draw the swipe cell only on narrow screens or hide it on wide ones: the styles show the trays only below the width of the class. Stop the click of the buttons from reaching the row if tapping the row opens something.

## Long press

Opt in to a sheet containing all of a card's existing record actions, including actions in groups. This gives actions beyond the three allowed on each swipe side a place to live.

```php
$table
    ->mobileCards()
    ->swipeActions(trailing: ['delete'])
    ->longPressActions();

$table->longPressActions(selection: false); // Actions only
```

`longPressActions(bool|Closure $condition = true, bool|Closure $selection = true)` works only on mobile card tables below the configured breakpoint. Hold a card for 500ms without moving eight pixels. With `->mouseGestures()`, a mouse hold works too. A successful hold suppresses the following card-opening click.

When selection is enabled and Filament bulk actions and a selectable checkbox are available, **Select** enters selection mode and selects that card. Tap or hold cards to toggle them; the bottom bar shows the count, Filament's existing bulk actions, and **Done**. Done clears the selection; an empty selection or page navigation also ends the mode. The original checkboxes remain available.

Actions stay in their original DOM and retain authorization, visibility, confirmation and URL behavior. Close the sheet by tapping the backdrop, pressing Escape, or dragging its heading down. The sheet has a dialog label, focuses its first action and returns focus to the card when closed. Keyboard users can continue using the regular row actions. Tables without `longPressActions()` keep their existing HTML.

## Pull to refresh

**When you need it:** people leave the list open all day. Pulling the page down is the way every phone app says "refresh".

It is on by default. Pull down at the top of a page, release when the arrow turns, and every Livewire component on the page is refreshed (`$refresh`) — the table, the widgets, the badges — without reloading the page. Text people were typing in a form stays, because the values are sent along with the refresh.

```php
use App\Filament\Resources\Deliveries\Pages\EditDelivery;

FilamentWarpMobilePlugin::make()
    ->pullToRefresh(except: [EditDelivery::class]);
```

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `pullToRefresh()` | `bool\|Closure $condition = true, bool\|Closure $reload = false, array\|Closure $except = []` | on | `false` turns it off. `reload: true` reloads the whole page instead of refreshing the components. `except` is a list of page classes where it does not work. |

### Where it does not work

It never works:

- over a `canvas`, a map (`.leaflet-container`, `.maplibregl-map`) or any element with the `data-warp-mobile-no-pull` attribute;
- on input fields, the tab bar, inside an open modal and while the sidebar is open;
- when the page is not scrolled to the top, or inside a box that can scroll by itself;
- while rows are being reordered.

When the phone is offline, pulling does not send anything; it shows a short message instead.

Turn it off for one page in two ways:

```php
// 1. In the plugin. It also applies to the child classes, so ListRecords::class means every list page.
->pullToRefresh(except: [EditDelivery::class, ListRecords::class])

// 2. On the page itself
class CreateSiteVisit extends CreateRecord
{
    public static bool $warpMobilePullToRefresh = false;
}
```

Mark a part of the page that people draw on or move with a finger (a signature box, a map) so a pull on it does nothing:

```html
<div data-warp-mobile-no-pull>…</div>
```

### Components that are not Livewire

A map or a chart drawn in JavaScript is not a Livewire component, so it is not refreshed. When a pull starts, Warp Mobile dispatches a `warp-mobile:refresh` event on `window`, once, before the components are refreshed. Listen to it to reload your own part:

```html
<div x-data x-on:warp-mobile:refresh.window="$wire.$refresh(); window.myMap?.reload()"></div>
```

Pull to refresh also keeps the browser's own "pull to reload" from starting, on pages where it is on.

## Bottom sheets

**When you need it:** a centered modal is hard to reach and to close on a tall phone. A sheet comes from the bottom, where the thumb is.

On phones, Filament's modals (confirmations and forms from actions) slide up from the bottom with a grab handle at the top, and their footer buttons stack to the full width. It is on by default. Slide-over modals and modals of `width: screen` are left as they are.

```php
FilamentWarpMobilePlugin::make()
    ->bottomSheets(false);
```

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `bottomSheets()` | `bool\|Closure $condition = true` | on | Turns the sheets on or off. |

Drag the handle or the heading down to close the sheet. A long form also closes when you drag it down while it is scrolled to the top.

### Notes

- **A sheet can be closed by dragging only if the modal closes when you click outside of it** (Filament's default, `closeModalByClickingAway()`). With `closeModalByClickingAway(false)` — a confirmation people should not dismiss by accident — dragging does not close it either; it springs back. Use the buttons.
- A sheet closes like Filament closes it when you click outside, so an action modal also unmounts its action.
- Search and select dropdowns, date pickers and notifications work inside a sheet.
- In the cancel/confirm footer, the primary button comes first and the cancel button last.

## Floating action button and touch targets

### Floating action button

**When you need it:** the one thing people do on a list — *New order* — should always be under the thumb.

```php
use Filament\Actions\CreateAction;
use Filament\Support\Icons\Heroicon;

protected function getHeaderActions(): array
{
    return [
        CreateAction::make()->icon(Heroicon::Plus)->floatingOnMobile(),
    ];
}
```

On phones the header action becomes a round button in the bottom corner, above the tab bar if there is one. An action without an icon becomes a wide button that shows its label. On wide screens it is a normal header button.

On a page with a floating button, the page gets extra room at the bottom, so when people scroll to the end, the last card's ⋮ and the pagination are not under the button. While scrolling, the button can still cover the ⋮ of a card in the middle of the list for a moment; scrolling a little further uncovers it.

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `Action::floatingOnMobile()` | `bool\|Closure $condition = true` | on when called | Turns the action into a floating button on phones. |

### Touch targets

```php
FilamentWarpMobilePlugin::make()->touchTargets();
```

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `touchTargets()` | `bool\|Closure $condition = true` | off | Buttons, links, checkboxes and pagination get a tap area of at least 44px on phones. |

Checkboxes in tables are made easy to hit by enlarging the table cell to 44px; the checkbox itself stays 22px.

Icon buttons (such as ⋮) and links keep their look: only the area that answers a tap grows around them. Buttons with a background or border and pagination buttons become 44px tall, and checkboxes 22px.

## Widths, tenancy and the look

**Which width.** Everything above applies *below* a breakpoint. The default is `md` (768px).

```php
FilamentWarpMobilePlugin::make()->breakpoint('lg');
```

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `breakpoint()` | `string\|Closure $breakpoint` | `'md'` | `'sm'` (640px), `'md'` (768px) or `'lg'` (1024px). Any other value throws an `InvalidArgumentException`. |

Cards and floating buttons also follow the breakpoint of the panel's plugin; in a panel without the plugin they use `md`.

**Mouse.** By default the gestures (swipe, pull, drag a sheet) answer fingers only. `->mouseGestures()` lets the mouse do the same. It is meant for demos in a phone-shaped frame and for trying the app on a desktop. While the mouse drags, the browser's own drag of links and images is stopped, so a slow drag on a card (which is covered by its title link) still swipes it.

For a demo, show the panel in an `<iframe>` about 390px wide (the size of a phone) inside a desktop page: the panel inside the frame sees a narrow screen, so the tab bar, cards and sheets appear, and with `->mouseGestures()` visitors can swipe and pull with the mouse.

| Method | Arguments | Default | What it does |
| --- | --- | --- | --- |
| `mouseGestures()` | `bool\|Closure $condition = true` | off | Swipe, pull to refresh and sheet drags work with the mouse as well. |

**Multi-tenancy.** Warp Mobile works with Filament's multi-tenancy. Tab addresses are made by Filament, so they include the tenant and nothing has to be configured.

**Dark mode, right-to-left and reduced motion.** The bar, cards, trays and sheets use Filament's colors and follow its dark mode. In right-to-left languages the swipe sides, the back arrow and the layouts are mirrored. With `prefers-reduced-motion: reduce`, the slide animations of the bar, the floating button, the swipe trays, the pull indicator and the sheets are turned off.

## Plugin methods

| Method | Arguments |
| --- | --- |
| `tabs()` | `array\|Closure\|bool $tabs = true` |
| `moreTab()` | `bool\|Closure $condition = true` |
| `hideOnScroll()` | `bool\|Closure $condition = true` |
| `backButton()` | `bool\|Closure $condition = true, bool\|Closure $always = false` |
| `breakpoint()` | `string\|Closure $breakpoint` |
| `touchTargets()` | `bool\|Closure $condition = true` |
| `pullToRefresh()` | `bool\|Closure $condition = true, bool\|Closure $reload = false, array\|Closure $except = []` |
| `bottomSheets()` | `bool\|Closure $condition = true` |
| `mouseGestures()` | `bool\|Closure $condition = true` |
| `homeScreenApp()` | `bool\|Closure $condition = true, string\|Closure\|null $name = null, string\|Closure\|null $shortName = null, string\|Closure\|null $icon = null, string\|Closure\|null $themeColor = null` |
| `appBadge()` | `int\|Closure\|null $count, bool\|Closure $condition = true` |

`FilamentWarpMobilePlugin::get()` returns the plugin of the current panel, and `FilamentWarpMobilePlugin::current()` returns it or `null` when the current panel has no Warp Mobile.

`$table->mobileCards()`, `$table->swipeActions()`, the column roles and `Action::floatingOnMobile()` are macros. They are available in every panel of the app, also in panels without the plugin (the plugin's styles and script are loaded on every page of the app).

## Content Security Policy (CSP nonce)

If your app sends a Content Security Policy without `'unsafe-inline'` in `script-src` and gives each response a nonce with Laravel's `Vite::useCspNonce()` (in a middleware, before the page is rendered), the plugin's inline scripts carry that nonce, so nothing is blocked. This covers the small script in the page head that adds `viewport-fit=cover` for the home-screen app. Livewire and Filament add the same nonce to their own scripts. Without a nonce, the plugin outputs exactly the same HTML as before.

```php
use Illuminate\Support\Facades\Vite;

// In a middleware, before $next($request):
Vite::useCspNonce();

$response = $next($request);
$response->headers->set(
    'Content-Security-Policy',
    "script-src 'self' 'nonce-".Vite::cspNonce()."' 'unsafe-eval'",
);
```

Keep `'unsafe-eval'`: the Alpine.js bundled with Livewire evaluates `x-data` and `x-on` expressions with `new Function`.

## Translations

Texts are available in English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional). The language follows the app's locale.

To change a text, publish the files:

```bash
php artisan vendor:publish --tag=filament-warp-mobile-translations
```

and edit `lang/vendor/filament-warp-mobile/<language>/mobile.php`. Swipe buttons and the buttons of sheets use the labels of your own actions and Filament's own texts.

## Testing

Warp Mobile draws on the server, so Pest feature tests can see it. Check the tab bar of a page:

```php
it('shows the deliveries tab with its badge', function (): void {
    $this->actingAs(User::factory()->create());

    $html = $this->get('/admin/deliveries')->assertOk()->getContent();

    expect($html)
        ->toContain('aria-current="page"')
        ->toContain('class="fi-warp-mobile-badge"');
});
```

Check that a row has its swipe buttons, by the label of the action (the buttons carry the class `fi-warp-mobile-swipe-btn`):

```php
use Livewire\Livewire;

it('puts the delivered action behind the card', function (): void {
    $this->actingAs(User::factory()->create());
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    Delivery::factory()->create(['status' => 'out']);

    Livewire::test(ListDeliveries::class)
        ->assertOk()
        ->assertSeeHtml('fi-warp-mobile-swipe-btn')
        ->assertSee('Mark as delivered');
});
```

Running an action behind a swipe is the same as running the table action:

```php
use Filament\Actions\Testing\TestAction;

Livewire::test(ListDeliveries::class)
    ->callAction(TestAction::make('delivered')->table($delivery));
```

The finger movements themselves (swipe, pull, drag) need a real browser; test them with a touch-enabled device in Playwright.

## Static analysis (PHPStan / Larastan)
The methods this plugin adds to Filament's components with `macro()` (`->mobileCards()`, `->swipeActions()`, `->mobileTitle()`, `->floatingOnMobile()` …) are not declared on the classes, so Larastan reports “Call to an undefined method” for them. The plugin ships a PHPStan extension that tells PHPStan about them, with their real parameters and return types:

- With [`phpstan/extension-installer`](https://github.com/phpstan/extension-installer), there is nothing to do.
- Without it, add the file to your `phpstan.neon`:

```neon
includes:
    - vendor/qalainau/filament-warp-mobile/extension.neon
```

The extension reads the macros that are registered when Larastan boots your app, so it needs [Larastan](https://github.com/larastan/larastan) (plain PHPStan does not boot the app). It also covers the macros your own app adds to Filament components.

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

## Support

Questions before or after buying: [warpui.com/support](https://warpui.com/support?plugin=mobile).

## License

Warp Mobile is a commercial plugin. See [LICENSE.md](LICENSE.md).
