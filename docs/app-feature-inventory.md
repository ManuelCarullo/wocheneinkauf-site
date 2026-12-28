# Wocheneinkauf App Feature Inventory

Source document for future website, App Store, support, and general user documentation copy.
Collected from the iOS app codebase on 2026-05-01.
Last updated: 2026-12-25.

## Product Summary

Wocheneinkauf is an iOS grocery planning app for households. It keeps grocery libraries, catalog items, recipes, shopping plans, active shopping runs, and shopping history together in one app. A household can plan from saved recipes, recurring basics, and quick ad hoc items, customize the resulting list, share the library through iCloud, and check items off while shopping.

The app is built around user-managed libraries. Each library contains its own catalog, recipes, selections, category order, active run, and history. Libraries can be private, shared with other iCloud users, or accepted from someone else.

## Core User Promise

- Turn recipes, household basics, and quick ad hoc items into a practical grocery plan.
- Keep reusable grocery catalog items organized by category.
- Reuse recipes, amounts, and default item quantities instead of rebuilding the same list every week.
- Share a grocery library with household members through iCloud.
- Run the shop inside the app with checkoff, remove, finish, and discard actions.
- Restore previous shopping plans from history.

## Audience

- Households that shop from recurring recipes and staple items.
- Couples, families, roommates, or shared households that need one grocery source of truth.
- Users who want a lightweight app-centered shopping workflow rather than a generic notes list.

## App Structure

The current app has three main tabs:

- `Plan`: build the next shopping plan from recipes, recurring basics, and quick ad hoc items; search recipes and basics from one field at the top of the plan screen, and create new ones with the + button.
- `Shop`: work through the active in-app shopping run.
- `Settings`: manage libraries, sharing, and profile name.

Sources: `GroceryListBuilder/GroceryListBuilder/App/ContentView.swift`, `GroceryListBuilder/README.md`.

## Feature Inventory

### Profile Onboarding

- First launch is gated by a profile onboarding screen.
- The user chooses a display name before using the main app.
- The app can seed the display name from the device name.
- The display name is used in shared planning metadata so household members can see who changed a selection or amount.
- Onboarding includes a preview of how the name appears in a shopping context.

Sources: `App/ContentView.swift`, `App/ProfileOnboardingView.swift`, `App/ProfileIdentitySettings.swift`, `App/ActorDisplayNameDefaults.swift`.

### Libraries

- Users start by creating a library or accepting a shared library.
- A valid empty-library state exists until a library is created or accepted.
- Users can create multiple libraries.
- Users can switch the active library in Settings by tapping it; a checkmark marks the active one (announced as selected by VoiceOver).
- Settings lists each library once, in Your Libraries and Shared with You sections.
- Each library's info button opens its detail screen.
- Owned libraries can be renamed from their detail screen.
- New Library and Rename in Settings open a small form with one name field and the system ✕ and ✓ buttons. Creating the first library keeps its welcome screen, with a large Create Library button.
- Any owned library can be deleted while at least one other library remains; deleting the active one switches to the first remaining library.
- The library detail screen opens Tags, which lists the library's tags with their recipe counts. A tag can be renamed or deleted for all recipes at once; deleting asks for confirmation, and renaming to an existing tag merges the two. The same editor changes the tag's icon. Shared libraries the user can't edit show the list read-only.
- Shared libraries show who shared them and the user's permission in their detail screen.

Sources: `App/ContentView.swift`, `Features/Settings/Views/SQLiteSettingsView.swift`, `Features/Settings/Views/SQLiteSettingsLibraryDetailView.swift`, `Features/Settings/Views/SQLiteSettingsLibraryPresentation.swift`, `Features/Settings/Views/SQLiteLibraryTagsView.swift`, `App/UI/Components/SQLiteLibraryEditorSheet.swift`, `Domain/SQLite/SQLiteLibrarySelectionState.swift`.

### iCloud Sync And Sharing

