The process for creating a GitHub release is automated via AppVeyor.

To trigger an AppVeyor build and the creating of a draft release in GitHub, simply apply a tag to the repo with the version number:

```
git tag <tag>
git push upstream <tag>
```

The `<tag>` value must only include the numeric portion of the semver version. The Visual Studio marketplace requires a three-part version containing only numbers (e.g. `1.0.1`).

The AppVeyor build will update the VSIX manifest with the value of the tag, will build the solution using the `Release|Any CPU` configuration and will upload the VSIX file as a draft release in GitHub. The draft release will not be visible to the public until it is published. However, an administrator of the repo can view and download the VSIX file for testing.