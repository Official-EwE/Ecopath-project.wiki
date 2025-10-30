The proces of creating nuget packages is automated in a Github action that triggers when you merge a PR to the master branch


# Packaging GitHub Action
Building, packaging, and pushing packages can be automated using GitHub Actions.
I’ve created two actions that can be called from any project:
[Eii.GithubActions Repository](https://github.com/Official-EwE/Eii.GithubActions) 


* ReleaseNuGetPackageNet48Net80
> Uses windows-latest to create multi-target .NET Framework 4.8 / .NET 8.0 packages.


* ReleaseNuGetPackageNet80
> Uses ubuntu-latest and can only build .NET 8.0 binaries.


Example of a multi-target package:

<img width="384" height="502" alt="image" src="https://github.com/user-attachments/assets/d055cb3f-ea1f-436c-abf0-561b5dcc7305" />

The code to invoke the GitHub Action is located in the source repo, typically in a file like release-nuget.yml

<img width="352" height="89" alt="image" src="https://github.com/user-attachments/assets/679d9e65-cb8e-4c15-b13e-16f1d25b3f36" />


Example release-nuget.yml:

<img width="555" height="165" alt="image" src="https://github.com/user-attachments/assets/eb729297-b06e-4468-8216-02282fcb8606" />


1. Trigger: push to master
1. runs-on: platform (e.g., windows-latest for multi-target)
1. Calls a generic GitHub Action


# Version Bumping
To bump a MINOR or MAJOR version, the GitHub Action uses the GitVersion component:
[GitVersion](https://gitversion.net/)
You can include the following commands in your commit message:



* `+semver: major` → increases MAJOR
* `+semver: minor` → increases MINOR
* `+semver: patch` → increases PATCH

# Build check GitHub Action
When a Pull Request is created, the branche is built to check for errors. When there are errors, the Pull Request cannot be merged.

To enable this gate, you must add a branche protection Rule.
* Open the repo
* click on 'Settings'
* click on 'Branches'
* the Branch name pattern must be 'master'
* (The 'Require a pull request before merging' will be checked to prevent merging to 'master' without a PR.)
* Place a check at 'Require status checks to pass before merging'
* Place a check at 'Require branches to be up to date before merging'
* In the 'Search for status checks...' type 'build' and click on the 'build' github action


<img width="600" alt="image" src="https://github.com/user-attachments/assets/b844c12f-3623-4a01-816a-74e79fe403c4" />


Now, when a PR is created, a build is performed to check for errors. If there are errors, you can't merge the build.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/92e2f80c-e868-4ee9-8f6e-0123db7ff2db" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/4582ff89-5f24-4220-abc5-3cf8812cb677" />


If you want to package the library, you can get the cached build artifacts.