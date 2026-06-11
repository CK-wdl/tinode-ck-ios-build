# Build Tinode CK unsigned IPA without a local Mac

This repository includes a GitHub Actions workflow that builds an unsigned IPA on GitHub's hosted macOS runner.

## What this produces

- Artifact: `TinodeCK.ipa`
- Signing state: unsigned
- Install method: Sideloadly signs it locally with each employee's free Apple ID
- Validity after Sideloadly signing: 7 days

The workflow does not need Apple ID, certificates, provisioning profiles, or paid Apple Developer membership.

## Free build route

1. Create a GitHub account.
2. Create a public repository, for example `tinode-ios-build`.
3. Upload or push this source folder to that repository.
4. Open the repository on GitHub.
5. Go to Actions.
6. Run `Build unsigned Tinode CK IPA`.
7. Open the finished workflow run.
8. Download artifact `TinodeCK-unsigned-ipa`.
9. Extract `TinodeCK.ipa`.
10. Upload it to:

```text
D:\Tinode_Server\static\ios\files\TinodeCK.ipa
```

Public employee download URL after upload:

```text
https://mianfeidevpn2002.ccwu.cc/ios/files/TinodeCK.ipa
```

## Why public repository

GitHub Actions standard hosted runners are free for public repositories. Private repositories may consume included free minutes and can stop when quota is exhausted.

Do not put server passwords, Apple IDs, certificates, or provisioning profiles in this repository.

## If build fails

Most failures will come from CocoaPods dependency resolution or upstream iOS SDK changes. Re-run once first. If it still fails, open the failed step logs in GitHub Actions and inspect the first real compiler or `pod install` error.
