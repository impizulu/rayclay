# Changelog

*One section per minor version, newest first, dated at its latest change.*

## [1.2] - 2026-12-13

### Behavior changes

- A blurred shadow fades across its box edge as CSS does: lighter right beside the box than before.
  - Was: the full shadow color up to the edge, then a fade over .blur px outside it.
  - Migrate: for a shadow as dark beside the box as before, raise its alpha or add spread.
- iOS: a C app built with rc_ios_app() exports no symbols, as on macOS; a C++ app keeps them.
  - Was: every iOS app exported each global it linked (ex00: 1,205 names).
  - Migrate: an app an XCTest bundle loads, or one linking MoltenVK statically: ENABLE_EXPORTS ON.
- .scratchArenaBytes is the frame arena's starting size: a frame that outgrows it grows it once.
  - Was: a fixed size; past it rcFormat returned "" all frame, every frame, warning once a process.
  - Migrate: none; the arena grows to at most 4 MiB, or the size set if that is larger.

- rcViewport().safe and .keyboard are whole layout units, rounded up (33.4 is 34)
  - Was: fractional layout units; the header said to pad by ceilf(vp.safe.top)
  - Migrate: pad by them as they are; a ceilf on them is now a no-op and may go
- rcChart centers its x axis title under the plot, and wraps it at the plot's width, not the chart's
  - Was: it centered on the chart's whole width, the y tick gutters included
  - Migrate: nothing to do; a title padded by hand to sit under the plot drops that padding
- rcTextInput's .clearButton x sits by the field's right edge under a finger, as under a mouse
  - Was: the x was centered in its 44 px box, 10 px further from the field's edge
  - Migrate: nothing to change in code; retake any phone screenshots you compare against

- An overfull row shrinks its children in proportion, as CSS does; a column's grow children first
  - Was: the largest child shrank first, down to its floor, before a smaller one gave anything
  - Migrate: put shrink-0 on a box that must keep its size (for a text, on a box around it)
- rcWebSocket refuses a bare value, or a list written in place, where its options begin
  - Was: rcWebSocket(url, list) worked; rcWebSocket(url, "chat") only warned on some compilers
  - Migrate: name the option, .protocols = list; write a list made in place after another option
- rcPlaySound refuses a bare third value such as 2, 0.5f or true
  - Was: a bare nonzero third value compiled in C and played the sound as .loop = true
  - Migrate: write .loop = true
- A PRIMARY or DANGER rcButton or rcBeginMenu label is black or white by its opaque class fill
  - Was: the label was white or black by the theme's primary or danger color, whatever the fill
  - Migrate: name a text color in .className to keep another label color
- RAYCLAY_IMPLEMENTATION or RAYCLAY_GLFW_IMPLEMENTATION after a first include compiles nothing
  - Was: the second include stopped the compile with an #error naming the mistake
  - Migrate: define it before the file's first include of rayclay.h, or the link fails

- An RC_NO_ knob defined as 0, OFF, FALSE or NO, in either case, stops the build and names the knob
  - Was: any value dropped the module, so -DRC_NO_NET=0 built an app without networking
  - Migrate: leave the knob undefined to keep a module; define it empty, 1 or ON to drop it
- RC_GFX_MSAA_SAMPLES other than 1, 2 or 4 stops the build with one error naming the knob
  - Was: 0, 3 and 8 compiled, and ON or an empty value failed without naming the knob
  - Migrate: set 1, 2 or 4; 4 is the default when the knob is not defined
- rcTextInput: a finger dragged sideways in the focused field scrolls its overflowing text
  - Was: the text stayed at the caret, and a sideways drag moved only a scroller around the field
  - Migrate: nothing; the caret stays where it was, and the next caret move or edit shows it
- netprofile/ built on its own takes -DRC_NETPROFILE_HEADER_DIR=<the directory of rayclay.h>
  - Was: it compiled the bridge source shipped beside it, with no -D
  - Migrate: pass that -D (relative to where cmake runs), or set it before add_subdirectory
- Linux, Android: the network profile refuses a build directory holding '#', naming it
  - Was: it built under Ninja (Unix Makefiles already failed)
  - Migrate: build from a path without '#', or -DRC_NO_NET=ON in an app that makes no request

