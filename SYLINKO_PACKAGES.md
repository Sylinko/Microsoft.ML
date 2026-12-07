# Sylinko Tokenizers packages

Run **Release Sylinko NuGet Packages** on `main` to publish Tokenizers and
Data.O200kBase together. The shared `Sylinko/nuget-feed/version@v1` action generates
`999.YYYYMMDD.RUN_NUMBER-sylinko` from the original UTC run creation date and run
number. Reruns retain that identity; changed artifacts require a new run.

The tag trigger remains available, but the tag no longer determines the package
version. Both packages receive the same PackageVersion, including the data
package's dependency on Tokenizers. The build retains Version 7.0.0 and the
existing AssemblyVersion 1.0.0.0 independently of the package version.

The release action opens a feed PR. Merge it and wait for feed deployment before
pinning the generated prerelease version in consumers. Never overwrite a
published package version.
