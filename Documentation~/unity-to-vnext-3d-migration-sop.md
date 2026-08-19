# Unity to Altoura vNext 3D Asset Migration

## Standard operating procedure

| Document control | Value |
|---|---|
| Status | Draft for review |
| Document version | 1.0 |
| Exporter release | Altoura Migration Export `v0.3.0` |
| Last updated | August 18, 2026 |
| Owner | Altoura Engineering |
| Review trigger | Each exporter release, or annually if no release occurs |

This procedure defines the controlled method for migrating a Unity 3D
hierarchy and its supported Unity Timelines into an Altoura vNext scene. It
covers installation, source preparation, export, package inspection,
Dashboard import, Scene Manager validation, acceptance, and migration records.

> **Required outcome:** A normal, editable vNext 3D scene whose hierarchy,
> object names, initial visibility, transforms, and supported Timeline behavior
> have been verified against the Unity source.

## Contents

1. [Scope](#1-scope)
2. [Roles and responsibilities](#2-roles-and-responsibilities)
3. [Prerequisites](#3-prerequisites)
4. [Install the Unity exporter](#4-install-the-unity-exporter)
5. [Prepare the Unity source](#5-prepare-the-unity-source)
6. [Export the migration package](#6-export-the-migration-package)
7. [Inspect and validate the package](#7-inspect-and-validate-the-package)
8. [Import the package in vNext](#8-import-the-package-in-vnext)
9. [Validate the imported 3D scene](#9-validate-the-imported-3d-scene)
10. [Acceptance criteria](#10-acceptance-criteria)
11. [Migration record](#11-migration-record)
12. [Known limitations and risk controls](#12-known-limitations-and-risk-controls)
13. [Troubleshooting](#13-troubleshooting)
14. [Package contract summary](#14-package-contract-summary)
15. [Technical references](#15-technical-references)

## 1. Scope

### Included

- One selected Unity prefab or scene hierarchy exported as a GLB model.
- Hierarchy and node names, including spaces, periods, and duplicate names.
- Stable object identifiers used to bind Timeline channels after import.
- Supported position, rotation, scale, and activation or visibility Timeline
  behavior.
- Initial hidden state for inactive GameObjects and disabled
  `MeshRenderer` or `SkinnedMeshRenderer` components.
- Dashboard package import and Scene Manager verification.

### Excluded

- Training or procedure logic, SCJSON, Creator workflows, publishing, and
  trainee playback.
- Audio ingestion, particle ingestion, and `.unity.json` sidecar ingestion.
  These files may be retained in the package but are not imported by the
  current vNext path.
- Round-trip export from vNext back to Unity or to an `.altpkg.zip` package.
- General Scene Manager authoring beyond validation of the migrated 3D
  content.

## 2. Roles and responsibilities

| Role | Responsibility |
|---|---|
| Migration operator | Prepare the Unity source, install the exporter, create and inspect the package, import it, and record the result. |
| 3D reviewer | Independently compare hierarchy, visibility, transforms, and Timelines with Unity and approve or reject the migration. |
| Platform administrator | Confirm the target organization, account permissions, and availability of the Dashboard import function. |
| Engineering owner | Investigate exporter or importer defects, unmatched channels, coordinate or rest-pose discrepancies, and unsupported content. |

## 3. Prerequisites

| Area | Requirement |
|---|---|
| Unity | Unity 2022.3 or later. The maintained test fixture uses Unity 2022.3.67f2. |
| Source content | A saved prefab or scene hierarchy containing all required 3D nodes and `PlayableDirector` components. |
| Project access | Permission to add Git packages through Unity Package Manager. |
| vNext access | An Altoura account with an organization selected and permission to create 3D scenes. |
| Local files | Write access to an export directory and enough space for the package and an extracted inspection copy. |
| Optional Draco | Node.js and `npx` are required only when Draco Compression is enabled. |

> **Stop condition:** Do not begin a production migration if the source
> hierarchy contains unsaved temporary objects. Their stable IDs may use a
> less durable Unity instance-ID fallback.

## 4. Install the Unity exporter

The required Git repositories are public; GitHub authentication is not
required for installation.

1. In Unity, open **Window > Package Manager**.
2. Select **+**, then **Add package from git URL**.
3. Install UnityGLTF and wait for package resolution to finish:

   ```text
   https://github.com/KhronosGroup/UnityGLTF.git#release/2.14.1
   ```

4. Repeat **Add package from git URL** and install Altoura Migration Export:

   ```text
   https://github.com/altoura-org/unity-migration-export.git#v0.3.0
   ```

5. Wait for Unity to compile.
6. Confirm that **Altoura > Migration Export** appears in the editor menu.

### `Packages/manifest.json` alternative

The same packages can be declared directly in the consuming project's
`Packages/manifest.json`:

```json
{
  "org.khronos.unitygltf": "https://github.com/KhronosGroup/UnityGLTF.git#release/2.14.1",
  "com.altoura.migration-export": "https://github.com/altoura-org/unity-migration-export.git#v0.3.0"
}
```

The exporter declares `com.unity.timeline` `1.7.7` as a normal package
dependency.

## 5. Prepare the Unity source

1. Open the source project in the supported Unity editor and allow compilation
   to complete.
2. Open the source scene or locate the prefab asset to be migrated.
3. Save the scene, prefab, and related assets.
4. Choose a single export root containing every required model node and
   `PlayableDirector`.
5. Review inactive GameObjects and disabled renderers. Record the objects
   expected to start hidden after import.
6. List the required Timelines and note their expected duration, key motions,
   activation events, and first-frame state.

> **Export-root rule:** The exporter creates one model GLB for one selected
> root. Timeline bindings must target objects beneath that root. A selected
> Hierarchy root takes precedence over a prefab assigned in the export window.

## 6. Export the migration package

1. Open **Altoura > Migration Export**.
2. Assign the source prefab, or select the source root in the Hierarchy.
3. Enable **Export All Timelines** for a complete migration.
4. For a controlled vertical slice, disable **Export All Timelines** and enter
   a case-insensitive substring in **Timeline Name Filter**.
5. Leave **Draco Compression** disabled for initial validation unless transfer
   size requires it and Node.js is available.
6. Confirm the output directory. The default is `<UnityProject>/Exports`.
7. Select **Export Package**, enter the package name, and wait for the success
   message.
8. Record the generated `<name>.altpkg.zip` filename and retain it as the
   migration hand-off artifact.

For a selected scene root, **Altoura > Export Selected To vNext Package**
exports every Timeline beneath the selection and prompts for the output path.
Use the full Migration Export window when a prefab or Timeline filter is
required.

### Export decision guidance

| Situation | Selection |
|---|---|
| Production migration | Export All Timelines |
| First technical proof | Filtered Timeline vertical slice |
| Node.js is unavailable | Draco Compression off |
| Transfer package is too large | Consider Draco, recognizing that vNext reprocesses and stores the GLB without Draco |

## 7. Inspect and validate the package

Extract a copy of the ZIP for inspection. Preserve the original ZIP unchanged
for import and audit records.

### Expected package structure

```text
<name>.altpkg.zip
  manifest.json
  models/<name>.glb
  timelines/<timeline>.otio.json
  timelines/<timeline>.unity.json
  particles/*.json        (optional; not currently imported)
  audio/*                 (optional; not currently imported)
  textures/*              (optional)
```

### Required validation

1. Extract `models/<name>.glb` from the package.
2. Run **Altoura > Validate GLB Stable IDs** and select the extracted GLB.
3. Confirm that validation passes and nodes with `altouraStableId` are
   reported.
4. Open `manifest.json` and confirm the source name, Unity version, model path,
   root stable ID, and expected `.otio.json` Timeline entries.
5. For a filtered export, confirm that the intended Timeline is present and
   unrelated Timelines are absent.
6. Confirm that every file referenced by `manifest.json` exists at its declared
   path inside the package.

> **Mandatory gate:** Do not import the package if GLB stable-ID validation
> fails. Timeline channels bind to model nodes through these IDs.

### GLB metadata used during validation

| Node extras field | Meaning |
|---|---|
| `altouraStableId` | Binding anchor shared by the GLB node and Timeline channels. |
| `altouraInitiallyActive: false` | The Unity GameObject was inactive and should load hidden. |
| `altouraRendererEnabled: false` | The mesh renderer was disabled and should load hidden. |

## 8. Import the package in vNext

> **Supported entry point:** Import from the Dashboard **3D Scenes** page.
> There is no supported package-import command in Scene Manager's File tab.

1. Sign in to the Altoura Dashboard.
2. Select the organization that will own the imported scene.
3. Open the **3D Scenes** page.
4. Open the **Create 3D Scene** dropdown and select
   **Import Altoura Package**.
5. Browse to the original `.altpkg.zip` file and select **Import**.
6. Keep the page open while the package is unpacked, processed, uploaded,
   assembled, and saved.
7. Review and record the imported model count, Timeline count, hidden-object
   count, skipped audio-channel count, and unmatched-channel count.
8. Open the created scene in Scene Manager.

> **Failure criterion:** An unmatched-channel count greater than zero is a
> failed migration validation until the affected binding is identified and
> corrected.

During import, vNext:

- Validates and unpacks the package.
- Processes and uploads each GLB to the asset catalog.
- Creates a new stable instance ID for each placed model.
- Remaps OTIO Timeline channels from the Unity root stable ID to the new
  instance ID while preserving child stable IDs.
- Converts initial-visibility metadata into scene node overrides.
- Merges supported Timelines into the scene and saves it to the selected
  organization.

## 9. Validate the imported 3D scene

### Model and hierarchy

1. Confirm that the expected model appears in the viewport.
2. Inspect the Hierarchy and confirm that root and child nodes are present.
3. Verify representative names containing spaces or periods and verify that
   duplicate node names remain distinct.
4. Confirm that GameObjects inactive in Unity start hidden.
5. Confirm that objects with disabled `MeshRenderer` or
   `SkinnedMeshRenderer` components start hidden.
6. Compare representative high-value objects with Unity for local position,
   rotation, and scale.
7. Do not delete hidden nodes; imported Timeline visibility tracks may
   reference them.

### Timelines

For each required imported Timeline:

1. Confirm that it appears in the Timeline panel.
2. Scrub from start to end while observing the bound objects.
3. Play at normal speed and compare transform animation, visibility changes,
   duration, and sequencing with Unity.
4. Inspect the first frame. An unexpected jump at playback start can indicate
   disagreement between the GLB rest pose and the first OTIO keyframe.
5. Save the scene, refresh it, and replay representative Timelines to confirm
   persistence.

### Coordinate and binding expectations

| Item | Expected behavior |
|---|---|
| Position | Unity `(x, y, z)` is converted to glTF/three.js `(-x, y, z)`. |
| Rotation | Unity quaternion `(x, y, z, w)` is converted to `(x, -y, -z, w)`. |
| Scale | Scale is unchanged. |
| Binding | Each Timeline channel targets the imported asset instance and intended child node stable ID. |
| Visibility | Activation uses step behavior; initially hidden objects remain present for later Timeline control. |

## 10. Acceptance criteria

The migration may be accepted only when every criterion is satisfied or an
authorized exception is documented.

| Control | Pass condition |
|---|---|
| Export | Unity export completed without errors. |
| Package | `manifest.json`, the expected GLB, and all required OTIO Timeline files are present. |
| Stable IDs | GLB stable-ID validation passed. |
| Import counts | Dashboard reported the expected model and Timeline counts. |
| Bindings | Dashboard reported zero unmatched Timeline channels. |
| Hierarchy | Imported hierarchy and representative node names match Unity. |
| Visibility | Initial active and renderer visibility match Unity. |
| Transforms | Representative positions, rotations, and scales match within the agreed visual tolerance. |
| Timeline fidelity | Transform and visibility tracks control the correct objects with the expected timing and no unexplained first-frame jump. |
| Persistence | The scene and Timelines remain correct after save and refresh. |
| Records | The migration record is complete and independently reviewed. |

## 11. Migration record

Store one completed record with the source project and accepted vNext scene.
At minimum, record:

- Source Unity project or repository.
- Unity editor version.
- Source prefab or scene and export root.
- Exporter package version.
- Package filename and checksum.
- Export date and operator.
- Target organization.
- Created scene name and ID or URL.
- Model, Timeline, hidden-object, and unmatched-channel counts.
- Validation result and reviewer.
- Exceptions, defects, or follow-up ticket.

## 12. Known limitations and risk controls

| Limitation or risk | Required control |
|---|---|
| Draco is removed during vNext GLB processing. | Use Draco only to reduce transfer-package size; validate browser memory and stored asset size separately. |
| Audio channels are skipped. | Do not use this procedure to claim audio migration. Record skipped channel counts. |
| Particle and `.unity.json` sidecars are not imported. | Treat them as retained source evidence only. |
| Very large packages can exceed browser memory or upload limits. | Use a smaller export root or vertical-slice package and escalate scale limits to engineering. |
| Scene-offset `AnimationTrack` modes may not reproduce the Unity rest pose exactly. | Compare the loaded rest pose with the first Timeline keyframe and record any exception. |
| Skinned animation captured only in `.unity.json` is not reproduced by the current OTIO path. | Validate supported motion explicitly and escalate unsupported skinned behavior. |
| A hidden parent also hides descendants in three.js. | Review parent-level visibility when descendants are expected to remain visible. |
| Multiple directors can share a Timeline name. | Confirm suffixed files such as `_2` or `_3` map to the intended directors. |

## 13. Troubleshooting

| Symptom | Action |
|---|---|
| **Import Altoura Package** is not visible | Select an organization and confirm that the account has scene-create permission. |
| Package is rejected immediately | Confirm that `manifest.json` exists, at least one model is listed, and every manifest path exists in the ZIP. |
| Unmatched channels are reported | Confirm Timeline bindings target objects beneath the export root; re-export, rerun stable-ID validation, and confirm the intended Timeline was included. |
| Objects start with the wrong visibility | Inspect `activeSelf` and renderer-enabled state in Unity, then inspect the corresponding GLB node extras. |
| Object jumps when playback starts | Compare the loaded local transform with the first OTIO keyframe and review the `AnimationTrack` offset mode. |
| Large import fails | Use a smaller root or filtered Timeline package. Draco helps transfer size but not the processed stored GLB. |
| Timeline is missing | Check the manifest Timeline list and filter substring; verify a `PlayableDirector` exists beneath the export root. |

## 14. Package contract summary

The `.altpkg.zip` file is the controlled hand-off boundary between the Unity
exporter and the vNext importer.

| Artifact | Purpose | Imported now |
|---|---|:---:|
| `manifest.json` | Package index, source metadata, model references, and Timeline references. | Yes |
| `models/*.glb` | 3D geometry, hierarchy, stable IDs, and initial-visibility metadata. | Yes |
| `timelines/*.otio.json` | vNext-compatible transform and visibility Timeline channels. | Yes |
| `timelines/*.unity.json` | Lossless Unity Timeline capture for future use and investigation. | No |
| `audio/*` | Referenced audio source files. | No |
| `particles/*.json` | Particle-system sidecars. | No |

## 15. Technical references

- [Public exporter repository](https://github.com/altoura-org/unity-migration-export)
- [UnityGLTF release 2.14.1](https://github.com/KhronosGroup/UnityGLTF/tree/release/2.14.1)
- [Package-format specification](unity-vnext-migration-spec.md)
- vNext importer specification:
  `Altoura_vNext/Docs/altoura-package-importer-spec.md`

## Revision history

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-08-18 | Initial formal 3D migration procedure for exporter `v0.3.0`. |