### Added

- iOS: rc_ios_privacy_manifest(<target>) bundles a privacy manifest for the APIs RayClay calls.

- rcStrFind(text, needle, ignoreCase): where a needle starts in a C string, or -1, as indexOf
- RC_ZoomOptions.start: the zoom a window opens at, so its first frame lays out at a saved zoom
- rcModLabel names a modifier for a shortcut hint: Apple's key symbols on Apple systems, else words
- RC_TableColumn.headerClassName styles one column's header cell, so its hover lights that cell
- .scrollPt and .scrollPb keep rcScrollIntoView and rcScrollToRow clear of a container's edges
- The class words scroll-pt-* and scroll-pb-* set a scroll container's .scrollPt and .scrollPb
- Classes: pointer-coarse: applies a utility under a finger, as CSS's (pointer: coarse) does

### Changed

- WebSocket (web): a Close code no server may send (999, 0x0000) reads PROTOCOL, as natively.
- WebSocket (web): a connect to a port WebKit blocks reads NETWORK at once, not TIMEOUT after 30 s.
- WebSocket: a data frame whose length is not in its shortest form fails the socket on every OS.
- iOS: a text field's touch edit menu offers Paste, Cut, Copy and Select All, not only Select.
- A Clay transition's frame mid-animation now lays out like the same sizes declared outright.
- Examples: ex28's search stops once its result list is full; its warning counts the matches.

- Examples: ex05, ex20 and ex28 take their models' current colors; ex16's wide columns are centered.
- Examples: shortcut hints name keys with rcModLabel: symbols on Apple systems, words elsewhere.
- Examples: ex04, ex25, ex27 and ex28 keep a quiet scroll bar's thumb drawn while it is dragged.
- iOS: the first tap after a rest that changes nothing no longer redraws and presents the screen.
- macOS (Metal): a change of focus at rest no longer resizes the window's layer twice.
- Text: a label over half the text cache that changes every frame is measured once, not twice.
- Examples: ex15 sorts a folder with a stable merge sort: 4,000 rows no longer stall each change.
- Examples: ex21 draws its city-lights pictures in about half the CPU time, with the same pixels.
- Examples: ex21 shows a photo with no edit as rendered: Compare no longer reprocesses the picture.
- Examples: ex24 and ex28 stop a search's scan once the result list is full; the rows are the same.
- Examples: ex03's Cover Flow no longer draws stray bright dots under a cover's reflection.
- An app built with clang's -fsanitize=undefined no longer stops when its first OpenGL window opens.
- rcChart: hovering a bar or scatter chart with implicit x reads only the marks near the pointer.
- Layout: a burst of element ids no longer makes every later frame slower for good.
- JSON: a text that does not parse is refused faster when it starts with a long run of ASCII.
- WebSocket: a connection lost before the Close reply reads NETWORK, however late it is read.
- WebSocket: a server Close that arrives after the five-second wait reads 1006 TIMEOUT, not clean.
- WebSocket: a socket that opens after its connect bound reads TIMEOUT, however late it is read.
- WebSocket: a Close frame with a status of 0 fails the socket; padded control frames are refused.
- WebSocket (macOS 15.4+, iOS 18.4+): ending a socket the server left unanswered no longer crashes.

- A drag that moves a slider, a split or a layout lays out once per step, not twice.
- rcChart measures a tick or category label once while its fonts stand, not on every frame.
- A .className too long to cache (160 bytes or more) is parsed with fewer compares on each frame.
- Android and iPhone: choosing the status bar's icon color costs about half as much.
- Metal: the shader text compiles once at start and none at the first rounded clip.
- A long rcTextArea resizes with about half the work: plain ASCII rows wrap faster and are kept.
- Typing at the end of a long rcTextArea no longer reads every row above the caret.
- rcChart with a fixed y range and labeled or index x sizes itself without reading every point.
- A long nowrap line in a clipping box no longer writes the glyphs right of the clip.
- rcBox, rcRow, rcColumn and rcSpacer pass their options by address: smaller and faster app code.
- A mouse moving over scrolled content lays nothing out unless it nears the scroll bar.
- Linux: the first click or key after an app rests redraws nothing when nothing changed.

