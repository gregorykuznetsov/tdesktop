# Telegram Focus (macOS)

Unofficial Telegram Desktop build that **blocks opening channels** — an anti-distraction client. Chats, groups, calls work normally.

> **Not affiliated with Telegram.** Telegram and the Telegram logo are trademarks of Telegram Messenger Inc. GPL-licensed source with a small functional patch.

## What changed

Two choke-point patches on top of upstream `telegramdesktop/tdesktop` (7.5.1 at the time of the first build) — every "open a chat" path converges on these:

1. `Telegram/SourceFiles/mainwidget.cpp` — `MainWidget::showHistory()`:
   ```cpp
   // FOCUS PATCH: block channels (anti-distraction)
   if (const auto focusPeer = session().data().peerLoaded(peerId)) {
       if (focusPeer->isChannel() && !focusPeer->isMegagroup()) {
           return;
       }
   }
   ```
2. `Telegram/SourceFiles/window/window_session_controller.cpp` — `SessionController::showPeerHistory()`:
   ```cpp
   // FOCUS PATCH: block channels (anti-distraction)
   if (!channel->isMegagroup()) {
       return;
   }
   ```

Also included (macOS build-environment fixes, needed when building without full Xcode):
- openal-soft: `-D ALSOFT_BACKEND_PORTAUDIO=OFF` (Homebrew PortAudio pulls a conflicting fmt).
- breakpad: skipped on macOS (needs full Xcode; only used for App Store builds).
- Qt configure: `-DQT_NO_XCODE_MIN_VERSION_CHECK=ON` (Qt checks xcodebuild, absent with CommandLineTools only).

Channels still appear in global search (by design), they just refuse to open.

## Building

```bash
git clone --depth 1 --recurse-submodules https://github.com/telegramdesktop/tdesktop.git
cd tdesktop/Telegram
# apply the patches (see the fork's patch commit)
./build/prepare/mac.sh silent
./configure.sh -GNinja -DCMAKE_BUILD_TYPE=Release -DTDESKTOP_API_ID=<ID> -DTDESKTOP_API_HASH=<HASH> -DDESKTOP_APP_DISABLE_SWIFT6=ON
cd ../out && cmake --build . --config Release --parallel
# → out/Telegram.app
```

Get your own `api_id` / `api_hash` at [my.telegram.org](https://my.telegram.org) → *API development tools*.

## License

Upstream code: GPL v3 (see upstream `LEGAL` / `LICENSE`). This patch carries the same license.
