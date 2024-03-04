# Installing Anansi

## Third-Party Dependencies

Anansi has the following third-party dependencies. You **do not** need to download them manually. Unity's package manager should handle automatically installing all required dependencies. We list the dependencies here for transparency.

- [Ink-Unity-Integration](https://github.com/inkle/ink-unity-integration)
- [TDRS](https://github.com/ShiJbey/TDRS/)

## Install from a GitHub URL (Recommended)

These instructions cover adding this repository as a dependency within Unity's package manager. This is the recommended installation method because it facilitates dependency downloading when working on a game with collaborators.

1. Open your project in Unity
2. Open the package manager window by selecting `Window > Package Manager` in the top menu.
3. Click the `+` icon in the top left, and select `Add package from git URL...`.
4. Paste the following URL: `https://github.com/ShiJbey/Anansi.git?path=/Packages/com.shijbey.anansi#v1.0.0`
5. This will install version `v1.0.0` to your project. If you want a different version change `v1.0.0` to any [tagged version](https://github.com/ShiJbey/Anansi/tags) 
6. Wait, and you should see `Anansi` appear in the package manager window with a version matching your downloaded version.
7. Close the package manager window.

Alternatively, you could add the following line directly to the `dependedncies` section of the `Packages/manifest.json` file in your Unity project. The same rules apply for when you want to download a different version.

```text
"com.shijbey.anansi": "https://github.com/ShiJbey/Anansi.git?path=/Packages/com.shijbey.anansi#v1.0.0"
```

## Install from tarball

These instructions cover downloading a tarball release and installing it within Unity's package manager.

1. Find your desired release on the [Releases Page](https://github.com/ShiJbey/Anansi/Releases).
2. Download the `anasi_<VERSION>.tar.gz` from under the `Assets` dropdown (`<VERSION>` should correspond to your desired release version),
3. Open your project in Unity
4. Open the package manager window by selecting `Window > Package Manager` in the top menu.
5. Click the `+` icon in the top left, and select `Add package from tarball...`.
6. Locate and select the `tar.gz` file downloaded previously.
7. Wait, and you should see `Anansi` appear in the package manager window with a version matching your downloaded version.
8. Close the package manager window.

