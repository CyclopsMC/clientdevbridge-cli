# Changelog
All notable changes to this project will be documented in this file.

<a name="Unreleased"></a>
## Unreleased

### Changed
* **Minecraft 26.2 and 26.3 map to their own frozen branches, and 26.4 to `master-26`.** The mod's
  `master-26` moved on to 26.4, and the 26.2 and 26.3 lines now live on `master-26.2` and
  `master-26.3`. Which build a project gets was already right, because artifacts are named by
  Minecraft version rather than branch; what was wrong is what the CLI said about it: `doctor`
  reported a 26.3 project's build as coming from `master-26`, and the unsupported-version message
  listed `master-26` as 26.2.
* **`master-26` is listed as Minecraft 26.4.1.** The mod's trunk moved to the 26.4.1 point
  release. A 26.4.1 project already resolved to it, and its build is named by Minecraft version, so
  only the unsupported-version message changes. A project still on 26.4 keeps getting the last 26.4
  build.

<a name="v0.9.0"></a>
## [v0.9.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.8.0...v0.9.0) - 2026-09-20

### Added
* **`start --particles`.** `start` pins `particles:2` for determinism, and at minimal
  `ClientLevel.doAddParticle` drops anything not spawned with `force` — so a mod's own particle
  could not be screenshotted through the path a real spawn takes, only through
  `/particle <id> ... force`, which exercises the render path but skips the gate. The flag is the
  same escape hatch `--toasts` already provides for the other thing determinism suppresses.

### Fixed
* **`doctor` checks for the EGL libraries an SDL-era client needs.** Minecraft 26.3 replaced GLFW
  with SDL, but the GL preflight only looked at the Mesa DRI drivers — so a machine with
  `libgl1-mesa-dri` and no `libEGL.so.1` was told "Everything checks out", and the client then
  failed to create an OpenGL backend, failed to create a Vulkan one, and exited. Nothing in that
  failure points back at the environment. The check names the missing libraries and the packages
  to install, and only runs for versions that draw through SDL.
