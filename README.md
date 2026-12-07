# QuietGPT iPhone build

This repository is the build and delivery home for the original **QuietGPT** iOS app.

- Application source: https://github.com/pdsdm/QuietGPT
- The workflow checks out the upstream source directly. It does not create a lookalike or a web/PWA rewrite.
- It builds the original app and keyboard extension, compiles llama.cpp, converts LFM3-1.7B to Core ML, and packages an unsigned iPhone IPA.
- The build runs on a GitHub-hosted macOS runner. No Mac is needed locally.

## Get the IPA

1. Open the **Actions** tab.
2. Open the latest **Build QuietGPT IPA** run.
3. Wait for all build steps to pass.
4. Download the **QuietGPT-unsigned-IPA** artifact and extract the IPA from the downloaded ZIP.
5. Sign the IPA with your signing service before installing it.

**Important:** this workflow produces an unsigned IPA. It is not directly installable until signed. It includes the original app code and bundled local model; first launch on iPhone may take time while Core ML compiles the model.

The upstream app is licensed under MIT. Its name and icon are not licensed for forks; this build retains the original app identity only to build the upstream app for personal use. Do not redistribute it as your own product.
