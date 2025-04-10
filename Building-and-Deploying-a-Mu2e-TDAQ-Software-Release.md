# Building a new Release

1. Prepare a Mu2e software area with all TDAQ packages checked out: `mu2e-quick-spack-start.sh --develop --all-packages -w`
   * Make sure that you have repositories checked out read-write (`git remote set-url origin git@github.com:Mu2e/pkg.git`)
1. Determine tags to use for each package: https://semver.org
1. Tag each package with the release version, merge into `stable` branch: `vi CMakeLists.txt;git commit -am"Update package version";git checkout stable;git merge develop;git tag v4_01_00`
1. Edit the Spack package configuration file in the mu2e-spack repository. Add a `version(v4_01_00, commit="")` block, using the commit hash from `git show`
   * Make sure to commit and push the changes to mu2e-spack
1. Add a `when("@v4_01_00")` block to https://github.com/Mu2e/mu2e-spack/blob/main/packages/mu2e-tdaq-suite/package.py, with the appropriate tags for each TDAQ package (this can be used for tracking progress while tagging, as well)
1. Tag the https://github.com/Mu2e/spack repository at the currently-active commit with a bundle-version tag (e.g. "Mu2e-TDAQ-v4_01_00")
1. Tag the https://github.com/Mu2e/mu2e-spack repository with a bundle-version tag

# Updating Github Project

1. Set the "Target Version" for any completed Issues and PRs on this project https://github.com/orgs/Mu2e/projects/6 to "Next Release"
1. Go to the Project properties, change "Next Release" to the new version (e.g. "v4_01_00")
1. Create a new "Target Version" tag, called "Next Release", and move it to the top of the list
1. Duplicate the most recent "Release" view, rename to current release and edit the filter to show "target-version: v3_03_00" (corresponding to the new release, of course)

# Creating Release Notes

1. Create Github Releases for each tagged package, using the auto-generated release notes

# Deploying Release

1. If needed, [deploy driver upgrades to nodes](https://github.com/Mu2e/daq-operations/wiki#installing-dkms-for-kernel-modules)
1. At the test stand and DAQ room, update `/mu2e/spack_areas/update_releases.sh` for the bundle versions used
1. Run update_releases.sh. If building multiple dependency bundles, it is often a good idea to use the control variables ("doArtdaqBuild=1") to perform one build at a time