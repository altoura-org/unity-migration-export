# Altoura Migration Export (UPM package)

Unity Editor tool that exports prefabs/scenes into `.altpkg.zip` exchange
packages for import from the Altoura vNext Dashboard.

## Developing and testing

The private development repository includes a self-contained Unity project
under `TestProject~`; it is intentionally excluded from public package
releases. Maintainers open that folder in Unity Hub with Unity 2022.3.67f2
and run **Altoura → Migration Tests → Create Test Fixture**.

## Installing into a content project

### Unity Package Manager UI (recommended)

1. In Unity, open **Window → Package Manager**.
2. Click **+** in the upper-left and select **Add package from git URL…**.
3. Install UnityGLTF first:

   ```text
   https://github.com/KhronosGroup/UnityGLTF.git#release/2.14.1
   ```

4. Repeat **Add package from git URL…** and install the exporter:

   ```text
   https://github.com/altoura-org/unity-migration-export.git#v0.3.0
   ```

5. Wait for Unity to compile. **Altoura → Migration Export** should then
   appear in the editor menu.

Both repositories are public, so installation does not require GitHub
authentication.

### Packages/manifest.json alternative

The Package Manager UI writes these entries into the consuming project's
`Packages/manifest.json`; they can also be added manually:

```json
"org.khronos.unitygltf": "https://github.com/KhronosGroup/UnityGLTF.git#release/2.14.1",
"com.altoura.migration-export": "https://github.com/altoura-org/unity-migration-export.git#v0.3.0"
```

`com.unity.timeline` is declared as a normal dependency and resolves
automatically.

## Publishing a public release

Development remains in the private Azure DevOps repository. Tagged releases
are mirrored to the public `altoura-org/unity-migration-export` GitHub repository
by `.azuredevops/release.yml`.

1. Configure an Azure Pipeline using `.azuredevops/release.yml`.
2. Add a secret pipeline variable named `GITHUB_TOKEN`. Use a fine-grained
   GitHub token with Contents read/write permission for only the public repo.
3. Update the version in `package.json`, commit, and verify `TestProject~`.
4. Create and push a matching tag, for example `v0.3.0`.

The pipeline excludes `TestProject~` and its own pipeline file from the public
release. The public repository contains only the installable package, contract,
validation tools, and documentation.

## Usage

1. Menu: **Altoura → Migration Export**
2. Assign a prefab or select a Hierarchy root.
3. Click **Export Package**.

Output ZIP contains:

- `manifest.json`
- `models/*.glb` — node `extras` carry `altouraStableId`, plus
  `altouraInitiallyActive: false` (inactive GameObjects) and
  `altouraRendererEnabled: false` (disabled Mesh/SkinnedMeshRenderers)
- `timelines/*.otio.json` — vNext-compatible OTIO, sampled at the source
  clip's own key times; position, rotation, and scale channels are omitted
  when they never change
- `timelines/*.unity.json` — lossless Unity Timeline capture (sidecar)
- `particles/*.json`
- `audio/*` (when referenced by timelines)

After export, validate with **Altoura → Validate GLB Stable IDs**.

Optional Draco compression requires Node.js on the machine (runs
`npx @gltf-transform/cli`). Note: the vNext asset processor re-exports GLBs
uncompressed, so Draco only reduces package transfer size.

## Docs

- [Unity to vNext 3D Migration SOP](Documentation~/unity-to-vnext-3d-migration-sop.md)
  — formal model and Timeline migration procedure, validation controls, and
  acceptance criteria
- [Unity to vNext migration specification](Documentation~/unity-vnext-migration-spec.md)
  — package format and technical contract
- [Asset migration walkthrough](Documentation~/asset-migration-walkthrough.md)
  — end-to-end team walkthrough

The vNext-side importer spec lives in the Altoura_vNext repo:
`Docs/altoura-package-importer-spec.md`.
