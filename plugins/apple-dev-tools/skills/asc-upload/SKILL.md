---
name: asc-upload
description: Upload signed iOS builds to App Store Connect with the asc CLI, resolve the target app and authentication profile, and check upload or processing status. Use for requests to upload an IPA or diagnose an App Store Connect build upload.
---

# Upload iOS builds with asc

## Identify the build and destination

- Use the `asc` executable on PATH. Check `asc version` and command-specific `--help` if flags differ. [Installation](https://asccli.sh/)
- Use the project's signed App Store distribution IPA. If only an Xcode archive or source is available and packaging is in scope, use the project's release workflow and export settings. Check the IPA's top-level app bundle ID, marketing version and build number against the intended release.
- Check the active authentication profile with `asc auth status`. Use `asc --profile "$ASC_RELEASE_PROFILE" ...` for an explicitly selected stored profile. Confirm the App Store Connect app record matches the bundle ID. Prefer its numeric app ID for the upload. Use existing credentials without printing private keys or tokens.
- If the request is to check status, prepare an IPA or show a command, keep those actions scoped to that request. Upload only the build the user authorized. Treat TestFlight distribution, review submission and public release as distinct actions that need to be in scope.

## Set up credentials if needed

Reuse a suitable profile when one is already configured. If credentials are missing, ask the account holder or admin to create a Team Key under **Users and Access → Integrations → App Store Connect API** with an upload-capable role. Copy the Issuer ID and Key ID, and download the `.p8` once. Store the file outside the repo with mode `0600`. [Apple API key setup](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/)

Point the following variables at the user's key and pick a profile name. For an Individual API Key, pass `--key-type individual` and omit `--issuer-id`.

```sh
asc auth login --name ios-release --issuer-id "$ASC_ISSUER_ID" \
  --key-id "$ASC_KEY_ID" --private-key "$ASC_KEY_PATH"
asc --profile ios-release auth status
asc --profile ios-release apps list --bundle-id "$BUNDLE_ID"
```

Use the selected profile for both the upload and subsequent checks. `asc` generates the authentication JWT automatically. For a direct REST API call that explicitly needs a JWT, use `asc auth token --name ios-release --confirm` in the user's local shell and capture the output without displaying it in chat or logs.

## Upload and verify

Set `APP_ID` to the verified App Store Connect ID and `IPA_PATH` to the signed IPA's path.

```sh
asc builds upload --app "$APP_ID" --ipa "$IPA_PATH" --wait
```

Record the build ID from the upload receipt and check it when needed:

```sh
asc builds info --build-id "$BUILD_ID"
```

If an upload times out or the receipt has no build ID, look up the exact version and build number before retrying. Use `asc builds uploads list --app "$APP_ID"` for delivery records when the build is still being processed or the file upload failed. The upload command's `--dry-run` can reserve upload operations in App Store Connect, so use local inspection for a check that must leave remote state untouched.

```sh
asc builds info --app "$APP_ID" --build-number "$BUILD_NUMBER" \
  --version "$APP_VERSION" --platform IOS
```

Report the app, version, build number, build ID if available and actual processing status. [asc upload documentation](https://asccli.sh/#features)
