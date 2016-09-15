# Setting up WebVR with THREE.js
Though it's out of the domain of this project, there are many resources to getting you started.

Examples
- http://threejs.org/examples/webvr_cubes.html
- http://threejs.org/examples/webvr_vive.html
- https://github.com/borismus/webvr-boilerplate

In our examples we use a minimal boilerplate called [three-vr-viewer](https://github.com/mflux/three-vr-viewer). 

Include [three.js](https://github.com/mrdoob/three.js/tree/dev/build) and three-vr-viewer.js script in your html using the `<script>` tag.

Then, somewhere in another script:

`const { scene, camera, renderer, events, toggleVR, controllers, vrEffect } = VRViewer({THREE});`

This will give you a simple starting point for having VR view and controllers.

