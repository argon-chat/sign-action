# sign-action

A reusable GitHub Actions workflow that signs the Windows files of your release (Authenticode) with the Argon
code-signing certificate. It works only for repositories that Argon has enrolled.

## Usage

Build your files, upload them as an artifact, then call the workflow from a job in the same run.

```yaml
on:
  push:
    tags: ["v*"]

jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v6
      - run: ./build.ps1
      - uses: actions/upload-artifact@v7
        with:
          name: windows
          path: dist/

  sign:
    needs: build
    permissions:
      id-token: write
      contents: read
      attestations: write
    uses: argon-chat/sign-action/.github/workflows/sign.yml@v1
    with:
      artifact: windows

  release:
    needs: sign
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: ${{ needs.sign.outputs.artifact }}
```

The signed artifact has the same layout as the one you uploaded, with the matching files signed in place.

| Input | Default | Meaning |
| --- | --- | --- |
| `artifact` | required | Artifact that holds the files to sign. |
| `files` | `**/*.exe **/*.msi **/*.msix` | Space-separated glob patterns of the files to sign. |
| `signed-artifact` | `<artifact>-signed` | Name of the artifact with the signed files. |
| `timestamp-url` | `http://timestamp.digicert.com` | RFC 3161 timestamp service. |

## Rules

- Reference the workflow as `@v1`. Other refs are refused.
- Signing runs only for version tags (`v*`) on `push` or `release`, in public repositories, on GitHub-hosted runners.
- The service signs `.exe`, `.dll`, `.msi` and `.msix` files. DLLs are not in the default patterns: to sign them, set
  `files` to `**/*.exe **/*.dll`.
- File names must be unique within one call and limited to letters, digits, spaces and `. _ - + @ ( )`.
- One call signs at most 20 files, and a project at most 100 files a day. A run may call the workflow more than once.
- The first run, and every run after you edit the workflow file that calls `sign.yml`, waits up to an hour for Argon
  to approve that file. Later runs of an approved file sign straight away. To have a changed file approved ahead of
  a release, push a pre-release tag such as `v1.2.3-rc1` first.
- Each signed file gets a build provenance attestation. Check one with
  `gh attestation verify app.exe --repo OWNER/NAME`.
- For projects whose source changes are reviewed before signing, the signed files also get an attestation of that
  review (predicate type `https://prov-sign.argon.gl/attestations/source-review/v1`): the reviewed commit range, who
  approved it, and the reviewer's summary and findings. Check it with
  `gh attestation verify app.exe --repo OWNER/NAME --signer-workflow argon-chat/sign-action/.github/workflows/sign.yml --predicate-type https://prov-sign.argon.gl/attestations/source-review/v1`.

Your files are never uploaded to the signing service: it receives only their names and SHA-256 digests.