- The single header pastes each shared internal header once and is 2,154 lines shorter for it.
- The report for one rcEndComponent too many drops a clause Clay's own text already states.
- Linux: gcc builds drop GLFW's unused gamepad mapping names, 96 bytes of read-only data.
- Examples: ex03 asks a phone for dark status bar icons over its light metal toolbar.
- rayclay.h's license banner gives nine Wayland protocols one shared MIT text, each notice kept.

- Examples: one alignment and naming pass over 23 examples; rules are borders, ids are snake_case.
- Examples: ex27's search tests each generated title once per rebuild, not once per issue.
- rcRunFrame warns once when refused: called from a callback, or after one left by longjmp or throw.
- Examples: select-none sits once on the root of six apps; ex04, ex14, ex15 and ex21 layout fixes.
- Examples: ex03's Time column clears a phone's edge; ex02 centers Minesweeper on an upright phone.
- Examples: control labels stay out of a text selection in ex20, ex21, ex23 and ex24; ex02 fixes.
- Examples: ex24 asks for a frame only when its picture will change (5 s idle: 73 frames to 60).
- Examples: ex02's Display sheet fits a phone on its side, its buttons clear of the taskbar.
- Examples: ex22 draws a note's new backlink count in the frame of the edit that changes it.
- Examples: ex27's split toggle stays whole on a tablet; a rebuild walks only open issues' labels.
- Examples: ex21's sidebar theme row reads Light theme or Dark theme and fits a tablet.

- A repeat include of rayclay.h is skipped unread: the header ends at its include guard.
- macOS: a resting window keeps a picture up to its drawable's size; a refocus presents no frame.
- Examples: ex14's file picker takes a green accent, so it no longer reads as ex15.

- The SDL3 sources beside rayclay.h drop 213 files that no supported build reads (6.2 MB).
- macOS: the first frame is on screen about 12 ms sooner; the OS cursor is set after it, not before.
- Linux, Android: the network profile's bridge ships inside rayclay.h; netprofile/ has no .c or .h
- Linux, Android: rayclay.h holds the network bridge, which reads SSL_CERT_FILE and SSL_CERT_DIR

### Fixed

- rcChart: a readout row is its series' value at the hovered x; a gap or no datum there has no row.
- rcChart: an EDGE readout too wide for either side of the pointer keeps its 8 px margin.
- A slider or split drag draws 60 frames a second again, not about 50.
- Linux X11: a centered window opens with its frame, title bar included, centered in the work area.
- Layout: a flex-wrap-reverse row lines up by its top line's baseline, as CSS does.
- Layout: overfull content-between lines of a flex-wrap-reverse row start at its bottom, as in CSS.
- Too many .captureTouch boxes and too many .noDrag or .captureWheel boxes are each logged.

- A color transition between out-of-range colors no longer draws a NaN channel.
- Clay: a text past the word cache keeps its size when its measure callback measures another text.

- rcCombo: a list of 64 or more options keeps its selection and highlight in view past row 62.
- Linux, Android: media and sound waits no longer stretch when the wall clock is set back.
- macOS, iOS, Windows: a video whose picture stops or stalls no longer redraws at its frame rate.
- SDL3 host: a wake posted from another thread while the app quits no longer reaches a freed queue.
- Windows (GLFW): a multi-line copy no longer stays in memory as a CRLF copy until a window closes.
- Emoji: the 256 KiB raster buffer is freed with the last idle emoji page.
- Text: after a glyph-sheet flush, a new screen's text no longer draws partly blank 256 frames on.
- Scrollbar: under a finger, a press where an earlier thumb hold lifted no longer grabs the thumb.
- Linux: a window drawing its own title bar no longer draws a frame on every pointer move.
- A mouse wheel turned at a scroller's end draws one frame per notch, not one per display frame.
- A frame with an opacity group repeats the shown picture when it draws the same, as others do.
- rcScrollbar: a thumb hold in a closed window no longer carries into the next window opened.
- macOS: a save dialog over a file keeps it owner-only until written and never widens 0606 to 0666.
- GLFW: a mouse button held while the window loses focus no longer clicks where it is let go.
- rcAppWake also redraws the windows that can draw while the primary window is minimized.
- A window whose drag source died mid-drag gets hover and clicks back at the next button press.
- A click or a finger's long press in a closed window no longer carries into the next one opened.
- A layout call from inside a measure, transition, hover or log callback is refused, not a crash.
- A font unloaded from a raw Clay transition function is measured afresh on the next frame.

