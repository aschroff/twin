# Tests — Overview

> The **technical** inventory: every test, what it checks, and where it lives. The map that says
> which part of the app each test belongs to — and what is not covered at all — is
> `Assets/Tests/PROCESS_LANDSCAPE.md`, which is also the document the business department reads.
> It replaced `TESTUEBERSICHT_FACHABTEILUNG.md` (TWIN-454).

256 tests in three folders

| Folder | Tests | What it needs |
|---|---|---|
| `Assets/Tests/EditMode/` | 109 | nothing — no scene, no app, no network |
| `Assets/Tests/PlayMode/NoAPICalls/` | 132 | the real app, no external service |
| `Assets/Tests/PlayMode/APICalls/` | 15 | a key in `Assets/Tests/Helper/testsecrets.json`; costs tokens |

Every test carries exactly one category from `Assets/Tests/Helper/TestCategories.cs` (P01–P07,
K01–K05, `T00_technical`); `TestCategoriesGuardTests` fails when one carries none or more than
one. The **Category** column below gives it without its suffix.

The PlayMode tests that derive from `PlayModeTestBase` load the *Maker Main* scene and drive the app
through its real UI. `PlayModeTestBase` redirects the data path to a temp directory per test, so
runs never touch your own twins — and since TWIN-460 the painted texture's PlayerPrefs key too
(`PaintIsolationPlayModeTests`).

Run them from the Unity Test Runner, with `unity cmd run_tests` (see `Maker/CLAUDE.md`), or from
the automation menu **Tools → Template PoC → …** (results are written to
`Temp/TemplatePoCResults.json`, see `Assets/Tests/Editor/TemplatePoCRunner.cs`).

## Base classes

| File | Purpose |
|------|---------|
| `PlayModeTestBase.cs` | Scene loading, temp data path, UI helpers (click by name/path, wait for mode, find list entries, `DragOnCanvas` for painting, `BackToMain`). `LoadAppScene()` is the scene load on its own, for a test that starts the app a second time on the same data path. |
| `NoAPICalls/TwinPaintTestBase.cs` | App flows shared by painting tests: load the LipEdema twin, select a view, choose the current group, paint with a marker, show/hide a group, assert parts are usable, `OpenTwinFromList` (through the twin list) and `OpenTwinById` (by profile id, also reaches versions), `AssertOnlyActiveTool`, `Stroke`. |
| `NoAPICalls/EditUITests/EditUiTestBase.cs` | Base of the Edit-screen tool tests (derives from `TwinPaintTestBase`): `OpenEditScreen`, `FrameBodyForPainting`, the panel flows of a tool (`OpenToolPanel`, `EnterToolPanel`, `CloseToolPanel`, `PrepareToPaintWithPanel`), `ToolRow` / `SelectTool`, `CreateTwin`, `RestartApp`, `ItemId`, `ZoomOut`, `PaintInOneFrame` (a whole stroke within one frame), `ChangedPixels`, `Nearest`. |

## `NoAPICalls/` — app tests, no external services

Tests of one tool of the Edit screen go into the subfolder `NoAPICalls/EditUITests/`, one class
per tool. The subfolder only sorts them; the namespace stays `NoAPICalls`, the folder still means
"no external service", and the category says the process (P02).

