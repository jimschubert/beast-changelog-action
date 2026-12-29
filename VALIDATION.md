# Validating and releasing

## Validate changes

1. Run `go test ./...`, then create and push a branch:

   ```sh
   git checkout -b feature/validate-action
   git push -u origin feature/validate-action
   ```

   Wait for the `Build Go` workflow to pass. It runs on `feature/*` branches.

2. In GitHub, open **Actions > Ad Hoc Evaluation > Run workflow**. Select the
   branch you pushed, then fill in:

   - **repo**: the target repository, such as `jimschubert/changelog`.
   - **from** and **to**: the start and end refs in the target repository.
     Use tags with a known set of changes between them.
   - **local**: `false` to use the GitHub API, or `true` to use local Git history.
   - **actions_branch**: the branch you pushed, such as `feature/validate-action`.
   - **use_published_action**: leave unchecked to build and run the branch.

   The workflow needs the `GH_PAT` Actions secret with access to the target
   repository. It must also exist on the default branch before GitHub will
   allow manual runs.

   The workflow currently reads the Go version from the **target** repository's
   `go.mod`, rather than the action's. If the target has no `go.mod` or uses an
   unsuitable version, change `go-version-file` in the branch's
   `.github/workflows/adhoc.yml` to `beast-changelog-action/go.mod` and push
   before running the workflow. The default target currently has a `go.mod`.

3. Open the run and check **Find Previous Tag** and **Find Current Tag**.
   The workflow resolves the supplied refs to tags and excludes `*-rc*`, so
   check the logs for the range actually used.

4. Check **View Changelog** against the target repository. Look for the
   expected commits, groupings, exclusions, links, and formatting. The
   workflow appends to `.github/CHANGELOG.md` in the target checkout and prints
   it in the log; it does not commit or upload the file. If the target already
   has that file, the log includes its existing contents too.

   The workflow uses this repository's `.github/changelog.yml` or
   `.github/changelog-local.yml`, not the target's configuration. Run again
   with `local=true` if you also want to check local-history behavior.

5. To compare against the existing release, run the workflow again with
   **use_published_action** checked. This runs `@v1` and its Docker image,
   instead of the branch build. Use the same target, range, and local setting
   when comparing results.

The branch run tests the Go binary, not the action metadata or release Docker
image. The published-action run tests the existing release, not the new branch.

## Release

1. Merge the branch into `master` and wait for `Build Go` to pass. Update
   local `master`:

   ```sh
   git checkout master
   git pull origin master
   ```
2. Tag that commit and push the tag, replacing `vX.Y.Z` with the release version:

   ```sh
   git tag vX.Y.Z
   git push origin vX.Y.Z
   ```

   The tag triggers `Build Go`. Its shared GoReleaser workflow creates the
   GitHub release and publishes Docker Hub tags for the version, major version,
   and `latest`. Check the run, release notes, assets, and image tags. Docker
   publishing requires the configured Docker credentials.

   The Docker major tag moves during this step, before the Git major tag is
   updated. Since `action.yml` currently uses the `v1` image, existing action
   consumers can receive the new image at this point. The release workflow
   generates its notes using the published `@v1` action, not the branch build.

3. In **Actions > Publish Action Major Tag > Run workflow**, select `master`,
   set **target** to the new version tag, and select **v1** for
   **major_version**. This force-moves the Git `v1` tag. The workflow checks
   `action.yml` on the selected workflow branch, so make sure its image version
   also matches the release target.

   Moving a `v*` tag can trigger `Build Go` again. Check the resulting run and
   the release and image state.
4. Run Ad Hoc Evaluation once more with **use_published_action** checked and
   inspect the output to check the published action and image.