- The app uses SQLiteData with CloudKit sync.
- App data syncs through the CloudKit container `iCloud.dev.carullo.grocerysqlitedata`.
- Synced data includes libraries, catalog items, item aliases, recipes, recipe ingredients, shopping selections, category order, active runs, run entries, and history.
- Owned libraries can be shared through Apple's CloudKit sharing UI.
- Sharing uses private/read-write permissions.
- Incoming shared libraries are accepted through the app and scene delegate paths.
- At launch the app starts fetching from iCloud right away instead of waiting for the system to schedule the first sync.
- While no library is on the device, the start screen looks up iCloud directly: it shows "Looking for your libraries" while checking, "Loading your library from iCloud" while a shared or owned library is still downloading, and the empty state once nothing is on its way. Create New Library stays available on both loading screens.
- Pulling down in Settings syncs with iCloud right away.
- Sync and sharing errors are surfaced as user-facing alerts.
- Runtime maintenance runs at launch and foreground activation to repair sync-induced duplicate or orphaned data.
- Creating or managing shared libraries as the owner is gated by Premium.
- Premium can be unlocked through App Store purchase, restore, or Apple offer code redemption.
- Invited users can accept and use shared libraries without buying Premium.

Sources: `App/GroceryListBuilderApp.swift`, `App/PremiumEntitlements.swift`, `App/CloudKitSharingLifecycle.swift`, `Features/Settings/Views/SQLiteSettingsView.swift`, `Features/Settings/Views/PremiumLibrarySharingPaywallView.swift`, `Domain/SQLite/SQLitePersistence.swift`, `docs/SQLiteData-Dedupe-and-Maintenance.md`.

### Catalog

- Catalog items are scoped to the active library.
- Recipes and Plan basics draw from the reusable catalog.
- Users create catalog items from the Plan + menu, the Plan empty search results, and the recipe ingredient picker (its + button or its empty search results).
- Users can open item details from the info button on Plan basic rows and Plan recipe ingredient rows, and from Recipe Detail ingredient rows.
- Item deletion is blocked when recipes still reference the item.
- Item names are normalized for duplicate detection, including diacritic folding and lowercase keys; new items and renamed items are rejected when that normalized name already exists in the library.

Sources: `Features/Items/Views/SQLiteItemDetailView.swift`, `Domain/DataAccess/NormalizedName.swift`, `Domain/SQLite/SQLiteFeatureRepositories.swift`.

### Item Details

- Items have a name.
- Items have a grocery category.
- Items can store a default amount.
- Default amount units include grams, kilograms, milliliters, and pieces.
- Amount entry supports parsing typed values and optional units.
- Items have an availability flag for recipe use.
- Item details are a system form: name, a category menu, the recipe availability toggle, and the default amount.
- New items start as Uncategorized. With Apple Intelligence, the New Item sheet asks the on-device Foundation Models language model for a category that fits the name: right away for a name the sheet opened with, otherwise 0.3 seconds after typing stops. A row under Category shows "Suggesting a category…" with a spinner, then "Suggestion" with the category and a Use button. The suggestion is only applied when the user taps Use. The row appears only while the category is still Uncategorized; once the user picks a category, by hand or with Use, no further suggestions are made. When no category fits, the row disappears. Names are processed on device only; without Apple Intelligence the row never appears. Editing an existing item never suggests a category.
- Existing item detail screens list the recipes that use the item; each row opens that recipe.
- Existing item detail screens show shopping run usage metrics.
- Delete Item is a red row at the end of existing item details. Items that are in use show delete guidance under it and cannot be deleted.
- Deleting an item asks for confirmation in an action sheet anchored to Delete Item.

Sources: `Features/Items/Views/SQLiteItemDetailView.swift`, `Features/Items/Views/SQLiteItemDetailSections.swift`, `Domain/ValueTypes/ItemAmount.swift`, `Domain/Logic/ItemAmountFormatting.swift`.

### Item Categories

Current item categories:

- Uncategorized
- Vegetables
- Fruit
- Baked Goods
- Baking Supplies
- Breakfast & Spreads
- Deli/Prepared Foods
- Dairy
- Protein
- Canned & Jarred
- Pantry
- Spices
- Sauces
- Oils & Vinegars
- Snacks
- Frozen
- Beverages
- Alcohol
- Household
- Toiletries
- Other

Categories have localized titles and system symbols for UI grouping. Uncategorized is the first
default category and the one new items start in, but users can move it through manual category ordering.

Source: `Domain/ValueTypes/ItemCategory.swift`.

### Recipes