- rcScrollIntoView, rcScrollToRow and rcScrollTo beat .scrollOffset on a container's first frame.
- A zoom that does not divide the window size no longer stretches the frame and grays 1-px art.
- The inspector opened during an element's exit animation no longer logs a layout internal error.
- A press on a text field inside a select-none box ends a page selection, as it does in Chrome.
- The caret of an rcCombo and of a menu button sits centered in its box: it drew 0.67 px low.

- rcScrollTo from a window closed before its next frame no longer blocks or moves later requests.
- -DRC_NO_LIVE_RESIZE no longer warns on clang 23 about a variable that is set but never read.
- One rcEndComponent too many no longer freezes the app next frame: it is ignored and logged once.
- On macOS RayClay allocates nothing in a steady frame; reading a letter key cost 48 a frame.
- rcWindowControls and rcWindowControlButton compile in a file that defines RC_NO_UI_HELPERS.
- Examples: eleven apps with their own titlebar keep all three window buttons at any window width.
- Examples: ex11's charts write their axis and readout numbers with one decimal mark.
- Examples: ex02's smile and title-bar buttons are finger-size on a phone held upright.
- Examples: ex03 on a phone shows five songs and 44 px view toggles; its metal runs under a cutout.
- Examples: ex04's view chips are 44 px under a finger; its Errands label reads at 4.5:1.
- Examples: ex05's change figures (+18.1%) read at 4.5:1 in both themes.
- Examples: ex06's top bar reaches a phone's top edge; its password field has a clear button.
- Examples: ex10's fields, buttons and tint swatches are 44 px under a finger.
- Examples: ex12's theme button sits 24 px from both edges of its corner.
- Examples: ex13's category rows are 44 px under a finger.
- Examples: ex14's picker opens on its title on a phone, with Browse at its foot.
- Examples: ex15's corner holds a sidebar button; a narrowed window keeps the chosen view.
- Examples: ex16 hides the stories' scroll bar at rest; its mark no longer looks like Compose.
- Examples: ex20's, ex28's and ex29's top bars and ex24's side bars paint a phone's safe bands.
- Examples: ex21 no longer shows striped thumbnails after its catalog changes.
- Examples: ex22's Insert menu puts a block at the caret; its Settings scroll in a low window.
- Examples: ex23's order ticket scrolls in a low window and says 'Estimated price'.
- Examples: ex24 keeps its filter chips in a low window; ex25's tabs bring the chosen tab into view.
- Examples: ex26's Bars/Lines control and sort chips and ex28's tabs are 44 px under a finger.
- Examples: ex29's Back button clears a phone's side cutout.
- Examples: ex03 opens on a phone with the playing song's row first.
- A tooltip inside `rcUnzoomed()` keeps its element's on-screen size at every zoom.

## [1.1] - 2026-12-06

### Behavior changes

- rcScrollTo reaches an offset in content declared in the same frame, as element.scrollTo does
  - Was: the offset was cut to the range of the container's last layout
  - Migrate: nothing; a call repeated on later frames until it holds still works
- Android: mobile/android targets and compiles against API 36, which Google Play requires
  - Was: it targeted API 35, which Google Play no longer takes for new apps or updates
  - Migrate: a shell copied from an older RayClay raises both levels in app/build.gradle to 36
- rcChart: under a finger a POINT or CURSOR readout opens above its point and the finger, not below
  - Was: it hung below its point when the point was in the upper half of the plot
  - Migrate: nothing; .tooltipPlace = RC_CHART_TOOLTIP_PLACE_CORNER keeps the panel off the data
- rcSlider: under a coarse pointer its row is at least 44 px tall, as other controls' rows are
  - Was: its row stayed 22 px on a phone, so a finger had to land within 11 px of the groove
  - Migrate: nothing; a min-h-* in .className sets another least height, min-h-0 the old row
