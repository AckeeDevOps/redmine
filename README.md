# Ackee Redmine

`sameersbn/redmine` with Ackee changes: jemalloc, UTF-8 CSV export and the hook for the merge request links plugin.

## Release

1. Change `FROM` in `Dockerfile` in a pull request. The workflow builds and checks the image without a push.
2. After the merge, tag the merge commit `v<Redmine version>`, or `v<Redmine version>-N` for a rebuild of the same Redmine version.
3. The tag starts [Build image](.github/workflows/build.yml), which pushes `ackee/redmine:<tag>` to Docker Hub. The workflow fails if the Redmine version in the image does not match the tag.

To build a tag that already exists, run the workflow by hand with the `tag` input.

The workflow logs in to Docker Hub with the repository variable `DOCKERHUB_USERNAME` and the secret `DOCKERHUB_TOKEN`.
