# Contributions

**gareth10203** also contributed the macOS Logitech G29 WebHID report-size and
device-collection improvements integrated in release 53.8.24:

- [Pull request #3](https://github.com/johannruiz/Daytona-USA-Web-multiplayer-test/pull/3)
- Original commit: `48ca11d1e38fb2b40d92c210998dbd7224f1ab8d`, preserved in merge history.
- Supports the reported 16-byte G29 output descriptor while retaining native
  seven-byte commands. Physical G29/macOS confirmation remains pending.

The experimental WebHID force-feedback providers (HID PID, native T300,
Logitech G29 and T300 WebHID v2), HID diagnostics, direct drive-board force
helpers and wheel-detection improvements were contributed by **gareth10203**:

- [Pull request #2](https://github.com/johannruiz/Daytona-USA-Web-multiplayer-test/pull/2)
- Source commit: `77149347ec286154867896137f5eee15371a259b`

These contributions were adapted into the current runtime with explicit device
pairing, gameplay safety gates, serialized/cancellable tests and a revised UI.
In 53.8.62 the WebHID providers and HID diagnostics were retired in favour of
Arcade FFB Helper; the direct drive-board force helpers remain in the engine
bridge. These contributions were made under the BSD-3-Clause license and keep it;
since 1.0.1 the project's own work is under the Apache License 2.0 (LICENSE,
NOTICE). The upstream and third-party license notices remain in licenses/,
vendor/, fonts/ and THIRD_PARTY.md.

## G29 compatibility reference (53.8.42)

The G29 reset, alternating torque, centring, range and LED integration was
compared with [johannruiz/testg29](https://github.com/johannruiz/testg29)
(index.html blob `ef907195a3eb9ee35c1a031d77bb4ee9584d3032`), which references
[nondebug/g29-wheel-demo](https://github.com/nondebug/g29-wheel-demo).
The existing gareth10203 provider and macOS report-padding contributions above
are retained. Daytona keeps its own calibrated input mapping and original
arcade drive-board source; lab-only automatic gear/range changes are not enabled.
