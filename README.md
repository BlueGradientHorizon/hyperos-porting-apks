# hyperos-porting-apks

Stock APK assets used as fallbacks by the HyperOS marble porting scripts.

## Gboard

- File: `com.google.android.inputmethod.latin.apk`
- Package: `com.google.android.inputmethod.latin`
- Version: `18.8.4.1022711984-release-arm64-v8a` (versionCode `176125094`)
- Source: APKMirror bundle (base APK + splits, original Google signature)
- SHA-256: `5c644341e8b5e5b95ed4eea0f4b82f84fcd241d5992f07dfaaf7b86881c983c4`

The `.apk` file in this repository is the original `.apkm` bundle renamed only for
the porter's `GBOARD_APK` fallback download. The installer extracts `base.apk` and
the splits from it at build time.