- Recipes are scoped to the active library.
- Recipes are listed alphabetically.
- Users can search recipes from Plan.
- Users create new recipes from the Plan + menu or the Plan empty search results; the editor opens with any typed search text as the name.
- Users can open recipe details from the info button on a Plan recipe row (also in its long-press menu).
- Users can edit and delete recipes from recipe detail.
- Recipe rows show ingredient count.
- Recipe rows show shopping run metrics, including number of shopping runs and last run date.
- Recipe detail shows the recipe name, ingredient count, shopping run metrics, and a read-only ingredient list.
- A recipe can have one optional source link. Recipe detail shows it as a Source row with the site's host (for example chefkoch.de); tapping it opens the page in the browser.
- Recipes can be marked as favorites, with the star in the Recipe Details toolbar or Add to Favorites / Remove from Favorites in a recipe's long-press menu in Plan or Add Recipes. Favorites show a small star after their name.
- Recipes can have tags (short labels such as Fast or Pasta). Recipe detail lists them as plain text.
- Favorites and tags belong to the recipe, so they sync and are shared with everyone in the library. They are not part of recipe files or the catalog export.
- Recipe detail has an Edit text button in the toolbar and a Delete Recipe button below the ingredients.
- Deleting a recipe asks for confirmation in an action sheet anchored to Delete Recipe.
- Recipes can be added in bulk with a recipe import from Settings > Recipes (see Settings).

Sources: `Features/ShoppingList/Views/Sections/SQLiteShoppingListRecipesSection.swift`, `Features/Recipes/Views/SQLiteRecipeDetailView.swift`, `Domain/ValueTypes/ExportMetricsSummary.swift`, `Domain/ValueTypes/ExportMetricsFormatting.swift`.

### Recipe Editor And Ingredient Picker

- Recipe editor supports new and existing recipes. It is a system form in one sheet: further steps push inside it instead of opening another sheet.
- A recipe requires a non-empty name.
- The Source section takes an optional web link. A missing `https://` is added on save; anything that is not an http(s) web address blocks saving with a footer hint. Links sync with the recipe.
- The Tags row opens a checklist of the library's tags, the unused starter tags Fast, Easy and Cheap, and a New Tag field. Names that differ only in case or accents count as the same tag. Tag changes are saved with the recipe.
- With Apple Intelligence, the editor asks the on-device Foundation Models language model which tags fit the recipe, for new and existing recipes. It needs a name and at least one ingredient, asks right away for a recipe opened for editing, and asks again 0.8 seconds after the name or ingredients change. Up to two suggestions appear under the Tags row, each with a Use button; a tag is only added when the user taps Use. Suggestions come from the library's own tags and from Soup, Salad, Pasta, Rice, Potatoes, Fish, Meat, Baking and Vegetarian. If the library already has a tag with the same meaning, such as "Nudeln" for Pasta, that one is suggested. Fast, Easy, Cheap and Vegan are never suggested, even if the library uses them. Without Apple Intelligence, no suggestions appear.
- Ingredients are chosen from catalog items: Add Ingredient pushes the ingredient picker, and picking an item returns to the editor.
- The ingredient picker supports search.
- The picker suggests frequently used items.
- The picker creates missing catalog items with a + button or a New Item button in empty search results; the search text becomes the name. New Item pushes the item editor with Back and ✓; saving adds the item to the recipe and returns to the editor, and Open Existing on a duplicate name adds the existing item instead.
- Items already in the recipe are marked and disabled.
- New ingredients inherit the catalog item's default amount when present.
- Ingredients can be assigned amounts and units, and their catalog category can be changed from a menu under the name.
- The ingredient list stays in edit mode: ingredients are reordered with the system drag handles and removed with the red delete control or a swipe.
- Duplicate ingredients are prevented.

Sources: `Features/Recipes/Views/SQLiteRecipeEditorView.swift`, `Features/Recipes/Views/Editor/RecipeEditorTagsView.swift`, `Features/Recipes/Views/Editor/SQLiteRecipeEditorIngredientsSection.swift`, `Features/Recipes/Views/Editor/RecipeEditorIngredientRow.swift`, `Features/Items/Views/SQLiteIngredientPickerView.swift`, `Features/Items/Views/SQLiteItemPickerPresentation.swift`.

### Shopping Plan