- rcSlider: a min-h-* in .className sizes the slider's row; h-* still sizes its drawn track
  - Was: a min-h-* stretched the drawn track past the row that takes the press
  - Migrate: write h-* for a taller drawn track

- A native rcFetch or rcWebSocket sends User-Agent RayClay/1.1 (MAJOR.MINOR) if the app names none
  - Was: "RayClay/" RC_VERSION, the patch number included
  - Migrate: for the full version, set .headerPairs {"User-Agent", "RayClay/" RC_VERSION}

### Added

- rcEd25519Verify checks an Ed25519 signature as crypto.subtle.verify does, on any thread.
- RC_ScrollInfo.userMoving is true while a finger, wheel, trackpad or scrollbar thumb scrolls it.
- rcPreferredTextScale: the user's text size (iOS Dynamic Type, Android font scale, desktop web).
- RC_APP_EVENT_TEXT_SCALE_CHANGED: rcPreferredTextScale's answer changed (phones and the web).
- Android: RCActivity.java tells RayClay of font size changes; copy the new file to hear them.
- The package carries CHANGELOG.md at its root: one section per minor version, newest first.
- rcInjectPointer, rcInjectKey and rcInjectText: a test clicks, drags and types with no OS tool.
- RC_APP_EVENT_AUDIO_OUTPUT_LOST: a phone's headphones went; its audible media already reads PAUSED.
- Android: RayClayMedia.java tells of headphones gone with nothing playing; copy the new file in.
- RC_Axis.ticksExact draws exactly .ticks ticks at equal steps on an axis pinned at both ends.
- RC_CHART_TOOLTIP_PLACE_EDGE: a readout at the pointer plus the gap that flips at the view's edge
- rcSlider: .thumbInset sets where the knob's center stops; RC_VAL(0) reaches the ends (a seek bar)
- rcChart: RC_ChartOptions.barRadius rounds each bar at its value end, as Chart.js's borderRadius.
- rcChart: RC_ChartOptions.gridColor colors the gridlines; the hover marks keep the theme color.
- `RC_ChartOptions.tooltipClassName`: the chart readout's own class, for its text and its panel.

### Changed

- rcCombo: icon-<n> in .className now sizes the chevron; a fit-width combo keeps room for it.
- Android: mobile/android moves the shell to an Android Gradle plugin that supports API 36.
- LICENSES.txt now states its section format, so an app can split it into one card per notice.
- The media profile's records no longer say a release ships the decoders rayclay.h carries.
- rayclay.h now marks each embedded library RayClay altered, as the zlib license asks.
- LICENSES.txt marks sokol, glad and stb as altered by RayClay and names each change.
- GLFW's list of RayClay's patches ships again, as third_parties/glfw/RAYCLAY-PATCHES.txt.
- macOS: a window with no text field focused no longer starts the AutoFill helper (about 11 MB).
- sokol's list of RayClay's patches ships, as third_parties/sokol/RAYCLAY-PATCHES.txt.
- The update check also refuses a non-canonical key and a small-order R, as WebCrypto does.
- LICENSES.txt: TweetNaCl now serves rcEd25519Verify as well as the update check.
- Android: the system's reported launch time is 6 to 12 ms longer; RayClay's frame shows no later
- rcChart: a finger off every bar now reads the nearest bar; a mouse keeps the on-bar rule.
- rcCombo: disabled, the placeholder and the chevron fade with the border.

- rayclay.h now carries libwebp's WebP decoder; a release ships 87 fewer loose files.
- libopus and libvpx ship as four generated C files; a release carries 280 fewer loose files.

- Packaging: one clear error when a unit defines both part selectors; no loose media header.
- A GIF frame smaller than its canvas is decoded on its own rectangle, not the whole canvas.

- A WebSocket send too large for its socket's send cap now logs the reason once.
- The SDL3 source shipped beside the header drops 510 files no RayClay build reads (6 MB smaller).
- GLFW ships inside rayclay.h, outside RayClay's API: no GLFW header ships.
- RAYCLAY_WINDOW_PLATFORM=x11 or =wayland in the environment picks the display server on Linux.
- The media profile's audio decoders now ship inside rayclay.h; seven loose files left the package.

