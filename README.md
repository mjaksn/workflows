# workflows

Reusable GitHub Actions workflows shared by the repositories that publish a
container image: [nettail](https://github.com/mjaksn/nettail),
[readerboard](https://github.com/mjaksn/readerboard) and
[bravia-http-remote](https://github.com/mjaksn/bravia-http-remote).

Before this, each of the three carried its own copy of the same hundred and
forty lines of publishing plumbing, and the copies had begun to drift: one
repository's checkout was pinned two major versions behind the others,
because a pin bumped in three places is three pull requests rather than one.
The Dockerfiles stayed where they are, in the projects they package. Only the
plumbing moved.

## The two workflows

`publish-ghcr.yml` builds the image and pushes it to
`ghcr.io/<the calling repository>`, authenticating with the calling
workflow's own token. It takes `platforms` and `push`.

`mirror-dockerhub.yml` builds it again and pushes it to
`docker.io/<the calling repository>`, then puts the README on the Docker Hub
page as its overview. It needs `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`,
and that token needs write access rather than only push.

**They are two files on purpose.** A called workflow succeeds only when every
job inside it succeeds, so folding both registries into one would make a
Docker Hub outage hold up the GHCR image and the release page waiting behind
it. The registries are meant to fail independently. Two files is how that
survives being shared.

## Calling them

```yaml
  docker:
    name: build and push the image
    needs: [build]
    permissions:
      contents: read
      packages: write
    uses: mjaksn/workflows/.github/workflows/publish-ghcr.yml@<sha>

  docker-hub:
    name: mirror the image to Docker Hub
    needs: [build]
    uses: mjaksn/workflows/.github/workflows/mirror-dockerhub.yml@<sha>
    secrets: inherit
```

Pinned by commit, like every other third-party step in these repositories.
Dependabot's `github-actions` ecosystem updates a pinned reusable workflow
the same way it updates a pinned action, so the pin does not rot quietly.

The `github` context inside a called workflow is the caller's, so
`github.repository` names the project being released and the checkout takes
its tag. Neither file needs telling which project it is building.

## Keeping it honest

A shared file is a single point of failure for three release workflows, and
a release workflow is the hardest thing here to rehearse: you cannot try one
without publishing. So `publish-ghcr.yml` takes `push: false`, and each
calling repository runs it that way on every pull request, one platform and
nothing pushed, which is a minute of build that proves the path still works.

That rehearsal covers the GHCR half. The Docker Hub half needs credentials
and a registry to push to, so it is first exercised by the next release, the
same as before.

## Licence

MIT. See [LICENSE](LICENSE).