- The Plan tab builds the next shopping plan.
- Plan is the default main tab for new sessions.
- The navigation subtitle under Plan summarizes the draft (or, with an active run, how many items Add to Shopping adds).
- Plan lists Add Recipes, Selected, Suggested and Basics, in that order. It shows only the selected recipes, not the whole library.
- Selected holds the selected recipes with their ingredients. Tapping its header collapses or expands it; it starts expanded, the choice is stored per device, and it is left out when no recipe is selected. Selected basics stay in Basics.
- A recipe switched off in Selected stays there, dimmed, for about 4 seconds; switching it back on in that time keeps its skipped ingredients. Each further switch-off restarts the time. Counts and Add to Shopping update immediately.
- Add Recipes opens a sheet with all recipes, the number selected, and search. Switches take effect immediately, so the sheet has a close button instead of Done. The info button opens Recipe Details inside the sheet, and a search without results offers New Recipe.
- A tag row in Add Recipes filters by Favorites and tags (All, Favorites, then tags by number of recipes, hidden tags last). Several can be combined, and recipes must match all of them. The row is left out when there are no favorites or tags, and while searching. Filters are not saved.
- Tags can be Hidden by Default, by long-pressing the tag, from the … menu at the end of the tag row, or from the line that counts the hidden recipes at the end of the list. A recipe with at least one hidden tag is left out of All and Suggested; search, Favorites and any of its tags still show it. The choice is stored per device and library.
- Tags have an icon. Common English and German tags get one automatically, others a plain tag icon. Another can be chosen from about 40 symbols on the library's Tags screen or by long-pressing the tag in Add Recipes. Chosen icons sync and are shared with everyone in the library; renaming a tag keeps its icon.
- One search field pinned at the top of Plan searches recipes and basics together. While searching, matches are listed under Recipes and Basics.
- Plan search finds existing recipes and basics even when unselected entries are hidden.
- A + button next to Start Shopping opens a menu to create a New Recipe or New Item at any time. It stays reachable above the keyboard while search has focus.
- When a search has no matches, the empty state offers New Recipe and New Item.
- Both create sheets open with any typed search text as the name. After saving, the search field is set to the created name with the keyboard down, so the new entry is visible and can be toggled. New entries are not selected automatically.
- Recipe and item create sheets check the name while typing and show the result directly under the name field: an exact name match (ignoring case and accents) disables ✓ and offers Open Existing; similar names (plurals, word order, typos, contained names, shared German compound heads like -tomaten or -zwiebeln) show a warning with open rows but still allow saving.
- When spelling finds nothing and Apple Intelligence is available, the sheet asks the on-device Foundation Models language model, after a short typing pause, for existing names with the same meaning (synonyms, translations, close substitutes) and shows them as "Possibly the same". The lookup starts 0.3 seconds after typing stops; while the model runs, a small "Checking for similar entries…" indicator appears under the name field, and each confirmed match appears as soon as it is found. Long lists are sent in batches of 150 names. Names are processed on device only; without Apple Intelligence this step is skipped.
- Tapping a Plan row toggles it like its switch, in and out of search: it selects or deselects recipes and basics and includes or skips recipe ingredients. Disabled (empty) recipes ignore taps.
- Every Plan row has a trailing info button that opens Recipe or Item Details; long-press menus offer the same actions.
- Users can expand selected recipes to review ingredients through a standard disclosure row (Ingredients, with a chevron).
- Users can skip individual recipe ingredients.
- Users can override recipe ingredient amounts and units for the current plan.
- Users can add a per-plan note to a selected basic or included recipe ingredient from Add Note in its amount editor, or from its long-press menu. Notes are edited in a sheet with the system ✕ and ✓ buttons (Return adds a line); tapping a saved note opens it, and clearing the text removes it. Add Note is hidden for unselected basics and skipped ingredients.
- Empty recipes are disabled for shopping selection.
- Users can select basics from catalog items.
- Users can move existing Plan basics to another catalog category from the Plan row; this updates the reusable catalog item everywhere.
- Basics are grouped by category in standard disclosure rows that show the item count.
- Users can edit basic amounts and units for the current plan.
- Plan notes are carried into the active shopping run and restored through shopping history.
- Basics contributed by selected recipes are labeled so users know they are already included.
- Users can collapse all expanded plan recipes, basic categories, and amount editors from the Plan menu.
- Users can hide unselected basics and suggestions from the Plan menu while reviewing or editing selected items.
- Plan orders recipes, and basics within each category, by Most Used by default: entries picked often and recently in the library's last 100 finished shopping runs come first (each older run counts 0.9 times the next newer one), then the rest by name. Basics count only when picked as a basic, not through a recipe. Sort By in the Plan menu switches to Name; the choice is stored per device. Search results follow the same order.
- Plan suggests due recipes and basics in a Suggested section between Selected and Basics: an entry picked on at least three different days in finished runs is due once 80% of its median interval in days has passed since its last pick, and drops out again past 3 intervals (out of rotation, e.g. seasonal). Up to 5 recipes come first, then up to 3 basics whose median interval is at least 3 weeks; each group lists the most often picked first. Each row has a reason line ("Usually every 7 days · last 9 days ago"). Switching one on selects it; Not This Time in the long-press menu hides it until the next run finishes (per device). Already selected entries are not suggested. The section is hidden while searching or hiding inactive entries, and Show Suggestions in the Plan menu turns it off (per device). No Apple Intelligence involved.
- Tapping the Suggested header collapses or expands the section. It starts expanded, the choice is stored per device, and Collapse All collapses it.
- Users can edit the Plan category order from the Plan menu. Plan switches to an in-place reorder list of all categories; each drag is saved immediately, and Done returns to the plan.
- Users can clear the current draft.
- Users can open plan activity from the Plan menu to review who changed recipes, ingredients, basics, amounts, units, notes, clear actions, and history restores.
- Users can open shopping history from the Plan menu.
- The Start Shopping action starts a new run when no active run exists.
- When a run is already active, the Plan action changes to Add to Shopping and appends only selections not already represented by open Shop rows.
- If the active run started more than a week ago, Add to Shopping first asks whether to add to the current run or start a new one. Starting a new run finishes the old run into history, carries its unchecked rows into the new run, and merges the Plan selections into them.
- After starting or appending to a run, the current Plan selections are cleared.
- Shared-change metadata can show who last changed a selection or amount, while the synced activity feed keeps field-level plan audit entries.

