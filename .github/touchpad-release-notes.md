Unofficial build of chiaki-ng 1.10.1 with one added setting, for
https://github.com/chiaki-ng/chiaki-ng/issues/894: on PS5, merely resting a
finger on the DualSense touchpad registers as a touchpad click over Remote Play.

**Settings → Controller → "Touchpad Click Only"** (off by default — turn it on): touches are only sent while the
touchpad is physically clicked. Resting a finger does nothing; clicks still
carry their position (left/right half clicks work). Trade-off: swipes without
a click are not sent while it's on.

Restart the stream after changing it. Builds are unsigned (Windows SmartScreen /
macOS Gatekeeper will warn). Windows x64: portable zip or installer.
macOS: Apple Silicon (arm64) dmg.