- Layout: a clip that does not scroll skips the scroll lookups, up to 0.9% of a busy frame
- Layout: wrapped text asks for the width of a space once per font, not once per text
- Images: a large photo first drawn as a small thumbnail is reduced in about two thirds of the work
- Text fields: pasting long text copies plain ASCII runs without decoding each character
- Text: the first layout of CJK and Hangul text finds its line breaks in 40% fewer instructions
- Charts: with x and y pinned at both ends, a 180-point chart resolves in a seventh of the work
- SVG: loading an icon takes about a quarter of the instructions it did
- JSON: objects of four to eight members parse in up to 16% fewer instructions
- JSON: a root array of plain values parses in about 12% fewer instructions
- Text areas: a layout that keeps its text areas no longer re-enters them in the lookup table

- Docs: tooltips, fields and charts draw at font slot 0's size: list the body size first
- Examples: 16 apps polished for phones and first screens
- Sound: a steady stereo voice at the device's rate is mixed as one span, 2 to 7 times cheaper
- Text: rcStrCopy and a selection's copy decode only at the cut, not at every character
- Images: a photo stored upside down or mirrored loads with about half the peak memory
- Charts: hover on a series without x values finds its point by index, however long the data
- rcTimeParse reads a length of (size_t)-1 to the text's end, as rcJsonParse does

- Web: an idle page asks the browser for no animation frame; input, a resize or a deadline wakes it

- A .className built for each row with rcFormat is found by its bytes: a long list parses none twice
- Text, rounded boxes, icon strokes, chart fills and clips draw in 3 to 7% fewer instructions
- A frame with scroll containers or transitions skips the slots and channels it does not use
- rcJsonParse reads an array of records with more than 8 members in about 40% fewer instructions
- A closed rcCombo sized to its options measures them once, not every frame
- A focused rcTextInput with a long value lays out the glyphs in view, not the whole value
- A font's bytes are checked once, not again at every size and every re-bake
- macOS and Windows: a window being resized lays out each new size once, not twice
- macOS: a frame the Metal layer refused during a live resize is drawn at the next tick
- macOS and iOS: an app links with small Objective-C stubs where the linker has them
- Windows: the DirectInput and XInput libraries load at the first joystick call, not at start
- Windows: the first rounded clip no longer loads the HLSL compiler; its programs ship as bytecode
- Windows: the bundled window icon's 256 px image, which Windows never shows, is no longer decoded
- Linux: an app at rest holds about 148 KiB less memory
- Android: an app's libmain.so no longer exports RayClay's own symbols: about 330 KB smaller
- A layout that outgrows its memory takes a new block without copying the old one into it
- macOS: a change of focus that changes no pixel draws no new picture, at rest or at the opening
- rcFormat writes a format of plain text, %s, %c, %d, %i and %u itself: about 60% fewer instructions
- rcTextWidth remembers the widths of short texts until a font, a size or the density changes
- rcIconDrawFilledPolygon: an axis-aligned rectangle, a chart's bar, skips the general fill's tests

- RC_CLASS_CACHE_MAX is 128 (was 44): about 80 distinct .className strings a frame all stay cached
- RC_CLASS_KEY_MAX is 160 (was 96): a .className of up to 159 bytes is cached and does not warn
- The class caches take 65 KiB of zeroed memory a process, 48 KB more than before

- The media profile's CMake stops and names RC_MEDIAPROFILE_WEBP_SRC when the WebP bridge is missing
- The media profile's archive check names the header that lacks a decoder's names
- A shadow behind a translucent box is cut out of the box in about 20% fewer instructions
- Linux: an app opens 48 fewer files at its start; a mouse cursor shape is loaded when first shown
- GCC and Clang Release builds compile GLFW for size: the smallest Linux app is 36 KB smaller

- ex13's About row and ex28's About box show the MAJOR.MINOR version; ex15's sample names no patch
- The media profile's archive check names no RayClay script when it fails
- The media profile's anchor symbols are renamed: rebuild a media profile archive made before v1.1