| Test | Category | What it checks |
|------|----------|----------------|
| **SaveTwinPlayModeTests**<br>`SaveButton_OpensSaveMode` | P01 | Save screen opens, its buttons are present, a new twin can be created and appears in the twin list. |
| **TwinNameValidationPlayModeTests** (5 tests) | P01 | `TwinNameValidator` on the save screen: a duplicate name (through both "New" and "Save as"), invalid characters (non-ASCII letters, symbols, reserved punctuation), an empty or whitespace-only name, a name that already contains a dot (rejected by the dot-count check before the character regex runs, since the UI appends its own `.000`), and the 11/12-character length boundary. Each rejected name leaves the screen in Save mode and shows the matching localized toast (`TwinNameValidator.InvalidNameMessage` / `AlreadyExistingNameMessage`); the 11-character name succeeds and appears in the twin list. |
| **InfoDisplayPlayModeTests** (5 tests) | P01 (2) · P02 · P03 · P07 | The status displays: the twin name in the header of every screen and the Twin/Version/Tool/Group block of the overview overlay — after a reset (the app falls back to `default.000`), after loading and after creating a twin, when a tool is picked and when the current group changes. The only class whose category sits on each test rather than on the class. |
| **LoadEveryTwinTests**<br>`EveryTwinInTheList_LoadsWithoutError` | P01 | Loads every twin in the list, one after the other, twice round — written for a `NullReferenceException` in `Model.LoadData` that only a switch through the whole list showed. |
| **TwinLoadingMemoryTests**<br>`LoadingTheSameTwinAgainAfterOthers_CostsNoMoreMemory` | P01 | Puts the app into the same state twice, with four other twins opened in between, and compares the memory retained — weighing every live texture, because the 8192×8192 body paint does not show up in `Texture.currentTextureMemory`. Catches growth per twin switch, which is what killed the app on an iPad Air; the absolute numbers belong to the editor. |
| **TwinActivityMemoryTests**<br>`WorkingInSeveralTwins_DoesNotKeepGrowingMemory` | P01 | The same with a stroke painted in each twin, over three rounds: noise wobbles, a leak rises, so each step is checked against the noise band and the whole climb against twice that. |
| **TextureSaveCostTests** (2 tests) | P01 | Breaks the cost of saving the painted texture down into its steps, and measures the same picture without the two steps that look unnecessary. **Asserts nothing** — the output is the point. |
| **TextureSaveReadbackTests**<br>`ReadingBackDirectly_IsCheaperAndGivesTheSameImage` | P01 | That reading the paint back directly (`PaintTextureSaver`, TWIN-459) costs less than the route through a `Texture2D` and gives the same image, compared pixel by pixel at sample points. |
| **UndoRedoPlayModeTests** (2 tests) | P02 | Undo/redo in the editing header, through the real buttons of the prefab: a click takes the last painted part out of its group, off the body (pixel comparison) and out of the save data, the next click brings it back at its place and repaints it, new paint afterwards ends the redo history. The second test pins the configuration that keeps the body texture from being copied per stroke — `undoRedo: None` on the body, `storeStates` off on every tool, no PaintIn3D undo button left — and that painting leaves no texture states behind (that copying got the app killed on the seventh stroke on an iPad Air). |
| **MarkerPlayModeTests** (6 tests)<br>`EditUITests/` | P02 | The Marker tool of the Edit screen. Its panel offers 16 rows in a blank twin — 8 solid and 8 dotted markers, one of each per colour — and every row switches on its own tool and nothing else, carries no name yet and saves its name under an id of its own. Every marker paints in its own colour: a dot per marker, the average of the pixels it changed is closest to the colour of the marker's paint component and within 0.35 of it per channel, all 16 reported together. The body texture starts out **white**, so the dots go onto the same spot, each over the one before — a white dot on a blank body changes nothing. A marker name belongs to its twin: entered, changed and deleted in twin A, it shows and is stored in A only, never in B, across switches back and forth. A stroke becomes a part of the current group that knows its marker (kind, name, colour, the marker's name as meaning, its view); a second stroke with the same marker continues the part, another marker starts a new one. The dotted marker leaves gaps — the same stroke covers at most 60 % of the solid one's pixels (36 % measured); it is painted zoomed out, because in the body view the dots grow into each other (78 %). A painted marker comes back after a restart of the app, part and paint. |
| **StickerPlayModeTests** (10 tests) | P02 | The Sticker tool of the Edit screen. **Images per twin:** the image behind a sticker slot — and the image its hash points at — follows the twin that is open, and an imported twin brings its own images for slots the open twin uses with different ones. **Panel:** a blank twin offers 10 slots, all with the default image, unturned and at default size; every slot switches on its own tool and nothing else, carries no name yet, and has an id and a hash of its own (the hash is the id's character sum modulo 100, so two slots can collide — they would show each other's image after a load). **Own image:** every slot, given a one-coloured image of its own, places that colour (nearest of the ten). **Name:** entered, changed and deleted in twin A, it shows and is stored in A only, never in B. **Edit buttons, on the tool:** left/right turn by ±45° (eight turns are a full circle), horizontal/vertical flip the sign of the scale's x/y, expand ×1.5 and shrink ×0.6667 (not an exact inverse, so sizes are compared to 0.001); only the selected slot changes. That a new image puts its slot back to unturned and default size is not tested. **Edit buttons, on the body:** with a four-coloured test image, expand covers about 2.25× the area (2.50 measured) and shrink about 0.44× (0.47), a horizontal flip swaps left and right, a vertical one top and bottom, two turns left or right turn the quarters by 90° in opposite directions. **Data model:** a sticker becomes a part of the current group with kind, tool, the slot's id (`guidTool`, which finds the image again), the slot's name as meaning and its view; the same slot continues the part, another slot starts one. **Undo/redo** take a sticker off the body and put it back exactly. **Restart:** two stickers — an own image turned and flipped, and the default image — come back pixel for pixel. A sticker repainted from its command (undo/redo, hiding a group, loading) differs from the live placement in a few edge pixels (224 of 646 087 with an own image, 2 188 with the default one, the same every time), so what is restored is compared with a replay, and the replay with the live placement within 1 %. |
| **PartTemplateServiceTests** (11 tests) | P02 | The Text→Part service (`Assets/Code/Proc/Paint/`): painting a body region into the active group, tool override (colour, metadata, sticker rejection), current-tool resolution with marker fallback, the region catalog, region names per language (enmed/demed/demedlatin), and the save format (linear file growth, no texture references, part↔group and texture links restored on load). |
| **RegionUiPlayModeTests** (7 tests) | P02 | The Region screen (Edit → Region, TWIN-477) — the screen in front of `PartTemplateService`, which until then had no test. It opens with one row per region of the template catalog, and reopening rebuilds the list rather than adding a second copy of every row; it switches off the camera gestures, so a swipe over the list does not turn the body. Tapping a row paints the region into the current group: one new part carrying the region key and the localized region name, linked to its group, and visible on the body (pixel comparison) — all of which survives leaving and reopening the twin. The region is painted with the marker picked before opening the screen (its name and colour go onto the part); with a sticker picked, which cannot carry a region template, it falls back to the first marker (`Blue`) instead of painting nothing. |
| **TextUiPlayModeTests** (10 tests) | P02 | The Text screen (Edit → Text, mode `EditText`, TWIN-489), which until then was checked by hand only (06/06 a). It opens with the text field, the size dropdown and one row per text colour, and its Edit button leads back; it switches off the camera gestures. What is typed is what the decal camera renders (`Dynamic Decal/Decal Canvas/Decal Text`). Each colour row makes its own `<Colour> Tool Paint Dynamic Decal` the only active tool, and a size from the dropdown goes onto all eight text tools (option n → radius n / 100). Stamping a text adds one part to the current group, visible on the body (pixel comparison), carrying the text, colour, tool and the row's meaning — and all of that survives leaving and reopening the twin. Three tests pin known faults and are `[Ignore]`d until their tickets are fixed: the dropdown shows a different size than the tools stamp with (TWIN-501), two texts in the same colour become one part (TWIN-503), and a redraw of the body paints every placed text with the text typed last (TWIN-497/TWIN-498). |
| **ProgrammaticPaintingTests**<br>`PaintTemplateParts_ThreeRegions` | P02 | Regression test for driving the CW paint pipeline from code (marker stroke, filler area): parts get the right tool metadata, a stored view, and survive the save round trip. Foundation of the template library generator. |
| **GroupDetailPlayModeTests**<br>`PaintingPerGroup_ShowsOnePartPerSelectedGroup` | P03 | Paints one part into every group of the LipEdema twin (a different marker each) plus one into a newly created group; then on the group detail page selects one group at a time and verifies exactly that group's single part is listed. |
| **GroupPlayModeTests**<br>`HideAndShowGroup_KeepsItsParts` | P03 | Hiding and showing a group (overlay toggle) replays the visible groups; the hidden group keeps its parts, they stay bound to the paintable texture, and painting still works afterwards. |
| **GroupPlayModeTests**<br>`GroupList_ShowsPartCounts_AddsAndDeletesGroups` | P03 | Group list dialog: part count per group, adding a group by naming the empty entry (it becomes the current group and a fresh empty entry appears), deleting a group that is not the current one. |
| **GroupPlayModeTests**<br>`SaveAndReload_KeepsGroupsPartsAndTheirLinks` | P03 | Groups, their parts, part↔group links, visibility flags and the selected group survive leaving the twin and coming back. |
| **ViewPlayModeTests** (3 tests) | P04 | Stored views: a view is six numbers (the body's yaw and pitch, the camera's position, its zoom), so the tests compare numbers rather than pictures. A stored view comes back when it is activated, comes back after the twin was turned, and survives leaving and reopening the twin. Each test first asserts that the pose really changed, so a `select` that does nothing cannot pass. Screenshots go to `Application.temporaryCachePath/ViewShots/` for looking at. |
| **ShapePlayModeTests** (8 tests) | P04 | The Shape screen — the seventh tool of the Edit bar, and until TWIN-473 the only one with no test at all. That the screen opens with its six buttons; that each of the five still calls `Model` (the call is wired in the prefab's inspector, where a rename or a re-parent can drop it without a word — the button would still look right and do nothing, which is what this test is here to catch); that the four functions do what they say — the figure changes and, despite `overall_random`'s name, repeats itself, the face stays inside ±2, arms and hands toggle back and forth, Reset undoes all four; and that a changed figure survives save and reload. The face is not part of that last one: `ConfigData` has no field for the expressions, so it is never saved (see the open points in `PROCESS_LANDSCAPE.md`). |
| **TourProcessPlayModeTests**<br>`ExportStandardViews_WritesScreenshotPerView` | P04 | Opens a twin's Menu screen, clicks "Export standard views" (which only starts a coroutine, so the test ticks a few frames), and asserts one `screenshot_<profile> - <view>.png` per configured `StandardViewManager` view. |
| **DocumentPromptPlayModeTests** (3 tests) | P05 | The dynamic prompt for Document → Twin: the two editable Settings rows arrive with their shipped default **in full** (a character limit that is too small truncates it), and the assembled prompt carries the language directive, both rows, every group of the twin, the tools split into "has a meaning" and "still free", and all 98 region keys. Also that the tool inventory lists every marker and filler — including the first row of each panel, which the older report prompt skips. The prompt is written to `Application.temporaryCachePath/DocumentPrompt/` for reading. The third test walks Upload → pick → review screen (handing the pick over directly, since an OS dialog cannot be driven) and checks the screen names the file and carries the whole prompt. |
| **DocumentApplyPlayModeTests** (7 tests) | P05 | Applying a document mapping to the twin — the only step of Document → Twin that changes anything. Nothing ticked changes nothing; what *is* ticked lands exactly where it should (group created, free tool given its meaning **before** anything is painted with it, a two-region finding as two parts carrying the document's text, the patient text appended to the report without losing what was there, the user's current group put back, all of it surviving the save); and what the twin does not allow is refused per item without costing the rest — a tool that already means something keeps its meaning, an unknown tool or region drops only its own item, the same region twice stays one part. The fourth test drives the **review screen**: a row per proposal plus a heading per block, every row unticked *and looking unticked* (the tick's alpha is asserted — the row prefab came from the group list, where the tick sat inside the toggled graphic and stayed visible), the region count on the row that costs the parts, a long treatment line that has to **wrap** rather than clip (its row must be taller than a short one and tall enough for its own text), then Apply through the real button of the prefab — after which the applied rows come back ticked, dimmed and locked, and a second Apply writes nothing. Ticking a finding also ticks the group and the tool it needs, so the screen shows everything that would be written. The last two tests cover the group chip (the picker offers the twin's groups and the proposed ones, writing the choice back into the proposal without touching the twin, and the text below follows it) and the way back to a proposal already in hand (leaving the screen writes nothing, returning needs no upload, and a mapping read for another twin is refused). Screens are written to `Application.temporaryCachePath/UploadReview/` for looking at. |
| **UploadPlayModeTests** (2 tests) | P05 | The Upload button of the main screen opens the upload panel, which offers exactly two ways for a document to reach the twin — a photo and a file — each labelled from the localization table and wired to `DocumentUploadProcess` with its variant. The pick itself opens an OS dialog and is not driven. The second test covers the third entry, the way back to a proposal already in hand: it is configured but **not offered** before anything has been read, appears once a proposal exists, and disappears again for a twin the proposal was not read for. |
| **PartsScreenshotProcessPlayModeTests**<br>`ExecuteSync_WritesScreenshotForLinkedPart` | P05 | Paints a part on LipEdema, links it into the "Swell" group, runs `PartsScreenshotProcess.ExecuteSync` the way `VersionSequenceProcess` does (awaiting `ExecuteCompleted`), and asserts the `screenshot_<profile> - <group> - part <id>.png` file lands in the profile's data folder. |
| **MissingScreenshotsButtonPlayModeTests**<br>`CreateMissing_ShootsTheUnshotPartAndShowsItInTheList` | P05 | The "create missing images" button of the group detail panel (TWIN-466): it knows how many parts have no screenshot, shoots exactly those, and the list shows the picture afterwards. |
| **PartsDescriptionButtonPlayModeTests**<br>`Buttons_OfferOnlyThePartsThatCanActuallyBeDescribed` | P05 | The two description buttons of the group detail panel (TWIN-468) say what a press would do — the number on the label and whether the button is alive — for one part in three states: no image (nothing to offer), image but no text (the plain button offers it), image and text (only the forced button still offers it). Spends no token. |
| **PartsDescriptionPlayModeTests** (4 tests) | P05 | What "describe every part" may and may not touch, without spending a token: text that is already there is left alone, in the plain and in the forced variant; a part without a screenshot is never a candidate (the model is asked about the picture); described parts are skipped unless forced. The run used to stamp a placeholder into every description *before* asking, and that placeholder was what stayed when the asking did not happen. |
| **PartMenuPlayModeTests** (3 tests) | P05 | The three entries of the part detail page (TWIN-474) each have an action and a localized label — the Delete entry used to sit there with an empty `onClick`, and two labels were keys no table has. Delete really takes the part away and goes back to the body; taking the picture writes the screenshot **and** gives the screen back (the recorder hides the whole canvas, which used to strand the app on the bare body). |
| **SkinProcessPlayModeTests**<br>`ExportSkin_WritesSkinPngForSelectedProfile` | P05 | Opens a twin's Menu screen, clicks "Export skin", and asserts `skin_<profile>.png` is written to the profile's data folder. |
| **ImportTwinPlayModeTests** (10 tests) | P06 | Export/import of a twin: the paint is visible as soon as an imported twin is opened (it travels as `Texture.png` in the twin folder, because the in-app texture cache never leaves the device); groups, parts and their links survive the round trip; an import never overwrites a twin that is already there — it takes the id from its config when that is free and otherwise the first free `V01`, `V02`, … of exactly that id, and a returning twin keeps its suffix (`000V01` becomes `000V01V01`); the twin is named after its config, not after the zip file (which anything may rename); importing while a twin of the same name is open keeps both apart and leaves the open version marked in the list; a twin directory the app did not write (a copy, a second download) does not break the version list; and a broken archive leaves the existing twins untouched. |
| **NewVersionPlayModeTests** (5 tests) | P06 | Adding a version to the open twin (manual 11/01, 11/02): New on the versions screen starts an empty version, without groups or parts, under the label from the input (which proposes the date, `MM-dd-yy-mmss`); the New Version button of the main screen and Save as both clone the open version with groups and parts, and differ only in the label (the date, set automatically, or the input); what is added to a clone stays out of the original; a clone onto version `000` of a twin that has one is refused. In every case the version that was open keeps what it had, on disk too. |
| **SettingsUiPlayModeTests**<br>`SettingsButton_EnablesSettingsMode` | P07 | Settings screen opens. |
| **LanguagePlayModeTests** (8 tests) | P07 | The language switch in Settings (TWIN-483), chosen the way a person chooses it — open the dropdown, click the entry. The five locales stay in their order (`en`, `enmed`, `de`, `demed`, `demedlatin`: `ConfigData.languageID` is an index, so a reordering changes what every saved twin means) and the dropdown names them by position; a fresh app starts in English. Choosing each language switches the app and its labels, in Settings and on the main screen, by language *and* by register (`GROUPS` reads Groups / Folders / Gruppen / Akten). On the Settings, Main, Save and Edit screens every localized label shows its entry in every language — its own, or along the fallback chain (`demedlatin → demed → de → en`, `enmed → en`) when its own is missing or empty; the expected text is worked out by walking that chain by hand, so a key filled nowhere on it fails instead of matching "No translation found". Every entry of the runtime-built menus (Help, Menu, Part, Upload — `MenuManager` uses each entry's `text` as a key and shows the raw text when there is none) has an entry in every locale or its fallbacks, and `StringLocalizer`, which sets text from code, gives the same result as that chain for every key in every locale. The four lookups outside `StringLocalizer` (`RegionNames` and the `Localise` helpers of the two group-detail buttons and `PartsDescriptionProcess`) fall back too: since every table is filled for their keys, the test empties one register entry in memory and puts it back afterwards. The sign-in status, which is set from code rather than by a `LocalizeStringEvent`, follows a switch while on screen. The chosen language survives a restart: the config is saved, the scene unloaded, the locale put back to English, and the app started again on the same data. |
| **AppResetPlayModeTests** (2 tests) | P07 | The Reset button in Settings against the manual checklist (03 App reset, 05/01 step 4), TWIN-481. "Default" is recorded, not spelled out: the test resets once and reads the state as the reference, then changes all seven checklist items (creates a twin, opens LipEdema, paints a part, stores a view, turns and moves the twin, gives the Red marker a meaning, puts an image of its own behind a sticker slot), asserts that each change took, resets again and compares — `default.000` open, the twin list of a fresh app, the default pose (six numbers), no groups and no parts, only the default view, the default sticker images, and every saved text box at its default. The second test checks that a reset rewrites the sample twins from their shipped templates: a part and a view saved into LipEdema are gone when it is opened after the reset. |
| **AutoSavePlayModeTests** (2 tests) | P07 | The twin is on disk before the app is taken away (TWIN-467): sending the app to the background writes the painted part to the file — iOS does not run `OnApplicationQuit` when it reclaims a backgrounded app — and the periodic save holds off while the user is still painting, since a save between two strokes would split one annotation into two parts. Both look at the file, not at a reload, because every route back into a twin saves on the way in. |
| **BusyOverlayPlayModeTests** (2 tests) | P07 | While a twin loads (about two seconds of blocked main thread) the user is told so, in a localized message, and taps are swallowed so an impatient second tap does not start the switch again (TWIN-461); when the panel goes, the twin really is loaded. |
| **ThinkingOverlayPlayModeTests** (4 tests) | P07 | The animated logo while the app asks the language model (TWIN-475): it sits where the loading message goes, plays its frames there and back again, is counted so a series of questions does not blink between them, and ends even when the request fails — a leaked count would leave the logo on screen for the rest of the session. |
| **PaintIsolationPlayModeTests** (2 tests) | T00 | A test run must not read or write the user's own paintings. The data directory is redirected, but the painted body texture lives in PlayerPrefs, one store per application; a twin switch used to drop the test prefix from the save name. Checks that the prefix survives a switch and that a whole round leaves the real keys untouched. |

`EditUiPlaymodeTests.cs` (class `EditUiPlayModeTests`) is the chain **K01** and listed under
[Chains](#chains).

### Explicit — for looking at, not for the suite

These carry `[Explicit]`, so "Run All" skips them; start them by name. They assert nothing.

| Test | Category | What it produces |
|------|----------|------------------|
| **BusyOverlayLookTests**<br>`ShowMeTheBusyPanel` | P07 | `Temp/busy-overlay-before.png` and `Temp/busy-overlay.png` — the loading panel, and the screen without it so the dimming can be judged. |
| **ThinkingOverlayLookTests**<br>`ShowMeTheThinkingLogo` | P07 | `Temp/thinking-logo.png`. |
| **GroupDetailButtonsLookTests**<br>`ShowMeTheGroupDetailButtons` | P05 | `Temp/group-detail-buttons.png` — whether the three stacked buttons of the group detail panel fit. |
| **SwitchDurationTests**<br>`HowLongDoesATwinSwitchTake` | T00 | A log line with the duration of five twin switches — whether loading is still slow enough to need feedback on screen. |
| **UndoResidueDiagnosticTests**<br>`WhatIsLeftOnTheBodyAfterUndo` | P02 | A log of what is left on the body after an undo, and whether waiting longer changes it. Marked temporary. |

## `APICalls/` — tests that call the real OpenAI API

> Since TWIN-455 this folder also holds `OpenAIClientTests` and `DocumentMappingApiTests` (which
> used to sit at the root of `PlayMode/`) and `PartsDescriptionProcessTests` (which used to sit in
> `NoAPICalls/` and really called the model whenever a key was configured). Every test here guards
> itself with `Assert.Ignore` when there is no key, so the folder is about **cost**, not failure.

All need a valid key in `Assets/Tests/Helper/testsecrets.json`; without one they skip themselves
(`Assert.Ignore`), with an invalid one they fail with a `401`.

| Test | Category | What it checks |
|------|----------|----------------|
| **PartDescriptionProcessTests**<br>`DescribePart_SetsDescriptionFromRealScreenshot` | P05 | Paints one part on LipEdema, produces a real screenshot via `PartsScreenshotProcess` (the same order `VersionSequenceProcess` uses — `PartDescriptionProcess` only calls the AI once a screenshot exists on disk), then calls `PartDescriptionProcess.Handle` for that single part and waits for a real, non-error description. |
| **PartsDescriptionProcessTests**<br>`DescribeParts_SetsDescriptionFromRealScreenshot` | P05 | Paints a part, produces a real screenshot via `PartsScreenshotProcess`, then calls `PartsDescriptionProcess.Handle`, which works through every part that has a screenshot, and waits for a real description. |
| **VersionProcessTests**<br>`DescribeVersion_SetsPromptResultFromRealPart` | P05 | Sets a part's description directly — skipping a second real AI call — so `partManager.AllPartsDescribed()` is true, clears the Version-level `ItemPrompt.promptResult`, calls `VersionProcess.Handle`, and waits for a real, non-error prompt result. |
| **DocumentMappingApiTests** (2 tests) | P05 | Send an invented document to the LLM. The first checks the answer can be applied: every body region is one of the 98 keys, every tool is a tool of this app, every group is existing or proposed, a tool taken into use was free, and what concerns the patient as a whole comes back as the patient text. The second drives the same thing **through the app**, with the real two-page PDF `Assets/Tests/Helper/lipoedema-report-sample.pdf` (a fictional lipoedema report): Upload, pick, upload, call, proposal on the review screen. It also proves the app finds a key, that the PDF upload path works — a text file takes a different one — and that a report full of symmetrical findings yields at least one multi-region painting. |
| **OpenAIClientTests** (9 tests) | T00 | The `OpenAIClient` class directly — no scene, derives from `TestBase` rather than `PlayModeTestBase`: simple and structured requests, invalid-key handling, an empty-key constructor throw, parallel requests, model listing, file upload, the AI component's image/PDF input path, and the full call `PartDescriptionProcess` makes, with a fixture screenshot. |
| **VersionSequenceProcessTests**<br>`RunSequence_DescribesPartAndVersionFromRealScreenshot` | K05 | Covers the "VersionSequenceProcess" GameObject's `SequenceProcess`, which chains `PartsScreenshotProcess` → `PartsDescriptionProcess` → `VersionProcess`. Paints a part with no screenshot and no description yet, calls `sequenceProcess.Handle`, and waits (60 s, for two real AI calls in a row) for a non-error part description and version prompt result. |

## Chains

| Test | Category | What it checks |
|------|----------|----------------|
| **EditUiPlayModeTests**<br>`EditButton_EnablesEditMode` | K01 | Core editing round trip: open a twin, enter Edit mode, all tool buttons present, select a view, paint with a marker, return to Main, open the group detail page and find the painted part in its group. |
| **VersionSequenceProcessTests** | K05 | See `APICalls/` above — it needs a key. |

## `Assets/Tests/EditMode/` — unit tests, no scene, no app

EditMode on purpose. A PlayMode test that does **not** derive from `PlayModeTestBase` starts the
real app against the real data path — the sandboxing lives in that base class.

| Test | Category | What it checks |
|------|----------|----------------|
| **FileDataHandlerTests** (14 tests) | P01 | Saving, loading and deleting a twin on disk, each test in its own temp directory: the round trip with and without encryption, a twin that is not there, no profile id, the directory created on demand; the backup next to the file and the way back from it when the file is corrupt or empty — and `null` rather than endless recursion when both are; a damaged template stays in the template directory; delete removes the whole twin directory; a directory without a config is skipped; and that the file types handed to the picker are one per entry — a single comma-separated string greyed out every file on an iPad (TWIN-450, TWIN-472). Import and export are left to `ImportTwinPlayModeTests`. |
| **DataPersistenceManagerTests** (9 tests) | P01 | Which twin, and which version of it, the twin list shows: one entry per twin name, represented by the open version — even when another is newer — and by the newest one when none is open; the versions of one twin keyed by version; whether a profile id exists; and that deleting leaves the twin that is open alone (TWIN-451). |
| **PartHistoryTests** (13 tests) | P02 | The bookkeeping of part undo/redo on a bare `PartManager`: the last part goes, in painting order across groups; redo returns it to its old index with its group link; new paint or a stroke after undo starts a fresh part and ends the redo history; parts that arrive with the twin are not undoable, template parts are; a part deleted through the list or a deleted group leaves the history; loading drops it; an undone part is gone from the save data. |
| **PartManagerTests** (11 tests) | P03 | The bookkeeping over groups and parts on a bare `PartManager`: finding a part and the group holding it (by id and by reference), whether all parts are described, the current group, deleting a part, a part in no group and a group without its object, clearing everything, and the save/load round trip (TWIN-453). |
| **TwinAuthTests** (17 tests) | P06 | What the sign-in client puts on the wire, against a real HTTP server on loopback rather than a mock — the exact set of JSON keys, because the backend refuses extra ones. See `Assets/Code/Net/Auth/README.md`. |
| **TwinVersionsClientTests** (17 tests) | P06 | What the twin-version client puts on the wire, against a real HTTP server on loopback: listing (one twin, signed, the cursor followed to the end), uploading (multipart, the three form fields, an existing version as permanent rather than transient, an oversized archive told apart) and downloading (one id, byte for byte, a digest mismatch refused, a missing digest tolerated, an unknown version told apart from one whose archive is gone, storage outages as worth retrying). See `Assets/Code/Net/Twins/README.md`. |
| **TwinVersionRowTests** (9 tests) | P06 | Which rows can be ticked on the upload and on the download screen — one row component, opposite rules: only a version that is on one side only is an offer, the other states read as "the other side already has it", a failed transfer can be retried on either screen, a transfer in flight is locked, a dead box that is ticked is still not a selection (TWIN-463). |
| **ApiKeysTests** (11 tests) | T00 | Reading the OpenAI key from a file outside version control: the member `testsecrets.json` uses plus the other spellings, whitespace trimmed, and a missing, empty or broken file yielding nothing instead of throwing at startup; the key from `Resources/secrets.json`, which a build carries; the component's own value as the last resort, not the first choice; and that the list of searched places names the environment and the files (TWIN-468). |
| **JsonSchemaBuilderTests** (6 tests) | T00 | The JSON schema requested for structured outputs: nested objects and lists are described to the bottom, injected value lists become `enum`s (on the items for an array member), the strict-mode invariants hold recursively over a whole schema, the two responses already in use stay flat, and a self-referencing type fails instead of hanging. |
| **TestCategoriesGuardTests** (2 tests) | T00 | Both test assemblies are loaded, and every test that is not `[Explicit]` carries exactly one category from `TestCategories.cs`. |

## Running a subset from the menu

**Tools → Template PoC → …**:

| Menu entry | Runs |
|---|---|
| Run All PlayMode Tests | the whole PlayMode suite (the `[Explicit]` ones are skipped) |
| Run PlayMode Test | `ProgrammaticPaintingTests` |
| Run SaveTwin Baseline Test | `SaveTwinPlayModeTests` |
| Run Group Tests | `GroupDetailPlayModeTests`, `GroupPlayModeTests` (4) |
| Run Info Display Tests | `InfoDisplayPlayModeTests` (5) |
| Run Import Tests | `ImportTwinPlayModeTests` (10) |
| Run Sticker Tests | `StickerPlayModeTests` (10) |
| Run Undo Redo Tests | `UndoRedoPlayModeTests` (2) |
| Run Part History Tests | `PartHistoryTests` (EditMode) |
| Run Schema Tests | `JsonSchemaBuilderTests`, `ApiKeysTests` (EditMode) |
| Run Document Prompt Tests | `DocumentPromptPlayModeTests` (3, offline) |
| Run Document Apply Tests | `DocumentApplyPlayModeTests` (7, offline) |
| Run Upload Tests | `UploadPlayModeTests` (2, offline) |
| Run Document Mapping API Test | `DocumentMappingApiTests` (2, needs a key) — but see the note below |

**Known problem:** the last entry filters on `DocumentMappingApiTests.…` without a namespace. Since
TWIN-455 the class sits in `namespace APICalls`, so the entry is likely to match no test at all. Use
the Test Runner, or `unity cmd run_tests` with a category filter, until the runner is fixed.

Everything else — and any single process — is easier with a category filter:

```
unity cmd run_tests --mode PlayMode --filter_type category --filter P05_describe_and_report
```

## `TemplateLibraryTools/` — not tests

`TemplateLibraryGenerator` + `TemplateRegionTable` generate the body-region template library.
They are `[UnityTest]` only because painting needs play mode; all methods are marked
`[Explicit]`, so **"Run All" skips them**. Start them from **Tools → Template Library → Batch …**.
The output goes to `<project>/TemplateLibrary/` (data and one screenshot per region); the workflow
is described in the class comment of `TemplateLibraryGenerator.cs`.

## Notes for writing new tests

- **Give it a category.** Exactly one, from `Assets/Tests/Helper/TestCategories.cs`, on the class
  — otherwise `TestCategoriesGuardTests` fails. Pick the process from `PROCESS_LANDSCAPE.md`.
- **Pick the folder by cost.** Anything that can call the language model goes into `APICalls/`
  and guards itself with `Assert.Ignore` when there is no key. A test that needs no scene is a unit
  test and belongs in `EditMode/`.
- **Directories a test writes into are created by the helper that writes**, on demand, and are
  never deleted by a test. Creating one inside a single test makes every other test in the class
  depend on the order they happen to run in — `UploadPlayModeTests` did that, passed on any machine
  that had run it before, and failed on a fresh one until TWIN-447. Per-test scratch data belongs
  in `SetUp`, which already wipes and recreates its own directory.
- **Painting needs a framed body.** The paint position is the screen centre; a twin's saved
  camera may point somewhere else (LipEdema's shows the lower body, where the centre falls
  between the legs and hits nothing). Select a view first — `TwinPaintTestBase.BodyView`.
- **The Region button reacts only to its icon.** In the Edit bar, unlike Marker, Filler and the
  rest, only `Canvas/Edit UI/Bottom/Region/Icon` is wired to `InteractionController.EnableMode`;
  its text and backgrounds carry no listener, in the real app too. Click the icon
  (`RegionUiPlayModeTests.OpenRegionScreen`).
- **Texts and stickers paint on release.** Their hit-screens are `OnceOnRelease`, and
  `DragOnCanvas` never sends the release (`up = true`), so with it a text or sticker is only
  previewed and no part appears. Send down and up yourself (`TextUiPlayModeTests.StampText`).
- **A part's tool information is written when the part is closed** — by the next part, a save,
  or leaving Edit for Main, Shape or Move (`PartManager.StoreCurrentPartInformation`). Until
  then `typeTool`, `nameTool`, `colorTool` and `textTool` of the newest part are not filled in;
  leave to Main before reading them.
- **A new part starts on a tool change**, not on a group change (known bug), so give each part
  its own marker when you need parts in different groups.
- **The chosen language outlives the test.** `LocalizationSettings.SelectedLocale` is static and
  survives the scene change of the teardown, so a test that switches it puts English back in its
  own `TearDown` — otherwise the next test runs in German (`LanguagePlayModeTests`).
- **Starting the app a second time** on the same data: save the config
  (`DataPersistenceManager.instance.SaveConfig()`), load `EmptyScene`, clear
  `CwSerialization.HashToModel`/`ModelToHash`, then `yield return LoadAppScene()` and wait for Main
  and `WaitWhileLoading()` (`LanguagePlayModeTests.RestartApp`).
- **A reset does not save the open twin.** `DataPersistenceManager.ResetApp` switches to a throwaway
  profile id before it deletes anything, so changes made just before are simply dropped. To test
  what a reset does to a twin on disk, switch to another twin first; that switch saves the twin you
  leave (`AppResetPlayModeTests.Reset_RestoresTheSampleTwinsAsShipped`).
- **Twin names in tests stay at 11 characters or fewer.** `TwinNameValidator` rejects anything
  longer, and the only sign of that is a toast: the screen stays in Save mode.
- **Painting details and gotchas** (single-frame strokes, fill tools, replaying commands):
  `NoAPICalls/CwPaintingTestGuide.md`.
