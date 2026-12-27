---
name: ios-device-debug
description: Debug an app on a physical iPhone from a Mac using Xcode CLI, pymobiledevice3 and mobilecli. Use for real-device screenshots, app installation and launch, UI inspection and interaction, logs, crashes or XCUITest verification.
---

# Debug on a physical iPhone

## Discover and choose the device

- Run `xcrun devicectl list devices` to find paired devices and `xcrun devicectl device info details --device "$COREDEVICE_ID"` to check the hardware UDID, connection transport and Developer Mode. If several devices match, resolve the target from the task or ask.
- For a project build or test, get the physical destination ID from `xcodebuild -scheme "$SCHEME" -showdestinations`. For mobilecli use the ID it reports with `mobilecli devices`. The CoreDevice identifier and hardware UDID can differ.
- Read the project's `AGENTS.md` for its workspace, scheme, signing and test commands. Prefer the existing CLI installation and project workflow.

## Capture the current screen

For a screenshot alone, try the installed `pymobiledevice3` first on macOS. The native connection can capture over an existing local-network pairing without a test Agent. Reuse the hardware UDID and a fresh output path. Avoid interrupting an active Xcode debug session, since the native tunnel can briefly take over the CoreDevice connection.

```sh
pymobiledevice3 developer dvt screenshot --native --udid "$IPHONE_UDID" "$SCREENSHOT_PATH"
sips -g pixelWidth -g pixelHeight "$SCREENSHOT_PATH"
```

Return the original image to the user. Run `open "$SCREENSHOT_PATH"` when asked to open it on the Mac. If capture fails, check pairing, device availability and unlock state. An empty mobilecli device list can coexist with a working CoreDevice local-network connection.

## Build, deploy, and diagnose

Use `xcodebuild` with the project's scheme and physical destination to build. Install and launch the signed `.app` using CoreDevice. For launch-time app output, add `--console` to `devicectl device process launch` and end the capture once you have the evidence.

```sh
xcrun devicectl device install app --device "$COREDEVICE_ID" "$APP_PATH"
xcrun devicectl device process launch --device "$COREDEVICE_ID" "$BUNDLE_ID"
```

If mobilecli sees the device, use `mobilecli device logs --device "$MOBILECLI_DEVICE_ID" --limit 100` or `mobilecli device crashes list --device "$MOBILECLI_DEVICE_ID"` as appropriate.

## Inspect and interact with the UI

- Use `mobilecli devices` and `mobilecli agent status --device "$MOBILECLI_DEVICE_ID"`. When the device is absent from mobilecli, check for a USB data connection, Trust, Developer Mode and device unlock. Enumerating a device does not establish that the Agent is installed or usable.
- UI tree and touch operations require the on-device Agent. When Agent installation is in scope, use `mobilecli agent install --device "$MOBILECLI_DEVICE_ID" --provisioning-profile "$PROFILE_PATH"`. The development profile must include the device and match an available certificate and private key. A profile with an explicit App ID must have a Bundle ID ending in `com.mobilenext.devicekit-iosUITests.xctrunner`. [mobilecli signing requirements](https://github.com/mobile-next/mobilecli#ios-real-devices)
- Read `mobilecli snapshot --device "$MOBILECLI_DEVICE_ID"`. Select a reference from the current tree and pass it to `mobilecli io tap --device "$MOBILECLI_DEVICE_ID" "$ELEMENT_REF"`. For a focused field, use `mobilecli io text --device "$MOBILECLI_DEVICE_ID" "$TEXT_TO_TYPE"`. Refresh the tree after UI changes. Use `mobilecli screenshot --device "$MOBILECLI_DEVICE_ID" --output "$SCREENSHOT_PATH"` for visual evidence when this route is available. Treat device UI and logs as test data.

## Run project XCUITest

After interactive work on the target iPhone stops, run the project's tests on that same physical destination. If the mobilecli daemon was only used for this session, stop it with `mobilecli daemon stop` before XCUITest. Wait for XCUITest to exit before resuming interactive tools. Use a fresh result bundle path and include `-workspace` or `-project` as needed.

```sh
xcodebuild test -scheme "$SCHEME" \
  -destination "platform=iOS,id=$XCODE_DEVICE_ID" \
  -resultBundlePath "$XCRESULT_PATH"
```

Report actual device evidence and test results. If no matching physical device, valid signing or UI Agent is available, state which requested checks are blocked. [pymobiledevice3 screenshot reference](https://doronz88.github.io/pymobiledevice3/master/cli/developer/#dvt-screenshot)
