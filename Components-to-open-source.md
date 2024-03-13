[Vincent Fretin](https://github.com/sponsors/vincentfretin) worked on some experiences like this [car showroom](https://allocola.com/amplitude) or [multi-users kitchen showroom](https://allocola.com/r/MTU4MjU2/kitchen) and developed lots of A-Frame components along the way. Most of the fixes and new features to existing components were contributed to the existing repositories already. There is a lot of components that could be open sourced for you to use in your existing projects if there is enough [monthly sponsors](https://github.com/sponsors/vincentfretin) to work on it. You can find some of the tasks you can sponsor on the [board](https://github.com/c-frame/sponsorship).

Here is list of components that are used in the above experiences.
- [aframe core](https://github.com/aframevr/aframe) ([49+ contributions since 2017](https://github.com/aframevr/aframe/pulls?q=is%3Apr+author%3Avincentfretin+is%3Aclosed))
- [@fern-solutions/aframe-mirror](https://github.com/mrxz/fern-aframe-components/tree/main/mirror)
- [aabb-collider](https://github.com/supermedium/superframe/tree/master/components/aabb-collider) ([6 contributions](https://github.com/supermedium/superframe/pulls?q=is%3Apr+aabb-collider+author%3Avincentfretin+))
- [aframe-blink-controls](https://github.com/jure/aframe-blink-controls) ([2 contributions](https://github.com/jure/aframe-blink-controls/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin))
- [aframe-extras's movement-controls (gamepad,keyboard,nipple)](https://github.com/c-frame/aframe-extras) ([14+ contributions to aframe-extras repo](https://github.com/c-frame/aframe-extras/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin))
- agent-movement (new) using aframe-extras's pathfinding
- ai-agent (new)
- animation-buttons (new)
- [animation-mixer](https://github.com/c-frame/aframe-extras)
- attach-to-bone (new)
- attach-to-mediaframe (new)
- networked-audio-analyser (new, [modified hubs code](https://github.com/c-frame/sponsorship/issues/13))
- billboard (new but different than hubs billboard component)
- change-room (new)
- change-scene (new)
- close-modal-on (new)
- [cursor-teleport](https://github.com/c-frame/aframe-cursor-teleport) ([3+ contributions](https://github.com/c-frame/aframe-cursor-teleport/issues?q=is%3Aissue+is%3Aclosed+author%3Avincentfretin) with [additional changes to sponsor](https://github.com/c-frame/aframe-cursor-teleport/issues))
- [environment](https://github.com/supermedium/aframe-environment-component) ([9 contributions](https://github.com/supermedium/aframe-environment-component/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin))
- [environment-settings](https://github.com/c-frame/aframe-gltf-model-plus) (new)
- [event-set](https://github.com/supermedium/superframe/tree/master/components/event-set) ([1 contribution](https://github.com/supermedium/superframe/pulls?q=is%3Apr+author%3Avincentfretin+is%3Aclosed+event-set))
- [exit-on](https://github.com/AdaRoseCannon/aframe-xr-boilerplate/blob/49bc9904b47cef4d456ce154c0a98f239cf55983/main.js#L69-L81), used to exit VR with hands
- [gltf-model-plus](https://github.com/c-frame/aframe-gltf-model-plus) (gtlf-model is an alias to it), [modified to clean up resources](https://aframe.wiki/en/#!pages/memory.md), supports loading some hubs extensions like waypoint (my own implementation), nav-mesh (using simple-navmesh-constraint), media-frame (my own implementation), uv-scroll (hubs code modified to work with aframe system), loop-animation (simplified hubs implementation), environment-settings (my own implementation with some hubs code), lightmaps and reflection-probe (hubs code + hubs threejs patch). Some components like uv-scroll, loop-animation are used directly on a threejs node and aframe API compatibility is done via a FakeEntity object attached to node.el, no a-entity DOM element or intermediate THREE.Group is created. See [Blender hubs components compatibility](https://github.com/c-frame/sponsorship/wiki/Blender-hubs-components-compatibility).
- [handy-controls](https://github.com/AdaRoseCannon/handy-work) ([1 contribution](https://github.com/AdaRoseCannon/handy-work/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin))
- [haptics](https://github.com/supermedium/superframe/tree/master/components/haptics) (with a change to support handy-controls, using it on htmlmesh buttons on hover) ([1 contribution](https://github.com/supermedium/superframe/pulls?q=is%3Apr+haptics+is%3Aclosed+author%3Avincentfretin))
- [htmlmesh](https://github.com/AdaRoseCannon/aframe-htmlmesh) (with all my draft PRs, you can sponsor me so I can finish the [hover PR](https://github.com/c-frame/sponsorship/issues/11) and the [text wrapping PR](https://github.com/c-frame/sponsorship/issues/12))
- [instanced-mesh](https://github.com/diarmidmackenzie/instanced-mesh) (used automatically when you use gltf-model with the same url)
- [layers](https://github.com/bryik/aframe-layers-component) (modified to make it recursive with el.object3D.traverse, this is needed for a gltf-model, also listen to object3dset to update again.)
- load360onclick (new)
- [look-at](https://github.com/supermedium/superframe/tree/master/components/look-at)
- [material-values](https://github.com/akbartus/A-Frame-Component-GLTF-Manipulator/issues/2) (new, used for color selector)
- [media-frame](https://github.com/c-frame/aframe-gltf-model-plus) (new)
- move-to-waypoint (new)
- [networked-aframe](https://github.com/networked-aframe/networked-aframe) ([43+ contributions](https://github.com/networked-aframe/networked-aframe/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin)) with [naf-janus-adapter](https://github.com/networked-aframe/naf-janus-adapter) ([17+ contributions](https://github.com/networked-aframe/naf-janus-adapter/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin)) / [janus-plugin-sfu](https://github.com/networked-aframe/janus-plugin-sfu) ([4+ contributions](https://github.com/networked-aframe/janus-plugin-sfu/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin))
- networked-video-source (heavily modified, for screen share on a 2d media-frame)
- object-info-panel (new)
- open-modal-on (new)
- open-url-on-click (new)
- [orbit-controls](https://github.com/supermedium/superframe/tree/master/components/orbit-controls)
- particle-fire (new, [1 contribution to three-particle-fire repo](https://github.com/yomotsu/three-particle-fire/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin), [sponsor it](https://github.com/c-frame/sponsorship/issues/7))
- [physx](https://github.com/c-frame/physx) ([2 contributions](https://github.com/c-frame/physx/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin))
- player-info/character-controller to handle avatar animations
- point-cloud (new)
- [rounded](https://github.com/etiennepinchon/aframe-rounded) (used for nametag with [the fix to center the text](https://github.com/etiennepinchon/aframe-rounded/issues/1))
- scene-switcher (new, dynamically load another scene without disconnecting the users in the room, with async loading of gtlf-model including a model-loader component that shows a blue flame with particle-fire)
- shortcuts (new)
- [simple-navmesh-constraint](https://github.com/AdaRoseCannon/aframe-xr-boilerplate#simple-navmesh-constraintjs) ([7+ contributions to aframe-xr-boilerplate repo](https://github.com/AdaRoseCannon/aframe-xr-boilerplate/pulls?q=is%3Apr+is%3Aclosed+author%3Avincentfretin),  [sponsor creating a separate repo](https://github.com/c-frame/sponsorship/issues/6))
- [simple-water](https://github.com/c-frame/aframe-gltf-model-plus) ([hubs code](https://github.com/c-frame/sponsorship/issues/14))
- [sphere-collider](https://github.com/c-frame/aframe-extras/tree/master) used to exit VR with hands
- [stereo](https://github.com/oscarmarinmiro/aframe-stereo-component) (used via the load360onclick component, supports also stereo image top/bottom, [see changes](https://github.com/oscarmarinmiro/aframe-stereo-component/pulls/vincentfretin))
- teleporter (new)
- [uv-scroll](https://github.com/c-frame/aframe-gltf-model-plus) ([modified hubs code](https://github.com/c-frame/sponsorship/issues/15))
- vox-model (new)
- [waypoint](https://github.com/c-frame/aframe-gltf-model-plus) (new)

Note that some new components may depend on a [solidjs](https://aframe.wiki/en/#!pages/solidjs.md) signal used with the UI so may not be easily open sourced in a separate repo.

About the UI part:
- [Create a web component to show connected users](https://github.com/networked-aframe/networked-aframe/issues/423) and more...
- Dynamically generated QR codes you see in info panel is using the excellent [Nayuki's qrcode generator](https://www.nayuki.io/page/qr-code-generator-library) typescript library.

Models:
- Scene and lights baking with [blender](https://www.blender.org/) and [hubs-blender-exporter](https://github.com/MozillaReality/hubs-blender-exporter)
- Fullbody avatars are generated [AvatarSDK](https://avatarsdk.com) MetaPerson 1.0 from [thispersondoesnotexist](https://thispersondoesnotexist.com/) photos with [mixamo](https://www.mixamo.com/) [converted](https://github.com/c-frame/aframe-extras/issues/423#issuecomment-1432883457) animations

The long term idea is to have a monthly or annual subscription on my platform to easily create an A-Frame experience with [aframe-editor](https://github.com/c-frame/aframe-editor) and a set of curated aframe components at your disposal. I'll write a list of what is currently available on my platform with documentation when I'll have the editor with save and export working.

Some advanced features (multiusers with a sfu (currently janus but [livekit with server audio recording soon](https://github.com/c-frame/sponsorship/issues/10)), ai agents with gpt-3.5 and soon gpt-4 with [coqui-tts](https://github.com/c-frame/sponsorship/issues/9), e-learning features, realistic avatars, specialized assets library, blender server baking of your scene) would require a subscription and be hosted on my platform. If you don't need those features, that would be the Free tier (with limited multiusers and limited storage, tts via speechSynthesis api so not working in VR).

I know some of you want to own the experience and self host it, so for this case, you'll be able to export the experience in aframe html format with released versions of the third party components, so you can self host it and continue working on it in html on glitch if you want, but with simple multiusers with easyrtc, tts via speechSynthesis api. If you need lots of users in your room, you can self host the janus sfu, I open sourced [my janus docker image with documentation](https://github.com/networked-aframe/janus-plugin-sfu/tree/master/docker) already.