Sources: `Features/ShoppingList/Views/SQLiteShoppingListView.swift`, `Features/ShoppingList/Views/SQLiteShoppingListDraftStore.swift`, `Features/ShoppingList/Views/Sections/SQLiteShoppingListRecipesSection.swift`, `Features/ShoppingList/Views/Sections/SQLiteShoppingListBasicsSection.swift`, `Features/ShoppingList/Views/AddRecipesView.swift`, `Features/ShoppingList/Views/Components/RecipeFilterControls.swift`, `Features/ShoppingList/Model/RecipeBrowseContent.swift`, `Features/ShoppingList/Model/HiddenRecipeTags.swift`, `Domain/ValueTypes/RecipeTagIcon.swift`.

### Shopping List Generation

- The generated list combines selected recipe ingredients and selected basics.
- Skipped recipe ingredients are omitted.
- Items are merged by category, normalized item name, and compatible base unit.
- Compatible amounts are combined.
- Kilograms and grams normalize to the same base unit for combining.
- Milliliters and pieces remain distinct base units.
- Results are sorted by category order and then item name.

Source: `Domain/Logic/ShoppingListBuilder.swift`.

### Active Shopping Runs

- The Shop tab shows the active in-app shopping run for the current library.
- Each library has at most one active run.
- Starting a run creates a dated Shopping Run.
- Runs store recipe count, basic count, selected snapshot data, contributing recipe IDs, and contributing item IDs.
- Run entries include category, title, optional amount description, and sort order.
- Run entries can show notes carried over from plan basics or recipe ingredients.
- Run entries store normalized item identity and amount base data so appended plan items can merge predictably with open rows.
- Users can check off items. A checked item stays in its place for 1.5 seconds before it moves to Completed; tapping it again in that time unchecks it (and returns it to Next Store if it was ticked there).
- Users can uncheck completed items.
- Users can remove lines from the active run. The confirmation toast offers Undo, which restores the line with its amount, note, category, and position.
- Users can swipe an open line to Next Store, which moves it into a synced section below the category groups, grouped by category; swiping it back returns it to its category, and Move All Back (section header or the … menu) returns every deferred line at once. Checking off a deferred line clears the deferral, and starting a new run from a stale run returns carried-over deferred lines to their categories.
- Each open category header in Shop has a … menu with Move Behind Next Category and Move Before Previous Category. A move steps past the next or previous category that still has open items, is saved as the run category order, and leaves the items in this store's list (unlike Next Store). VoiceOver offers the same moves as actions on the header.
- Completed items are grouped in a disclosure section.
- Remaining items are grouped by category.
- Users can edit category order for the active run in place from the … menu; each move is saved immediately.
- With no active run, Shop shows an empty state with a Go to Plan button.
- Users can finish a run.
- Users can discard a run from the … menu (with confirmation).
- The navigation bar shows the run status instead of a title: start time (time only on the same day, weekday within the last week, date before that) with open and done counts.
- Ticking and unticking play a light selection haptic; the success haptic is reserved for finishing a run.
- VoiceOver reads each run row as a toggle with a Checked or Not checked value.
- Finish and discard actions update history and remove the active run.

