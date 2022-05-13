## Building with CI

Our CI configuration ([.gitlab-ci.yml](https://git.uwaterloo.ca/jf2peng/cs398/-/blob/master/.gitlab-ci.yml)) modifies the basic [Gradle.gitlab-ci.yml](https://gitlab.com/gitlab-org/gitlab/-/blob/master/lib/gitlab/ci/templates/Gradle.gitlab-ci.yml). For simplicity, we used a self-hosted Docker executor for running CI. General instructions for this can be found on https://docs.gitlab.com/runner/install/docker.html.

To debug locally inside a docker image with the Gradle project mounted, first pull the image, then run `docker run -v $(project_dir):/home/gradle -it gradle:alpine /bin/sh`, where `$(project_dir)` is the path to the Gradle project.

### Targeting Linux

Like building a regular installer with Jetpack Compose, the Gradle target is `package<Type>`, where `<Type>` is the package type (e.g., Msi, Deb, etc...). Although not fully tested, it appears that RPM packages can be built using the default Docker image, with slight modification. Without making changes, jpackage will fail, and the error log will contain the message: `Error: java.io.IOException: Cannot run program "objcopy": error=2, No such file or directory`. To fix this, install `binutils` as part of the `before_script` section of the CI config (found from https://github.com/docker-library/openjdk/issues/351#issue-484535504).

The Alpine image cannot build deb files, so instead we used the default Gradle image which uses Ubuntu. We then installed `fakeroot`, so that it can successfully create the package. We can do this by specifying the default `before_script` and `image` properties under `default`, and then overriding them in the `package-linux` job.

### Other Notes

We have configured the CI to only package on push to master, or when a tag is created. Additionally, the path to the artifact to save must be included, as shown in our `.gitlab-ci.yml`. For debugging the pipeline, it can be useful to include certain artifacts on failure. This is done by specifying `when: on_failure` under the `artifacts` property.

It appears that it is more complicated to create the packages for Windows, because `packageMsi` requires Windows based Docker images. This requires that the host running the containers is also running Windows. If this is a serious limitation, it is possible that Wine and WiX installed. For macOS, it may be possible to do based on https://stackoverflow.com/a/62736882/3130302.

## Installer Customization

All changes can be found in [application/build.gradle.kts](https://git.uwaterloo.ca/jf2peng/cs398/-/blob/master/application/build.gradle.kts).

### Icons

Jetpack Compose supports setting an icon for the installer, though the file must use the native icon file type for each platform. To do this, the `nativeDistributions` block can have sub-blocks for each platform. We put all our icons in our `main/resources` directory, so to get the path to them, we found the path to this directory, and then resolved the file for each platform relative to that directory.

Our original icon was a PNG file, but Windows requires an ICO file. We used GIMP to convert it, but most image editing software should support this. To create the ICNS files for macOS, we used https://www.aconvert.com/image/png-to-icns/. Some image editing software for Mac might also work.

### Windows Start Menu and Shortcuts

By default, the MSI for Windows will not create shortcuts or add the program to the start menu. As far as we can tell, the only way to find the program once it is installed is to navigate to the executable in `Program Files` and run it. This can be fixed by modifying some of the properties for the Windows block. Some of these undocumented properties are documented in https://github.com/JetBrains/compose-jb/blob/master/tutorials/Native_distributions_and_local_execution/README.md. All the properties can be found in the source file, [PlatformSettings.kt](https://github.com/JetBrains/compose-jb/blob/master/gradle-plugins/compose/src/main/kotlin/org/jetbrains/compose/desktop/application/dsl/PlatformSettings.kt).

In particular, to add the installer to the start menu, we set the `menuGroup` property, and we set `shortcut` to `true` to create a desktop shortcut. We did not do any extra configuration for macOS, since it was already searchable by default.

With both these changes, the application will appear as follows in the start menu after being installed on Windows:
![installed](https://github.com/JingfeiPeng/NoteDown/blob/master/installedImage.png?raw=true)