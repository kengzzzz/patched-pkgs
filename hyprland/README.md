# hyprland

Hyprland 0.57.2 with thirty-one patches. Numbers carry over from earlier
releases. 0002 was dropped because 0.57.0 includes upstream PR
[#16572](https://github.com/hyprwm/Hyprland/pull/16572). 0015 was dropped
because 0.57.2 includes upstream PR
[#16740](https://github.com/hyprwm/Hyprland/pull/16740).

## 0001: keep scanout dmabuf feedback for subsurfaces

Based on Rick Littel's commit
[8edefed](https://github.com/Kuret/Hyprland/commit/8edefed837199c53f8652b991415d331ac571a04).

Hyprland sends the scanout tranche only to feedback objects of the fullscreen
surface. Wine renders into a subsurface. NVIDIA's Vulkan driver creates a new
feedback object on each swapchain rebuild. An output change sends the default
tranche to subsurfaces. In all three cases the client allocates buffers that
can't be scanned out.

The patch sends the tranche to every feedback object under the scanout window,
including new ones, and keeps it across table rebuilds. It does nothing unless
`render.direct_scanout` is on.

Drop it when upstream sends the scanout tranche to subsurfaces and to feedback
objects created during scanout.

## 0003: skip direct scanout for buffers KMS can't take

Some games on Wine Wayland present XB30 buffers in a layout KMS can't import.
Hyprland switched the output format to try scanout, failed, and switched back.
That was two modesets per frame and a black screen.

The patch skips scanout for buffers aquamarine has marked as unimportable, and
resets the format only when the attempt changed it.

Drop it when upstream checks the buffer before changing the output format in
`CMonitor::attemptDirectScanout`.

## 0004: send the scanout tranche to windows that map fullscreen

A window that is already fullscreen when it maps can have no solitary surface
yet. Hyprland then never sends it the scanout tranche, and the window stays
composited.

The patch uses the toplevel surface instead. With 0001, that reaches every
feedback object under it.

Drop it when upstream stops requiring the solitary surface before sending the
scanout tranche.

## 0005: start tearing from subsurface commits

Hyprland starts a torn frame only when a window's own surface commits. Wine
commits only its subsurface, so Wine Wayland windows never tear. This is
upstream issue [#16035](https://github.com/hyprwm/Hyprland/issues/16035).

The patch runs the same tearing check when the window's solitary subsurface
commits.

It also fixes a frozen picture. When a tearing window turned its tearing hint
off, or `general:allow_tearing` was turned off, Hyprland kept waiting for the
next torn frame. Nothing new was shown until an OSD or the pointer ended the
wait. The next frame now ends tearing.

Once, a layer surface stopped getting frame callbacks while a game was
tearing. It could not be reproduced.

Drop it when upstream fixes #16035 and `CMonitorFrameScheduler::onFrame` checks
that the window may still tear. If upstream fixes only #16035, keep the
`onFrame` change.

## 0006: keep HDR signaling for SDR fullscreen windows

On a monitor with `cm = "hdr"`, an SDR fullscreen window such as a browser
video made auto HDR send SDR metadata. Hyprland still composited in PQ, so
colors were wrong.

The patch keeps the configured HDR metadata for composited frames. Auto HDR
no longer changes the CM type of a monitor set to `hdr` or `hdredid`. An SDR
surface in direct scanout still turns HDR metadata off, and aquamarine 0005
then clears the property.

Drop it when upstream stops sending SDR metadata for composited frames on an
HDR monitor.

## 0007: wait for the flip after a torn direct scanout commit

Composited tearing waits for the page flip before the next commit. Direct
scanout did not. The next torn frame failed, Hyprland fell back to
compositing, and each switch was a modeset. The screen flickered and stayed at
the refresh rate.

The patch marks the monitor busy after a torn scanout commit and holds a torn
frame until a pending flip completes. It needs aquamarine 0001.

A torn commit reports its frame as shown before it returns, and that can let
the game's next frame in. The monitor is therefore marked busy before the
commit, in direct scanout and when composited. Otherwise that frame was lost.
0021 needs this.

Drop it when upstream holds torn commits until the previous flip completes and
marks the monitor busy before the commit.

## 0008: tag presentation feedback with its commit

The check in `CPresentationProtocol::tagQueued` is inverted, so no feedback is
tagged. Clients are told every frame waited for vblank, and a failed commit
keeps its feedback. The patch inverts the check.

Drop it when upstream fixes the check.

## 0009: show top layers mapped over a fullscreen window

A notification or OSD that maps over a fullscreen window should show above it.
Since 0.57.0 top layers no longer block the solitary state, so Hyprland
scanned out the window and hid the layer.

The patch lets a mapped top layer that is allowed above the window block
solitary again. It stops blocking as soon as it unmaps. A bar that was there
before the window went fullscreen is hidden and doesn't block. A top layer that
reserves space, such as a bar that starts during fullscreen, stays hidden too.

Drop it when upstream checks top layers in `CMonitor::isSolitaryBlocked`.

## 0010: accept tearing hints from subsurfaces

Hyprland applies a tearing hint only from a window's own surface. Wine sets it
on a subsurface, so its games could only tear through an `immediate` window
rule.

The patch applies a subsurface's hint to its root window, so each game follows
its own vsync setting.

Drop it when upstream applies tearing hints from subsurfaces.

## 0011: keep top layers over a floating fullscreen window on scrolling

On the scrolling layout, each recalculation with a floating fullscreen window
clears the flag 0009 needs on every layer. Mapping a layer triggers a
recalculation, so the OSD stayed hidden.

The patch stops the scrolling layout from hiding top layers again.

Drop it when upstream stops clearing layer flags on every recalculation.

## 0012: keep a fullscreen window's format while it is composited

When an OSD covered a scanned out window, Hyprland went back to its own format
and reallocated its swapchain. It switched again when the OSD faded. For
buffers in XB24 or AB24, the screen went black for 2 to 3 refreshes.

The patch keeps the window's format, and in HDR its metadata, while the window
stays fullscreen. It keeps only 8 bit, 10 bit and half float RGB. Hyprland
goes back to its own format when the window leaves fullscreen or closes,
another window goes fullscreen, a composited commit fails or a monitor rule
changes the mode, scale or bit depth.

A 10 bit monitor in HDR doesn't keep an 8 bit format, because 8 bit shows bands
in HDR. When HDR is turned on while an 8 bit window is scanned out, the first
or second composited frame goes back to 10 bit. An 8 bit window that is scanned
out in HDR still switches the format at every OSD.

It also fixes four bugs on the same path:

- The first composited frame after a format change was blank.
- A screenshot taken while the output used AB24 failed.
- A monitor rule applied during scanout was undone when scanout ended.
- When a window closed while the display was off and another one was scanned out
  next, the first window's format stayed on the desktop.

Drop it when upstream keeps the scanout format while a fullscreen window is
briefly composited.

## 0013: keep the configured HDR metadata for HDR fullscreen windows

On a monitor with `cm = "hdr"`, Hyprland sent a scanned out window's HDR
metadata and the monitor's metadata otherwise. Some displays blank for about a
second on each change. Browsers send fixed default values here anyway.

The patch keeps the monitor's metadata for PQ surfaces, in scanout too. A
client with real mastering data loses it. Auto HDR still passes surface
metadata through. Turning HDR off during scanout now turns metadata off at
once.

Drop it when upstream can keep the monitor's HDR metadata for fullscreen
windows.

## 0014: keep screenshots of HDR frames in SDR colors

In HDR, screenshots and screen shares read an SDR copy of each frame. Blurred
backgrounds and close animation snapshots went into it unconverted and came
out too dark. HDR surfaces used 80 nits as SDR white and came out too bright.

The patch converts FP16 textures back to SDR for the copy and maps an HDR
surface's reference white to SDR white. On HDR monitors without SDR changes,
the copy is drawn only while a capture or mirror runs.

It also fixes two upstream shader errors in the copy path. The inner glow
shader failed to compile. With `use_shader_blur_blend` and
`blur:proportional`, blurred windows weren't drawn.

Known limits:

- HDR content in a blurred background or snapshot comes out too bright.
- SDR saturation isn't undone for blur and snapshots.
- Borders in snapshots are a bit dark with `sdrbrightness` above 1.
- With `render:use_fp16 = 0`, only the HDR surface fix applies.

Drop it when upstream converts blurred backgrounds and HDR surfaces for the
SDR copy.

## 0016: process a surface's commit queue in one pass at a time

A commit listener can call `CSurfaceStateQueue::tryProcess` again while it is
running. The nested call applies and removes the same commit. Hyprland then
aborts, or drops a commit. A tearing game in direct scanout with a visible
cursor hit this.

The patch makes a nested call return at once. The outer pass still applies
whatever the nested call unlocked.

Commits with a `wp_commit_timer_v1` time had a similar problem. Releasing one
can show a torn frame, and that releases more commits from the same list while
Hyprland still goes through it. With a second commit that also waited for a
fence or a fifo barrier, Hyprland crashed. The patch takes the due commits off
the list first and then releases them.

Drop it when upstream guards `tryProcess` against nested calls and
`CCommitTimerResource::releaseDueStates` no longer releases commits while it
goes through its list.

## 0017: no new session lock while the lock program runs

With `misc:allow_session_lock_restore` on, any Wayland client could replace a
running lock and then unlock the session without a password.

The patch refuses a new lock while the current one exists. A lock program
restarted after a crash still takes over. A hung lock program must be killed
first.

This only matters with `allow_session_lock_restore` on, which is the default
with 0026. After the lock program dies, any program can still take the lock,
and a program running as the user can kill the lock program.

Drop it when upstream refuses a new session lock while the current lock's
program runs.

## 0018: blur a layer's fadeout the way the layer was blurred

A layer's fadeout snapshot followed the global `decoration:blur:xray`. The
mapped layer used live blur unless it had the `xray` rule. With global xray
on, a frosted panel turned into blurred wallpaper when it started to fade.

The patch gives the snapshot the layer's own blur choice. Each frame of the
fade then blurs the area of the layer and a border around it, which grows with
the blur size and passes. The snapshot is as large as the monitor, so without
the limit to the layer's area each frame would blur the whole monitor. Layers
with the `xray` rule use the cached blur and cost nothing extra.

While a layer with live blur fades, Hyprland also draws windows that other
windows cover. Popups that close on their own still blur the whole monitor, as
before.

Drop it when upstream keeps a layer's blur choice for its fadeout.

## 0019: a fading layer shows its blur before its content

A blurred layer faded its blur and its pixels together, so its text overlapped
the sharp windows behind it.

The patch fades in the blur during the first half and the pixels during the
second. Closing runs backwards. Layers without blur and windows fade as
before. Layer popups that close on their own still fade the old way.

Drop it when upstream fades a blurred layer's blur ahead of its pixels.

## 0020: show new outputs to sandboxed clients

Hyprland hides privileged globals from sandboxed (security-context) clients
but lets outputs through. It found outputs by looking them up in its output
list. A new output's global is announced before it is added to that list, so
the filter hid it. A sandboxed client never saw an output added after it
connected, such as a monitor that came back after a power cycle. An Xwayland
server behind a sandboxed socket was left with no monitors, and some X11
clients could no longer open windows.

The patch recognizes outputs by their interface.

Drop it when upstream shows sandboxed clients the outputs added after they
connect.

## 0021: end a fifo wait without the fifo object

A buffer sent through `wp_fifo_v1` can wait until the last one was shown.
Hyprland keeps that wait on the surface, but ends it only through the
surface's fifo object. Vulkan drivers replace the object with the swapchain.
When the last buffer was shown in between, the next one waited until something
else drew on that monitor. A panel that changed its size kept its old picture
for seconds. A buffer that already waited when the object went away was never
shown unless the client made a new object.

The patch ends the wait for every surface that had a fifo object, so the wait
lasts one frame as the protocol says.

This now includes torn frames, which Hyprland ignored. A game that turned vsync
off with several frames waiting froze until something else drew on that monitor.
This part needs 0007 and 0016.

Drop it when upstream's `CFifoProtocol::onMonitorPresent` no longer goes
through the fifo objects and no longer returns early while tearing.

## 0022: don't stretch a layer that waits for its larger buffer

When a layer asks for a larger size, Hyprland resizes its box at once and
stretched the old buffer over it until the client drew a larger one. The last
row of a panel was repeated over the new area for a frame or two.

The patch draws the smaller buffer at its own size and at the layer's anchor
until the larger one arrives. It does this only for a width or height the
client asked for. A layer that fills the space between two edges is stretched
as before, and a layer that gets smaller still squashes its old buffer.

Popups and pointer positions follow the new box at once. For a layer that
isn't anchored to the top left, they are off by the difference for that frame.
If the client sends one more buffer of the old size after it asked for the
larger one, that buffer jumps to the top left of the new box, as before.

Drop it when upstream draws a layer's buffer at its own size.

## 0023: keep windows from taking an exclusive layer's keyboard

A layer with exclusive keyboard focus, such as a password prompt, keeps the
keyboard from every window. Hyprland missed one case. When it looked again at
what is under the pointer, for example after an unlock, the window that was
focused last got the keyboard anyway. Keys meant for the prompt went to that
window.

The patch refuses that window like the others. Hyprland's own dialogs still
get the keyboard. After an unlock the layer has to ask for the keyboard again.
Until then no window gets the keys.

A menu could take the keyboard as well. Any program could open one beside the
layer without a click and without showing it, also from a sandbox, and read what
was typed into the prompt. A menu now gets the keyboard only when its program
already has it or got the last click or touch. Other menus open without the
keyboard. 0024 gives the keyboard back when the menu closes.

After a click in a program beside the prompt, that program can still take the
keyboard with a menu. A menu opened with a tablet pen has no keyboard.

Drop it when `CInputManager::mouseMoveUnified` checks
`m_exclusiveKeyboardLSes` before it calls `rawSurfaceFocus` for a window, and
upstream refuses popup grabs without a click beside an exclusive layer.

## 0024: give the keyboard back to an exclusive layer after a menu

A window's menu takes the keyboard while it is open, even beside a layer with
exclusive keyboard focus such as a password prompt. When the menu closed, the
keyboard stayed with the window. Keys meant for the prompt went to that window.

The patch gives the keyboard back to the layer when the menu closes. It waits
50 ms, because a menu bar closes one menu right before it opens the next. A key
pressed in that time goes to the layer. With several exclusive layers, the one
that had the keyboard gets it back. Without an exclusive layer nothing changes.

The same happens when an exclusive layer such as a launcher closes above another
one. The layer below got no keys until it asked for the keyboard again.

An on-demand layer under the pointer still gets the keyboard when the menu
closes, because Hyprland then refocuses what is under the pointer. If an app
needs more than 50 ms for its next menu, the exclusive layer has the keyboard in
between, and with 0023 that menu can open without it.

Drop it when `CSeatManager::setGrab` gives the keyboard back to an exclusive
layer when a grab ends, and `CLayerSurface::onUnmap` does so when a layer
closes.

## 0025: hide the desktop while a new lock takes over

When the lock program dies and a new one takes the lock, Hyprland drew the
desktop again until the new lock had drawn its first frame, for up to
`misc:lockdead_screen_delay`. A window that kept drawing was shown for a few
frames.

The patch remembers that the session was already locked. The desktop then stays
black until the new lock draws. A first lock on an unlocked session shows the
desktop until the lock draws, as before. `misc:session_lock_xray` still shows
the desktop.

Drop it when upstream hides the desktop while a new lock takes over a locked
session.

## 0026: let a new lock program take over a dead one by default

After a crash while locked, Hyprland starts in safe mode and stays locked. Safe
mode uses its own config, where `misc:allow_session_lock_restore` was off. The
lock program was refused, and nobody could unlock at the screen.

The patch changes the default to on. A config that sets the option keeps its
value. 0017 still refuses a new lock while the current one exists.

The cost is that any program of the user can take the lock after the lock
program dies, or after a crashed Hyprland comes back locked, and can then
unlock the session. Before, a config had to turn that on. Set the option to
`false` to get the old behavior, except in safe mode.

Drop it when upstream's safe mode accepts a new lock program.

## 0027: restart Xwayland when it dies

Hyprland starts a new Xwayland when the old one closes its window manager
socket. It kept its own copy of Xwayland's end of that socket, so it never saw
the close. After Xwayland died, `DISPLAY` still pointed at a socket that nobody
answered, and X11 programs waited forever. NVIDIA's Vulkan driver opens the X
display too, so Vulkan programs also hung.

The patch closes the copies after the fork, which is the upstream change. The
restart had never run before, so the patch also makes it safe. Windows unmap
before they are destroyed, the window manager socket is closed only once, and
an Xwayland that dies while it starts can't crash the cursor code. Window types
are read with the numbers of the new Xwayland, so X11 dialogs, utility windows
and splash screens still float after a restart.

A config reload that turned `xwayland:enabled` off with two or more X11 windows
open crashed Hyprland. The patch closes the windows before it removes the
window manager they use.

Upstream already closes the copies after the fork, but has none of the other
parts. When a release includes that change, remove only the two resets in
`CXWaylandServer::start` from the patch and keep the rest.

Drop it when upstream has the other parts too.

## 0028: accept late binds of a removed output

Hyprland destroyed the global of a removed output when the last program let go
of it. A program that had not read the removal yet and bound it then got a
fatal protocol error. A start without a monitor hit this every time, because
Hyprland adds the output `FALLBACK` after 2 seconds and removes it at once. The
session lock, the shell and Xwayland were killed.

The patch keeps the global for at least 5 seconds after its removal, as wlroots
does.

Drop it when upstream waits before it destroys the global of a removed output.

## 0029: turn the display on without a destroyed client buffer

In direct scanout the display shows the window's own buffer. When the window
closed while the display was off, Hyprland kept that destroyed buffer and tried
to turn the display on with it. KMS rejects such a buffer, so the display
stayed black. Turning it off and on again did not help.

The patch takes a buffer of Hyprland's own swapchain instead. It also stops
scanning out a window that destroyed the buffer it shows. That window is
composited until it sends a new one.

An older frame can show for one refresh when the display turns on.

Drop it when upstream's `CMonitorState::ensureBufferPresent` replaces a
destroyed buffer and `CMonitor::isDSBlocked` refuses one.

## 0030: keep a screen capture running when a fullscreen game pauses

Hyprland copies frames for a capture only when it composites, so a capture has
to stop direct scanout. When the game drew nothing for half a second, for
example while loading, Hyprland no longer counted the capture. The game went
back to scanout and the recording or screen share stood still until an OSD or a
workspace switch.

The patch stops scanout for every capture frame that is waiting. It is upstream
commit
[b1543e40](https://github.com/hyprwm/Hyprland/commit/b1543e40da9a0b702945fc23f9d1bcb8f6a184d9).

Drop it when a release includes that commit.

## 0031: capture a tearing game that draws nothing

While a window tears, Hyprland draws only when the window commits. A screenshot
of a game that was loading, paused or hung waited until the game drew again.

The patch draws one frame for the capture.

Drop it when upstream draws a frame for a new capture on a tearing monitor.

## 0032: keep other programs from posing as the X server

X11 programs try the abstract socket `@/tmp/.X11-unix/X0` before the socket
file. Hyprland uses only the file by default and left the abstract name free.
Any local program could take that name, also a sandboxed one with network
access, and X11 programs then connected to it.

The patch holds the name without answering on it, so X11 programs go on to the
file. It is upstream commit
[f51bba8c](https://github.com/hyprwm/Hyprland/commit/f51bba8c1faf657b288844c684bfb8a313c94f70).

Drop it when a release includes that commit.

## 0033: overlays that show on the monitor but in no capture

`no_screen_share` paints a black box over a layer in captures, at least 5 px
wide. Any overlay over a fullscreen game also stops tearing. A thin line
around the monitor that says "recording" therefore put a black frame in the
recording and made the game wait for vblank.

The patch treats a layer apart when it is on the overlay level, has the
`no_screen_share` rule, is one solid color and takes no input. Hyprland draws it
on the monitor after the copy for captures is taken, so captures show what is
under it. A fullscreen game under it can still tear. Direct scanout stays off
while such a layer is up, and the lock screen covers it.

deskshell draws such a line while it records.

Drop it when upstream can leave a layer out of captures without a black box,
or when nothing uses it any more.

## Diagnostics

Scripts in `diagnostics/` write their output next to themselves. Git ignores
it.

- `smoke/vm.sh` checks scanout, feedback, OSDs, outputs and session lock on
  stock and patched builds in a VM. Run it before installing. Never run it on
  the live session, because it takes the session lock.
- `smoke/live.sh` checks tearing, OSDs and GPU buffers on the running session.
  Run it after installing. The HDR patches 0006, 0013 and 0014 still need a
  manual check.
- `latency/` measures commit to flip time. Results are in
  `diagnostics/latency/RESULTS.md`.
- `record-scanout.py`, `record-overlay.py`, `capture-only.sh`,
  `capture-stalls.py` and `collect-game-threads.sh` log scanout state, layer
  state, screenshots, stalls and game threads.

`references/scanout-feedback-upstream.patch` is the original export of 0001.

## Build notes

- The build clones submodules.
- `hyprctl version` marks the tree as dirty.
- `ABI_PACKAGES` lists the hypr* libraries. Rebuild when one is updated.

## Rollback

Remove the patch from `patches/`, bump `PKGREL` and build again. For the
unpatched package, run `sudo pacman -S hyprland`. Log out and back in either
way.
