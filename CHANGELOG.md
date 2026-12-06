# Changelog

*One section per minor version, newest first, dated at its latest change.*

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
