gltf-model-plus component:

- [x] don't inflate the scene glb, keep it as is, but if needed create an entity and reparent the mesh to apply an aframe component (nav-mesh, waypoint, simple-water), keep track of those to remove them when switching scene
- [x] properly dispose of geometries, materials and textures when switching scene

Legend:

- [x] done
- [.] some of it done, see subtasks
- [?] probably won't be implemented

## Blender hubs components compatibility

### Scene

- [x] visible (used with nav-mesh component generally)
- [x] nav-mesh (after the glb traversing is done, the mesh is moved to a new
      a-entity appended to the scene and simple-navmesh-constraint is used on it)
- [?] video-texture-source
- [?] video-texture-target (set on a material associated to a plane on an avatar or in the scene)
- [?] ammo-shape
- [?] skybox
- [x] environment-settings
  - [x] toneMapping with LUTToneMapping support (see how to patch aframe build below) & toneMappingExposure
- [x] support of MOZ_lightmap
- [x] reflection probes

### Elements

- [.] simple-water (use simple TextureLoader instead of HubsTextureLoader, so no ImageBitmap, only support high quality so MeshStandardMaterial)
  - [x] simple-water aframe component
  - [ ] handle simple-water component from glb, reparent to an entity to set the simple-water component
- [?] Directional Light
- [?] blender Point light when exporting glb with "Punctual Lights" checked
- [?] Spot Light
- [?] Ambient Light
- [?] Hemisphere Light
- [ ] Particle Emitter (take the start and end colors and use my own shader)
- [.] waypoint
  - [.] take the first waypoint with canBeSpawnPoint to change cameraRig position and rotation, reset cameraRig to first spawn point when switching scene
- [?] Link
- [?] Image
- [?] Audio
- [?] Video
- [?] Billboard
- [ ] Text (with troika)
- [.] Media Frame
- [?] Spawner
- [?] Audio Target
- [?] Zone Audio Source
- [ ] Audio Params: sound effects with old audio component or audio+audio-params components
  - [ ] synced audio with networked id
- [ ] sound effects with new OMI_audio_emitter from https://github.com/omigroup/three-omi/
- [?] Audio Zone
- [ ] shadow (to set receive and cast)
- [?] Frustum
- [?] Model
- [?] trimesh (Is this and old component? We have it on Outdoor_Festival.glb): use three-mesh-bvh? to collide objects with the scene with physx engine
- [ ] mirror (use @fern-solutions/aframe-mirror)

### Animation

- [.] loop-animation ({clip: 'animationName'} and {activeClipIndices: [0]} structs support only)
  - [ ] use networked id to sync animation between participants
- [x] uv-scroll

### Avatar

- [?] Personal Space Invader
- [?] Scale Audio Feedback
- [?] Morph Audio Feedback

### Architecture Kit

- [?] Kit Piece
- [?] Kit Alt Materials