Sources: `Features/ShoppingList/Views/SQLiteShoppingRunView.swift`, `Features/ShoppingList/Services/SQLiteShoppingRunService.swift`, `Domain/SQLite/SQLiteTables.swift`.

### Shopping History

- History is scoped to each library.
- History stores snapshots of shopping plans/runs.
- History entries track status: active, finished, or discarded.
- History rows show date, status, recipe/basic summary counts, and contributor display name when available.
- Users can open a history entry to review its recipes, ingredients, skipped ingredients, basics, amounts, units, notes, and missing references before restoring.
- Users can restore a history entry back into the current shopping draft from the detail view.
- Restoring a history entry asks before replacing an existing draft selection.
- Restores can partially succeed when old recipe/item references no longer exist.
- Users can delete non-active history entries.
- History contributes usage metrics for recipes and items.
- Users can export the history of all libraries as a JSON file from Settings (see Settings).

Sources: `Features/ShoppingList/Views/SQLiteShoppingListHistoryView.swift`, `Features/ShoppingList/Services/SQLiteShoppingListHistoryService.swift`, `Features/ShoppingList/Model/ShoppingListHistorySnapshot.swift`, `Domain/ValueTypes/ExportMetricsSummary.swift`.

### Settings

- Settings is a standard iOS form with system row backgrounds in light and dark.
- Your Libraries lists owned libraries and ends with a New Library row; Shared with You appears when libraries are shared with the user.
- Tapping a library makes it active; its info button opens the library detail screen.
- The detail screen of an owned library shows its sharing status and offers Rename Library, Manage Sharing, and Delete Library (with a confirmation anchored to that button).
- The detail screen of a shared-with-me library shows who shared it and the user's permission, without owner controls.
- Non-premium owners see a Premium paywall before they can create or manage shared libraries. The paywall closes with the standard close button.
- Premium can be purchased, restored, or unlocked by redeeming an Apple offer code from the paywall.
- Users can edit their display name in Settings > Profile > Name. The name is trimmed when editing ends, so names with spaces can be typed.
- Recipe import and catalog export are in private testing (as of 2026-12): they show only in Debug builds and for allowlisted iCloud accounts, so don't promote them yet.
- Settings > Recipes > Import Recipes reads a recipe file (JSON, typically written by an AI assistant from online recipes) chosen in Files or pasted from the clipboard, and adds its recipes to the open library after a review. Ingredients use the library's item with the same normalized name; others become new items with the file's category, which the user can point at an existing item. A matched item with "for recipes" off is turned on; matched items keep their category. The same item twice in a recipe is merged. Recipes whose name is taken start unchecked and get a numbered name ("Name 2") when checked. Unsupported amounts and invalid source links are left out and shown. Everything is saved in one step. Disabled in shared libraries the user can only view.
- Settings > Recipes > Export Catalog shares a JSON file with the open library's items (name, category, default amount) and recipe names, plus the allowed categories and units, so an assistant can reuse the exact item names. Format of both files: `GroceryListBuilder/docs/recipe-import.md`.
- Settings > Data > Export History shares a JSON file with every finished history entry from all libraries, including shared ones, with recipes, ingredients (amount, unit, note, skipped), basics, item categories, and counts of deleted recipes, recipe ingredients, or basics. Names and amounts are kept as planned; entries from before 0.12 are resolved against the current catalog. The file is built on device and only leaves it through the share sheet. Format: `GroceryListBuilder/docs/history-export.md`.
- Settings includes a top-right Help button with tab-by-tab guidance, a typical planning workflow, detailed plan adjustment instructions, iCloud sharing guidance, and support/privacy links.
- Help links to the website user guide for full workflow instructions.
- Debug builds include a diagnostics entry.