### Removed

- RC_VERSION_COMMIT, which only held "": a use stops compiling, an #ifdef of it is false; delete it

### Fixed

- rcChart: on a touch screen the readout, its rule and dots now go when the finger lifts.
- Touch: a finger resting after a scroll or a caught fling no longer lights hover looks under it.
- rcScrollTo now lands on the frame that first declares its container.
- iOS: sounds obey the silent switch once a video pauses, ends or closes.
- iOS: a RayClay app behind another app now ends at SIGTERM, as it does in front.
- Windows: a focus change at rest that changes no pixel no longer takes back 8.8 MiB at 800x600.
- macOS (GLFW, Metal): a window opened under a still pointer reads it at once, drawing one picture.
- An rcScrollTo, rcScrollIntoView or rcScrollToRow made as a scroll container resizes now holds.
- Examples: on a phone on its side, ex27 shows its compact list and ex14's Open sheet more files.
- Examples: ex22's panes keep their own colors under a phone's status and navigation bars.
- Examples: ex02's Minesweeper spaces its finger-size flag button from the counters.
- Clang 23 with warnings as errors: two globals that were only written no longer stop the build.
- rcInjectText refuses bytes that are not UTF-8 (a lead byte past F4 typed a character).
- Android: an app's window keeps one buffer at launch, not two: 10.4 MiB less GPU memory (Pixel 8a)
- A run bounded by RAYCLAY_MAX_SECONDS or maxSeconds gives its memory back at rest, as any run does.
- Android: a touch after a rest that changes nothing presents no frame, so no window buffer is added

- Text areas compare their text byte for byte, so values that hash alike never mix layout or undo.
- A window keeps its transitions while it shows them; a reused one re-parses only classes using it.
- Examples: ex06's page and rail run under a phone's home indicator, their last items clear of it.
- Examples: ex02's Display sheet no longer leaves an icon sliver above it on a zoomed desk.
- Web: rcAppTime and every timed frame follow the page's monotonic clock, not the wall clock.
- Layout: a render command's bytes outside its fields are zero on Android too, not left stale.
- Scroll bars stay out of a phone's safe-area bands: the home indicator, status bar and sides.

- Layout: an aspect-ratio box that grows in a column keeps its ratio instead of being squashed.
- Linux: a Wayland-only build links and runs; a build with no display backend stops at configure.
- A class transition refused while 31 specs were in use now runs once the table has room again.
- A focused text field detects an app rewrite of its value by its bytes, not by a hash.
- A fit-width rcCombo whose list shrinks back under 32 KiB is remembered again.

- Web builds with -pthread: rcAppWake from a worker thread now wakes a resting page.
- A text field whose new value hashes like its old one is no longer drawn at old glyph positions.
- A fit-width rcCombo whose new option text hashes like the old now takes its new width.
- Apps with several windows no longer re-parse their class strings on every frame.

- Linux apps that play WebM no longer embed the folder they were built in
- A table with a visible scrollbar now hides low-priority columns after a window shrinks
- A window resized and then restored no longer keeps a stray scrollbar gap
- Examples: ex03's window is no shorter than 360 px, so its status bar never leaves the window
- Layout: an element animating out starts from its live sizes, so it no longer grows as it leaves
- Layout: a child with its own exit stays drawn while its leaving parent animates out
- Layout: a wrap-reverse row whose children all leave no longer jumps a leaver by a line

- A text field or disabled control inside a clickable box keeps its own cursor, as in a browser
- rcWebSocketSendText refuses a length its queue cannot take before it reads the text
- rcJsonParse refuses a length past its memory budget before it reads the text
- Web: a page built to exit its runtime exits after the app quits from a rest
- macOS (Metal): after a rest, the second of two quick frames is shown; the window kept the first
- Web: a page resting until a deadline over 24 days away no longer steps at every animation frame

- MinGW at -Wall -Wextra: rcFetch's rule check no longer draws -Wmaybe-uninitialized warnings
- The public CMake template compiles the media profile without a consumer's own warning level
- A web build tree builds a second time: the license notices step replaces its own file

- iOS: a file drop sent to a window RayClay did not make stays queued for that window's owner