* **`start` no longer reports a crash loop as healthy progress.** Liveness was "has the log grown",
  and a client stuck in a crash loop rewrites the same stack trace for as long as it is given — so
  a fatal `BackendCreationException` in the log read as a build worth waiting for, and `start`
  spent its whole timeout before advising the caller to wait longer, with exit code 3 ("not ready
  yet"). It now requires the log's last line to actually advance, and fails with the exception the
  log already recorded rather than describing a death that has happened as one that has not.

<a name="v0.8.0"></a>
## [v0.8.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.7.1...v0.8.0) - 2026-09-18

### Added
* **A headless client can start on Minecraft 26.3.** 26.3 replaced GLFW with SDL and asks for an
  sRGB-capable framebuffer. Xvfb with Mesa's llvmpipe offers no such GLX config — not one of the
  320 it has — so SDL answered "Couldn't find matching GLX visual", every render backend failed in
  turn, and the client died before it opened a window. The same Mesa reaches sRGB through EGL, so
  a headless run now sets `SDL_VIDEO_FORCE_EGL`. Earlier Minecrafts never read it, so nothing else
  changes.

### Fixed
* **`doctor` no longer fails a project whose Minecraft has merely not been built yet.** Loom and
  ModDevGradle generate Minecraft locally rather than downloading it, so the first resolve after a
  version bump reports `net.minecraft:minecraft-merged-<hash>` FAILED *and creates it*, and the
  next one finds it. That was reported as an unresolvable dependency, with advice about
  credentials that could not have helped — it failed the fabric check on a bump to 26.3 with
  nothing wrong. When every unresolved module is a generated Minecraft, the resolve is simply
  repeated; only if it fails again is it a failure.

<a name="v0.7.1"></a>
## [v0.7.1](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.7.0...v0.7.1) - 2026-09-05

### Fixed
* **`doctor` no longer passes a project whose dependencies cannot resolve.** `gradle dependencies`
  marks an unresolvable module `FAILED` and still exits 0, and the check read only the exit status —
  so it reported "the project resolves its compile classpath" and the `start` after it died on
  `Username must not be null!`, which is the exact sequence the check was added to prevent. It now
  reads the annotations and names the modules that will not resolve.
* `break` reports only the drops the break caused, and `tooltip` says when a point has nothing it
  can read rather than claiming there is no tooltip (mod-side; needs a matching mod build).

<a name="v0.7.0"></a>
## [v0.7.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.6.0...v0.7.0) - 2026-09-05

### Added
* **Two clients at once, with nothing to configure.** `start` used to insist on port 25599 and
  refuse when it was taken, so a second checkout meant passing `--port` — and then remembering not
  to pass it to anything else, because every other command reads the port back out of
  `session.json`. It now takes the first free port from 25599 upwards and says so when that is not
  the default. `--jdwp-port` accepts no number, meaning the same thing; both docs named 5005, so
  two worktrees following them collided on a port whose failure is a JVM that will not start,
  minutes into a Gradle build.

  A port is claimed from the moment it is chosen rather than the moment it is bound, because the
  gap between the two is the whole Gradle build: two launches started inside that window both saw
  an idle port and both took it. A port named explicitly is still that port or an error.

### Fixed
* **A launch that timed out dumped every client's threads, not its own.** The thread dump taken
  before giving up matched every JVM on the machine carrying `-Dclientdevbridge.enabled=true`, so
  one agent's timeout buried every other agent's game log under a stack dump from a run that had
  nothing to do with it. It matches on this launch's own port now.

* **`stop` reports an orphaned client on the port that client was actually on**, rather than on
  whatever `--port` defaulted to. Invisible while every client was on 25599.

* **An X server started by a concurrent launch is no longer adopted and then killed.** Which Xvfb
  belongs to a launch was decided by which ones appeared while it was starting, and with two
  launches overlapping — a minute or two of Gradle each — that is both of them. Attribution is by
  process group now, falling back to the old answer where the group cannot be read: a leaked Xvfb
  holds its display lock and kills the next run that lands on it.

* **The client comes up the same size on a Retina Mac as it does headless.** `--width`/`--height`
  reach Minecraft as a window size, and a window size is in screen coordinates: on a display that
  scales windows — every Retina Mac, and Windows above 100% — there are more framebuffer pixels
  behind one of those than one. Everything past the launch counts in framebuffer pixels, so asking
  for 854x480 on such a display gave a client whose screenshots were 1708x960 and whose GUI space
  was 854x480 rather than 427x240: every documented coordinate landed somewhere else, and no golden
  image, region or snapshot position from a headless run meant the same thing locally. `start` now
  checks what the client actually came up with and resizes it to what was asked for, saying so when
  it does; the conversion itself is in the mod, so a mod build older than it gets a warning naming
  the version rather than a silent difference. Nothing is said, or sent, on an unscaled display.

* **`stop` restores your `options.txt`.** Pinning the determinism settings rewrites eighteen keys of
  the same file a hand-launched client reads — GUI scale, but also FOV, brightness, master volume and
  the frame cap — and nothing ever put them back, so running the client yourself afterwards left you
  in a client this tool had configured, with nothing pointing at why. The original is saved before
  the first change and restored once the client has exited (never before: Minecraft writes its
  options out as it quits). A client that crashed or was closed by hand is covered too — the next
  `stop` restores it, and `status` says the file is still pinned until then.

<a name="v0.6.0"></a>
## [v0.6.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.5.0...v0.6.0) - 2026-09-02

### Added
* `start --toasts` lets toast popups render. The mod suppresses them so a screenshot taken near a
  fading toast is still reproducible, which is the right default — but there was no way to turn them
  back on, so a mod whose feedback *is* a toast could not be looked at through this tool at all. An
  agent testing one had to patch the installed CLI to inject the property by hand. `start` now
  reports whether the running client has them enabled, alongside `eval`.

<a name="v0.5.0"></a>
## [v0.5.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.4.0...v0.5.0) - 2026-09-01

### Added
* `scroll` with no screen open changes the hotbar slot, as it does for a player. It used to be
  refused outright — "no screen is open, so there is nothing to deliver scrolling to" — which is the
  one situation where scrolling has an obvious meaning. `--at` is now optional. Scrolling and
  dragging *inside* a screen already worked, including the creative inventory's list and scrollbar;
  they are documented and covered by the end-to-end suite now.

<a name="v0.4.0"></a>
## [v0.4.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.3.0...v0.4.0) - 2026-08-31

### Added
* `entity [selector] [path]` reads an entity's NBT — `block --nbt` for things that are not blocks.
  Abilities, attributes and capability data live on the server entity, which the client's copy does
  not carry, so it goes through the same command source `/data get` uses. Pass a path: a player's
  full NBT is tens of kilobytes.
* `screenshot --mouse x,y` and `compare --mouse x,y` park the cursor before capturing. The cursor is
  the one piece of render state `options.txt` cannot pin, and every input command moves it — a GUI
  that points a player model at the pointer made two captures differ for reasons unrelated to what
  was being tested.
* Exit code `3`, "not ready yet", distinct from `2` "something failed".

### Fixed
* **`start` no longer calls a slow first build a failure.** On a machine with no toolchain cache the
  first boot takes 15–20 minutes; the 300 s default expired while the build was healthy and still
  progressing, and the message ("the client did not answer", "increase `--timeout`") described a
  death that had not happened. `start` now checks whether Gradle is alive and whether the log grew
  during the wait; if both, it says the build is still running, names the task, points at `status`
  and exits `3`. It also allows 25 minutes automatically when no NeoForm or Loom cache exists, which
  costs nothing when the client comes up sooner.
* `doctor` reports a cold cache as **warn**, not `ok`, and says what it implies: the first `start`
  will take 15–20 minutes. It was the best predictor of that wait, filed beside things that were
  genuinely fine.
* `inventory --json` and `snapshot --json` serialise item components through their registered codecs,
  the way `/data get` does. A mod's own data component rendered as `Object.toString` — a class name
  and an identity hash — so verifying that a mod changed an item meant falling back to
  `command "data get entity @p"` and grepping.
* **A timed-out `wait --expr` now says what the expression did** — how many times it ran, what it
  last answered, and that it was well-formed, since an expression that throws or answers a
  non-boolean fails immediately instead. It used to print the screen and the world state, which
  describe nothing an expression asked about, so a false expression, a throwing one and an unbound
  name were indistinguishable. Comparing `dev.prop` against a quoted string — false forever, because
  `dev.prop` answers the property's own typed value — is now named as the likely cause.
* The "matches N widgets" error suggested `--widget`, which `set-text` does not have; it takes the
  widget positionally. The hint no longer names a flag.

### Documentation
* The README says the `eval` language is **Groovy**. It never did, and its examples are valid in
  both Groovy and JavaScript, so nothing disambiguated them.
* Every `dev.*` helper's return type is documented, with the `dev.prop` comparison trap spelled out.
* The `set-text` examples are real output from a real screen. The old one used a label from the
  Integrated Dynamics aspect-settings screen that cannot resolve — the phrase is that window's
  title, and the box has no label — which sent readers hunting a bug that was not there. The
  mod-drawn case now points at the pixel fallback where it is described.
* `start` writing to the project's `.gitignore`, and `--no-gitignore`, are documented under Session
  state. The flag shipped in 0.3.0 and was mentioned nowhere.
* A warning that piping hides the exit code the README leans on as its contract.

<a name="v0.3.0"></a>
## [v0.3.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.2.0...v0.3.0) - 2026-08-31

### Added
* `hold <slot>` selects a hotbar slot. Everything that places, uses or mines acts on the selected
  slot, and `give` fills the first free one — so the second item given was already unreachable, and
  holding a specific item meant hoping slot 0 was empty. `key HOTBAR_1`…`HOTBAR_9` reach the same
  bindings by name; a bare `key 1` cannot, because a digit parses as a raw key code first.
* `start --no-gitignore`, for a checkout that must stay pristine. The entry is still written by
  default, since a committed session directory is the more common harm.
* `screenshot --region` echoes the rectangle it captured, in GUI space and in pixels. A GUI-space
  region comes back as a pixel-sized image, so the size alone could not distinguish a crop that
  landed on the widget from one that missed it by a GUI scale factor.
* `block --json` includes the block entity NBT the README already promised it did. `--no-nbt` opts
  back out; the plain text form stays terse.

### Fixed
* `use` reports a block entity NBT change. A wrench turning a side, a variable card being written, a
  tank filling — none of those touch the block id or the block state, so the whole class of
  interactions that actually matter used to read as "no visible change to the block, the hand or the
  screen".
* `doctor` resolves dependencies against the module carrying the client task rather than the root. A
  multiloader root is an empty aggregator with no `compileClasspath`, so the new check failed on
  every Cyclops mod — a false alarm on exactly the layout this tool is built for. A project that
  genuinely declares no compile classpath is now reported as nothing to resolve, not as a failure.
* `teleport` no longer reports a normal landing as "the player fell or was pushed on the way". A
  target that is not already resting on a surface is settled onto one, which is the command working;
  crying wolf on that buried the case that matters, so a horizontal displacement — the target was
  inside something — is now said separately from a vertical settle.
* `break` reports what the player picked up during the drop settle, not only what is still lying on
  the ground. A drop becomes collectable ten ticks after it spawns and the settle is ten ticks, so
  mining within arm's reach routinely ended with the item in hand and `break` saying "nothing
  dropped".
* `close-screen` says which screen is in focus afterwards. A mod screen's `onClose` can put its
  parent back up, and reading back "closed" there sends a caller looking for a bug in the click they
  just made.
* **The bridge now works on single-module mod projects.** `detectGradleTask` answered a bare
  `runClient`, the launcher stripped the task with a pattern needing a leading colon, and the
  injection target became the literal string `runClient` — a path no Gradle project has, so the init
  script's guard returned early for every project and nothing was injected at all. The client booted
  as a plain dev client and never answered, with nothing naming the cause. Most mod repositories are
  single-module; both e2e fixtures are multiloader, which is why nothing caught it.
* The mod's system properties are also passed in `JAVA_TOOL_OPTIONS`, so they reach the client even
  when the run task is not a `JavaExec` the init script can configure — NeoGradle 7's userdev task is
  not, and there the mod loaded, logged "present but inert", and the CLI showed only a timeout.
* A `start` timeout now says which of the two silent failures happened: the mod present but not
  enabled, or never on the classpath at all.
* `doctor` resolves the project's compile classpath instead of only pinging hosts. Reachability is
  not usability — GitHub Packages answers an HTTPS HEAD from anyone and then refuses to serve without
  credentials — so "Everything checks out" used to be followed by six and a half minutes of Gradle
  and `Username must not be null!`. `--no-dependencies` skips it.

<a name="v0.2.0"></a>
## [v0.2.0](https://github.com/CyclopsMC/clientdevbridge-cli/compare/v0.1.1...v0.2.0) - 2026-08-31

### Added
* `registry <blocks|items|namespaces> [namespace]`, listing what the loaded mods registered. The
  first question about an unfamiliar mod, and it previously needed unzipping the jar. `--filter` and
  `--limit` keep the answer small — one mod alone has 53 blocks and 90 items.
* `break <x> <y> <z>`, which mines a block the way a player does — holding attack until it gives
  way — and reports how many ticks it took and what dropped, with each drop's position, since a drop
  is thrown rather than placed and lands a block or two away.
* `walk-to <x> <z>`, for when the movement is the point rather than the destination. Doing it by
  hand meant resetting the pitch (walking forward while looking down walks into the ground) and then
  guessing a tick count.
* `hold-key` takes `ATTACK`, `USE`, `PICK` and `MOUSE_LEFT`/`MOUSE_RIGHT`/`MOUSE_MIDDLE`. Attack is
  bound to a mouse button, so holding it was impossible to express — and holding it is mining, as
  holding use is eating, drinking, drawing a bow and raising a shield.
* `use-item [--hand auto|main|off] [--wait-screen]`, and `open-gui` with no coordinates as the same
  thing. Every other use command took a block position, so a mod whose entry point is an item had no
  command at all. A right-click aimed at a block interacts with the block and never reaches the
  item, so the reply says what it was aimed at and warns when something took the click first.
* `slot-click <slot> [--type quick_move|pickup|swap|clone|throw|quick_craft|pickup_all]`, and
  `--shift` on `click`. A screen works out that a click was a shift-click from the real keyboard
  state, which synthetic input cannot reach, so the operation is named rather than inferred. The
  index is the one `snapshot --json` already reports; `--at` resolves a point to the slot under it.
* `batch <file|->`, running many commands over a single connection. Every command otherwise opens a
  socket, does one thing and closes it, which costs more than the work when a script issues fifty in
  a row. It stops at the first failure with its line number; `--continue-on-error` runs the rest and
  `--json` prints one result object per command.
* `set-text <widget> <value> [--commit enter|tab|none]`, replacing a text field's contents in one
  command instead of click, N backspaces, type, commit. The count comes from the snapshot rather
  than a guess, and the value is read back afterwards.
* `screenshot --diff <image.png> [--min-diff <pct>]`, the assertion `compare` cannot make: that
  something on screen *did* change. Exits non-zero when the two captures are too similar.
* `hotswap --restart-if-needed`, which restarts when a change cannot be redefined in place, with
  the options the running client was launched with. Whether an edit is swappable is a HotSpot rule,
  and a caller who wants their change live should not have to know it.
* `use`, a right-click with the held item, for everything that leaves no screen behind: placing a
  block or a cable part, tools, wrenching with `--sneak`.
* `--face` and `--at` on `use`, `open-gui` and `inspect-gui`, which say where on a block to aim.
  Multipart blocks — Integrated Dynamics' cables and anything else on CyclopsCore — decide what was
  clicked by casting a ray from the player's eye, so without a side there was no way to reach a
  part's GUI at all.
* `block` prints whatever a mod's `BlockExtractors` registration says distinguishes one instance of
  its block entity from another.

### Changed
* `--json` is compact unless stdout is a terminal. Indentation was 42% of every payload and carries
  no information; a person at a terminal is the one reader it helps, and `isTTY` is exactly that
  reader.
* `--json` omits empty container and inventory slots, reporting `slotCount` instead. A container is
  mostly empty and each empty slot cost about eighty bytes to say so: a chest screen holding one
  item went from 9,813 bytes to 792, a 92% cut, with the slot grid still derivable from the filled
  slots and the total. `--include-empty` restores every rectangle.
  **Look slots up by their `index` field, not by position in the array** — it is no longer dense.

### Fixed
* `eval` and `wait --expr` work on Minecraft 26. The init script pinned Groovy 4.0.22, which cannot
  read Java 25 class files, so both failed there with `Unsupported class file major version 69` —
  on every 26 client, for the whole life of those branches. Groovy 5.1.1 handles them, and is fine
  on 1.21 too.
* An in-world `click` no longer reports `screen: none` at the moment it opened one. The click queues
  a key binding that the game processes on the next tick, and the reply now waits for it.
* `inventory` and `snapshot` describe what a container item holds, instead of printing the component
  through a `toString` that is a class name and an identity hash.
* `teleport` no longer prints a position the player is about to leave. The mod now waits for them to
  land rather than merely arrive, and warns when nothing is holding them up.

<a name="v0.1.0"></a>
## [v0.1.0] - 2026-08-30

First release. Everything below arrived together, so the entries name the feature rather than the
commit that happened to carry it.

### Added
* [Session lifecycle](https://github.com/CyclopsMC/clientdevbridge-cli/commit/458d17823ea1ee2905a0ce1d34acf89a6096986e):
  `start`, `stop`, `status` and `restart`, with detached process groups, stale-session detection,
  and Xvfb started and reaped around the client.
* [Gradle init-script injection](https://github.com/CyclopsMC/clientdevbridge-cli/commit/458d17823ea1ee2905a0ce1d34acf89a6096986e),
  so a consumer repository needs no edits to be driven.
* [`screenshot`](https://github.com/CyclopsMC/clientdevbridge-cli/commit/458d17823ea1ee2905a0ce1d34acf89a6096986e),
  which writes a PNG and prints its path; it never emits base64 to stdout.
* [`logs`](https://github.com/CyclopsMC/clientdevbridge-cli/commit/458d17823ea1ee2905a0ce1d34acf89a6096986e):
  the in-game log, or `gradle.log` with `--gradle`.
* [`doctor`](https://github.com/CyclopsMC/clientdevbridge-cli/commit/458d17823ea1ee2905a0ce1d34acf89a6096986e),
  which checks Java, the Gradle wrapper, Xvfb, Mesa, the network allowlist, and whether a
  ClientDevBridge build exists for the project's Minecraft version.
* [Screen inspection and input](https://github.com/CyclopsMC/clientdevbridge-cli/commit/d8f5252618c256f0dbfe0181dba396f866cb5ff6):
  `snapshot`, `find`, `click`, `type`, `key`, `hold-key`, `mouse-move`, `scroll`, `drag`, `tooltip`,
  `open-gui`, `close-screen`, and the `inspect-gui` composite.
* [World and player control](https://github.com/CyclopsMC/clientdevbridge-cli/commit/d8f5252618c256f0dbfe0181dba396f866cb5ff6):
  `world-reset`, `world-load`, `world-leave`, `world-list`, `command`, `block`, `setblock`, `give`,
  `teleport`, `look`, `inventory`, `eval` and `wait`.
* [`resize` and `compare`](https://github.com/CyclopsMC/clientdevbridge-cli/commit/d8f5252618c256f0dbfe0181dba396f866cb5ff6),
  with golden images kept per renderer so software rasterisation and a real GPU can each be
  compared strictly.
* [`hotswap`](https://github.com/CyclopsMC/clientdevbridge-cli/commit/d8f5252618c256f0dbfe0181dba396f866cb5ff6),
  redefining changed classes in a running client over JDWP.
* [Compatibility tests](https://github.com/CyclopsMC/clientdevbridge-cli/commit/d8f5252618c256f0dbfe0181dba396f866cb5ff6)
  that replay recorded protocol transcripts from every supported mod branch, so a release is
  verified against all of them without booting Minecraft.
* [Minecraft 26 support](https://github.com/CyclopsMC/clientdevbridge-cli/commit/4d171c2f72d62a3e1c0cfc8034b9bc455b717e4a),
  including running Gradle on a JDK the project accepts rather than whatever `java` is on `PATH`.
* [Anonymous artifact resolution](https://github.com/CyclopsMC/clientdevbridge-cli/commit/b8e24514c62e9d3264265f9d340fb9d8f839954e):
  the mod is resolved from the static GitHub Pages Maven, so no credentials are needed to launch a
  client.