Sources: `Features/Settings/Views/SQLiteSettingsView.swift`, `Features/Settings/Views/SQLiteSettingsRows.swift`, `Features/Settings/Views/SQLiteSettingsLibraryDetailView.swift`, `Features/Settings/Views/SQLiteSettingsLibraryPresentation.swift`, `Features/Settings/Views/PremiumLibrarySharingPaywallView.swift`, `Features/Settings/Views/SQLiteHelpView.swift`, `Features/Settings/Views/SQLiteDiagnosticsView.swift`, `Features/HistoryExport/`, `Features/RecipeImport/`, `Features/CatalogExport/`.

### Localization

- The string catalog source language is English.
- English and German localizations are present.
- German copy uses informal "Du" per app instructions.
- User-facing strings are expected to live in `Localizable.xcstrings`.

Sources: `GroceryListBuilder/Localizable.xcstrings`, `GroceryListBuilder/AGENTS.md`.

### Accessibility And Native iOS Behavior

- The app uses native SwiftUI controls such as tabs, navigation stacks, lists, forms, toggles, menus, disclosure groups, confirmation dialogs, and sheets.
- Several shopping and category reorder controls include explicit accessibility labels, values, hints, and accessibility move actions.
- Toasts announce messages through UIAccessibility.
- The app uses haptic success feedback after saves and important shopping/history actions.
- The profile onboarding layout adapts for Dynamic Type and hides its preview at large accessibility sizes or constrained heights.
- Every screen supports text sizes up to AX5 (since 1.5.0). At accessibility sizes, Plan rows move their info button and switch under the name, and amount editors stack the amount field, the − and + buttons and the unit. Recipe and item names wrap instead of truncating. Icons and badges grow with the text.
- The action buttons above the tab bar (Add to Shopping, Start Shopping, Finish Shopping, +) stop growing at the largest standard size, like the tab bar; at accessibility sizes, touch and hold one to see its label enlarged (Large Content Viewer).
- Editors and the note sheet use the system ✕ and ✓ toolbar buttons (VoiceOver reads Cancel and Save or Done).
- With Reduce Motion on, sliding transitions become fades and springy animations become short ease-outs.

Sources: `App/UI/Toast.swift`, `App/ProfileOnboardingView.swift`, `App/UI/Theme/AppMotion.swift`, `Features/ShoppingList/Views/Components/ShoppingPlanRowControls.swift`, `Features/ShoppingList/Views/Sections/SQLiteShoppingListBasicsSection.swift`, `Features/ShoppingList/Views/Sections/SQLiteShoppingListRecipesSection.swift`, `Features/ShoppingList/Views/SQLiteShoppingRunView.swift`.

## Privacy-Relevant Facts For Website Copy

- The app stores grocery libraries, catalog items, recipes, shopping selections, active shopping runs, history entries, profile display name, and local settings.
- App data is stored through the app's SQLiteData runtime.
- If iCloud is enabled, app data can sync through Apple CloudKit.
- Shared libraries are only shared through Apple iCloud sharing.
- The profile display name can be visible to people sharing a library because it is used for change attribution and history attribution.
- The codebase search found no analytics, ads, or third-party tracking SDK references in the app source.
- Catalog export writes a JSON file of one library's items and recipe names on device; it leaves the device only when the user shares it. Recipe import reads a file or pasted text the user provides and sends nothing anywhere.
- History export writes a JSON file on device, including display names of whoever started each shopping run; it leaves the device only when the user shares it.
- Privacy-sensitive data flows found in the app are local app storage, iCloud/CloudKit sync and sharing, the display-name default from device name, and shared shopping audit metadata.

Sources: `Domain/SQLite/SQLiteTables.swift`, `App/GroceryListBuilderApp.swift`, `App/ProfileIdentitySettings.swift`, `App/ActorDisplayNameDefaults.swift`, `Domain/ValueTypes/ShoppingSelectionMetadataFormatter.swift`, `wocheneinkauf-site/privacy/index.html`, `wocheneinkauf-site/datenschutz/index.html`.

## Suggested Marketing Angles

### Primary Positioning

Wocheneinkauf is a shared household grocery planner that turns recipes and everyday basics into an in-app shopping run.

### Short Value Propositions

- Plan from recipes and staples in one place.
- Share one grocery library with your household.
- Customize each shop without editing the original recipe.
- Combine duplicate ingredients automatically.
- Check items off in a focused shopping run.
- Restore past shopping plans when a week repeats.

### Feature Callouts

- Shared household libraries with iCloud.
- Recipe-based grocery planning.
- Basics for recurring staples.
- Smart merging of duplicate ingredients and compatible amounts.
- Category-based shopping organization.
- Editable category order for the active shopping run.
- Shopping history with restore.
- English and German localization.
- No analytics or ads found in app code.

### Example Website Sections

- "From recipes to a real shopping run": recipe selection, skipped ingredients, amount overrides, start shopping.
- "One library for the household": iCloud sharing, owned/shared libraries, display names for changes.
- "Catalog once, reuse every week": item defaults, categories, recipe usage, frequent ingredient suggestions.
- "Shop without rebuilding the list": checkoff, completed section, Next Store section, remove items, finish/discard.
- "Repeat what worked": history restore and recipe/item usage metrics.

### Possible App Store Keywords

grocery list, shopping list, meal planning, recipes, household, shared list, iCloud, pantry, weekly shopping, groceries, family, ingredients, staples

## User Documentation Topics To Write Later

- The website includes mirrored English and German user guide pages at `/guide/` and `/de/guide/`.
- Getting started: choose a display name, create the first library.
- Creating and switching libraries.
- Sharing a library with another iCloud user.
- Accepting a shared library.
- Adding quick items directly in Plan Basics.
- Opening item details from Plan info buttons and Recipe Detail.
- Creating a recipe.
- Adding ingredients from the catalog.
- Creating a new ingredient while editing a recipe.
- Planning a shop from recipes.
- Adding basics to a plan.
- Skipping ingredients for one shop.
- Editing amounts for one shop.
- Starting and finishing a shopping run.
- Restoring a previous plan from history.
- Understanding shared change labels.
- Troubleshooting iCloud sync and read-only shared libraries.

## Documentation Notes

- `GroceryListBuilder/README.md` describes the current three-tab app structure: Plan, Shop, Settings.
- `GroceryListBuilder/README.md` no longer references the removed history-retention setting or missing CloudKit rollout document.
- Reminders/export wording remains in some localization and table fields, but no EventKit/Reminders integration code or `EventKit` imports were found in app source.
- Website copy should avoid promising Reminders export unless the feature is reintroduced or confirmed elsewhere.

## Source Map

- App entry and tabs: `GroceryListBuilder/GroceryListBuilder/App/ContentView.swift`
- App bootstrap and CloudKit: `GroceryListBuilder/GroceryListBuilder/App/GroceryListBuilderApp.swift`
- Share acceptance: `GroceryListBuilder/GroceryListBuilder/App/CloudKitSharingLifecycle.swift`
- Profile onboarding: `GroceryListBuilder/GroceryListBuilder/App/ProfileOnboardingView.swift`
- SQLite tables: `GroceryListBuilder/GroceryListBuilder/Domain/SQLite/SQLiteTables.swift`
- Persistence and sync setup: `GroceryListBuilder/GroceryListBuilder/Domain/SQLite/SQLitePersistence.swift`
- Shopping list builder: `GroceryListBuilder/GroceryListBuilder/Domain/Logic/ShoppingListBuilder.swift`
- Categories and units: `GroceryListBuilder/GroceryListBuilder/Domain/ValueTypes/ItemCategory.swift`, `GroceryListBuilder/GroceryListBuilder/Domain/ValueTypes/ItemAmount.swift`
- Recipes: `GroceryListBuilder/GroceryListBuilder/Features/Recipes/`
- Catalog/items: `GroceryListBuilder/GroceryListBuilder/Features/Items/`
- Shopping plan/run/history: `GroceryListBuilder/GroceryListBuilder/Features/ShoppingList/`
- Settings: `GroceryListBuilder/GroceryListBuilder/Features/Settings/`
- Localizations: `GroceryListBuilder/GroceryListBuilder/Localizable.xcstrings`
