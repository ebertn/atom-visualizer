<template>
  <div class="atom-visualizer-container">
    <div ref="container"></div>
    <p v-if="!selectedElement">No element selected.</p>
  </div>
</template>

<script setup>
import { ref, defineProps, watch, onMounted, onUnmounted, nextTick } from 'vue';
import * as THREE from 'three';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'; // Import OrbitControls
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/examples/jsm/postprocessing/OutputPass.js';
import { SMAAPass } from 'three/examples/jsm/postprocessing/SMAAPass.js'; // Import SMAAPass

const props = defineProps({
  selectedElement: Object // Expecting { name: string, atomicNumber: number, massNumber: number, electronsPerShell: number[] }
});

const container = ref(null);
let scene, camera, renderer, controls, composer, bloomPass, smaaPass, animationFrameId;
let electronData = []; // Store electron meshes AND orbit info
let clock = new THREE.Clock();
let resizeObserver; // Declare resizeObserver

// Define handleResize function separately
const handleResize = () => {
  if (!container.value || !renderer || !camera || !composer || !smaaPass) return;
  const width = container.value.clientWidth;
  const height = container.value.clientHeight;
  const pixelRatio = renderer.getPixelRatio(); // Get pixel ratio

  console.log(`Resizing to: ${width} x ${height} (Pixel Ratio: ${pixelRatio})`);

  // Update camera
  camera.aspect = width / height;
  camera.updateProjectionMatrix();

  // Update renderer and composer
  renderer.setSize(width, height);
  composer.setSize(width, height);

  // Update SMAAPass render targets size
  smaaPass.setSize(width * pixelRatio, height * pixelRatio);
};

// Function to create the Bohr model
function drawBohrModel(element) {
  // Clear previous model
  const objectsToRemove = scene.children.filter(child => !(child instanceof THREE.Light || child instanceof THREE.Camera)); // Keep lights and camera
  objectsToRemove.forEach(child => {
      // Dispose geometry and material if possible before removing
      if (child.geometry) child.geometry.dispose();
      if (child.material) {
          if (Array.isArray(child.material)) {
              child.material.forEach(material => material.dispose());
          } else {
              child.material.dispose();
          }
      }
      scene.remove(child);
  });
  electronData = []; // Clear electron refs

  if (!element || !element.atomicNumber) {
    console.log("No valid element data to draw.");
    return;
  }

  console.log('Drawing Bohr model for:', element.name);

  const protonColor = 0x3748dc; // Pale Blue
  const neutronColor = 0xff3236; // Red
  const electronColor = 0x6effb0; // Neon Green (approx)

  const nucleonSize = 0.18; // Increase size back slightly
  const nucleusPackingRadius = 1;
  const minNucleonDistance = nucleonSize * 2.1; // Keep separation relative to new size
  const minNucleonDistanceSq = minNucleonDistance ** 2;

  const protonCount = element.atomicNumber;
  const neutronCount = element.massNumber - element.atomicNumber;
  const totalNucleons = protonCount + neutronCount;

  // --- Nucleus Simulation Setup ---
  const nucleusGroup = new THREE.Group();
  const nucleons = []; // Store nucleon objects { mesh: Mesh, velocity: Vector3, force: Vector3 }
  const simulationSteps = 1000; // Even more simulation steps
  const timeStep = 0.1;      // Simulation time step
  const damping = 0.92;       // Slightly stronger damping
  const centerAttraction = 0.04; // Slightly weaker center pull
  const repulsionStrength = 0.18; // Slightly stronger repulsion again

  const protonMaterial = new THREE.MeshStandardMaterial({
      color: protonColor,
      roughness: 0.6, metalness: 0.2,
      emissive: protonColor,
      emissiveIntensity: 8.38 // Lower intensity for nucleus glow
  });
  const neutronMaterial = new THREE.MeshStandardMaterial({
      color: neutronColor,
      roughness: 0.6, metalness: 0.1,
      emissive: neutronColor,
      emissiveIntensity: 3.65 // Lower intensity for nucleus glow
  });

  // 1. Initial Placement (randomly very near center)
  for (let i = 0; i < totalNucleons; i++) {
      const isProton = i < protonCount;
      const material = isProton ? protonMaterial : neutronMaterial;
      const geometry = new THREE.SphereGeometry(nucleonSize, 64, 64);
      const mesh = new THREE.Mesh(geometry, material);

      // Initial position (random within a very small sphere)
      const phi = Math.random() * Math.PI * 2;
      const costheta = Math.random() * 2 - 1;
      const theta = Math.acos(costheta);
      const r = nucleusPackingRadius * 0.1 * Math.random(); // Start much closer to center
      mesh.position.set(
          r * Math.sin(theta) * Math.cos(phi),
          r * Math.sin(theta) * Math.sin(phi),
          r * Math.cos(theta)
      );

      nucleons.push({
          mesh: mesh,
          velocity: new THREE.Vector3(),
          force: new THREE.Vector3(),
      });
      nucleusGroup.add(mesh);
  }

  // 2. Run Simulation Steps
  const forceVector = new THREE.Vector3(); // Reusable vector for calculations
  for (let step = 0; step < simulationSteps; step++) {
      // Reset forces for this step
      nucleons.forEach(n => n.force.set(0, 0, 0));

      // Calculate forces
      for (let i = 0; i < totalNucleons; i++) {
          const n1 = nucleons[i];

          // Repulsion from other nucleons
          for (let j = i + 1; j < totalNucleons; j++) {
              const n2 = nucleons[j];
              forceVector.subVectors(n1.mesh.position, n2.mesh.position);
              const distanceSq = forceVector.lengthSq();

              if (distanceSq < minNucleonDistanceSq && distanceSq > 1e-6) { // Avoid division by zero
                  const distance = Math.sqrt(distanceSq);
                  const overlap = minNucleonDistance - distance;
                  // Force proportional to overlap, pushes them apart
                  const magnitude = repulsionStrength * (overlap / distance);
                  forceVector.normalize().multiplyScalar(magnitude);
                  n1.force.add(forceVector);
                  n2.force.sub(forceVector); // Apply equal and opposite force
              }
          }

          // Attraction towards center
          const centerForceMag = -centerAttraction * n1.mesh.position.length(); // Pull towards origin
          forceVector.copy(n1.mesh.position).normalize().multiplyScalar(centerForceMag);
          n1.force.add(forceVector);
      }

      // Update positions based on forces
      nucleons.forEach(n => {
          // Apply force to velocity (F = ma, assume m=1)
          n.velocity.addScaledVector(n.force, timeStep);
          // Apply damping
          n.velocity.multiplyScalar(damping);
          // Update position (p = p + v*dt)
          n.mesh.position.addScaledVector(n.velocity, timeStep);
      });
  }
  // Simulation finished, nucleons are positioned.
  scene.add(nucleusGroup);

  // --- Orbits and Electrons ---
  const electronsPerShell = element.electronsPerShell || [];
  const orbitColor = 0x555555; // Darker grey orbits
  const electronSize = 0.12;

  // Calculate nucleus bounding sphere to ensure orbits are outside
  const nucleusBox = new THREE.Box3().setFromObject(nucleusGroup);
  const nucleusSphere = new THREE.Sphere();
  nucleusBox.getBoundingSphere(nucleusSphere);
  const nucleusVisualRadius = nucleusSphere.radius + nucleonSize; // Add nucleon radius for safety

  let maxOrbitRadius = 0; // Track the largest orbit radius

  const baseOrbitRadius = Math.max(nucleusPackingRadius + 0.2, nucleusVisualRadius + 0.5);

  electronsPerShell.forEach((electronCount, shellIndex) => {
    const orbitRadius = baseOrbitRadius + shellIndex * 0.6;
    maxOrbitRadius = Math.max(maxOrbitRadius, orbitRadius);
    const initialAngleOffset = 0; // Start electrons at a consistent angle if desired

    // Create an orbit group to apply rotation
    const orbitGroup = new THREE.Group();

    // --- Calculate deterministic, staggered angles --- //
    const angleIncrement = Math.PI / 4; // Angle step per shell (adjust as needed)
    // Rotate primarily around Y, with a smaller tilt around X for staggering
    const yRotation = shellIndex * angleIncrement;
    const xRotation = Math.PI / 2 + (shellIndex * angleIncrement * 0.3); // Start flat (PI/2) + small tilt
    const zRotation = 0; // Keep Z rotation 0 for simplicity

    orbitGroup.rotation.set(xRotation, yRotation, zRotation, 'XYZ'); // Use 'XYZ' order
    scene.add(orbitGroup);

    // Draw Orbit Path (Circle)
    const orbitGeometry = new THREE.BufferGeometry().setFromPoints(
      new THREE.Path().absarc(0, 0, orbitRadius, 0, Math.PI * 2, false).getPoints(128)
    );
    // Reduce opacity significantly
    const orbitMaterial = new THREE.LineBasicMaterial({ color: orbitColor, transparent: true, opacity: 0.08 });
    const orbitLine = new THREE.Line(orbitGeometry, orbitMaterial);
    orbitGroup.add(orbitLine);

    // Store orbit rotation
    const orbitRotation = orbitGroup.rotation.clone();

    // Draw Electrons
    for (let i = 0; i < electronCount; i++) {
      const angle = initialAngleOffset + (Math.PI * 2 * i) / electronCount;
      const electronGeometry = new THREE.SphereGeometry(electronSize, 256, 256);
      // Make electron material emissive for bloom effect
      const electronMaterial = new THREE.MeshStandardMaterial({
          color: electronColor,
          emissive: electronColor,
          emissiveIntensity: 1.141, // Slightly reduced electron intensity
          roughness: 0.8,
          metalness: 0.1
      });
      const electron = new THREE.Mesh(electronGeometry, electronMaterial);

      // Initial position calculation (on XY plane of the orbit group)
      const positionVector = new THREE.Vector3(
          orbitRadius * Math.cos(angle),
          orbitRadius * Math.sin(angle),
          0
      );
      // PositionVector is already local to orbitGroup, THREE will handle world transform.
      // We apply rotation during animation now based on stored orbitRotation.
      // electron.position.copy(positionVector); // Set initial local position relative to group?
      // Actually, electron should still be added to the main scene for easier animation update.
      // So, calculate initial world position:
      positionVector.applyEuler(orbitGroup.rotation);
      electron.position.copy(positionVector);

      electronData.push({
          mesh: electron,
          radius: orbitRadius,
          initialAngle: angle,
          shellIndex: shellIndex,
          orbitRotation: orbitRotation // Pass the calculated rotation
      });
      scene.add(electron);
    }
  });

  // --- Adjust Camera --- Find the overall bounding sphere
  const atomBox = new THREE.Box3().setFromObject(scene, true); // Recalculate bounds including electrons/orbits
  const atomSphere = new THREE.Sphere();
  atomBox.getBoundingSphere(atomSphere);
  const effectiveRadius = Math.max(atomSphere.radius, maxOrbitRadius + electronSize); // Use the larger of calculated bounds or max orbit

  // Adjust camera distance based on the effective radius
  const distance = effectiveRadius * 2.2; // REDUCED multiplier for less zoom-out
  camera.position.z = Math.max(distance, 7); // Ensure minimum distance
  camera.position.y = effectiveRadius * 0.5; // Adjust height slightly based on size
  camera.lookAt(scene.position); // Re-focus camera
  controls.target.set(0, 0, 0);
  controls.maxDistance = distance * 2; // Allow zooming out further
  controls.update(); // Apply changes

  // Ensure lights are present
  if (!scene.getObjectByProperty('type', 'AmbientLight')) {
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.5); // Slightly less ambient
    scene.add(ambientLight);
  }
  if (!scene.getObjectByProperty('type', 'PointLight')) {
    const pointLight = new THREE.PointLight(0xffffff, 1.2); // Increased intensity
    pointLight.position.set(5, 7, 5);
    scene.add(pointLight);
  }
}

onMounted(() => {
  if (!container.value) return;
  clock = new THREE.Clock();

  // Scene
  scene = new THREE.Scene();
  // scene.fog = new THREE.Fog(0x000000, 5, 25); // Optional: Add fog

  // Initial dimensions from container
  const initialWidth = container.value.clientWidth;
  const initialHeight = container.value.clientHeight;

  // Camera
  camera = new THREE.PerspectiveCamera(75, initialWidth / initialHeight, 0.1, 1000);
  camera.position.set(0, 3, 7); // Adjust initial camera position
  camera.lookAt(scene.position);

  // Renderer
  renderer = new THREE.WebGLRenderer({ antialias: false, alpha: true });
  renderer.setPixelRatio(window.devicePixelRatio);
  renderer.setSize(initialWidth, initialHeight);
  renderer.setClearColor(0x000000, 1); // Black background
  renderer.shadowMap.enabled = true;
  renderer.toneMapping = THREE.ReinhardToneMapping;
  renderer.toneMappingExposure = 1.5;
  container.value.appendChild(renderer.domElement);

  // Controls
  controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;
  controls.dampingFactor = 0.05; // Smoother damping
  controls.screenSpacePanning = false;
  controls.minDistance = 1;
  controls.maxDistance = 30;
  controls.target.set(0, 0, 0); // Ensure controls target the center

  // --- Post Processing --- Effect Composer
  composer = new EffectComposer(renderer);
  composer.setSize(initialWidth, initialHeight);

  // Render Pass (renders the scene)
  const renderPass = new RenderPass(scene, camera);
  composer.addPass(renderPass);

  // SMAA Pass (for antialiasing)
  const pixelRatio = renderer.getPixelRatio();
  smaaPass = new SMAAPass(initialWidth * pixelRatio, initialHeight * pixelRatio);
  composer.addPass(smaaPass);

  // Unreal Bloom Pass
  bloomPass = new UnrealBloomPass(
      new THREE.Vector2(initialWidth, initialHeight),
      0.4, // strength - Further Reduced
      0.7,  // radius - Increased
      1   // threshold - Keep for now
  );
  composer.addPass(bloomPass);

  // Output Pass (renders the final result)
  const outputPass = new OutputPass();
  composer.addPass(outputPass);
  // ----------

  // Initial draw
  // Use nextTick to ensure initial element is processed after mount
  nextTick(() => {
    drawBohrModel(props.selectedElement);
  });

  // Animation loop
  const animate = () => {
    if (!renderer) return; // Stop loop if component unmounted
    animationFrameId = requestAnimationFrame(animate);
    const elapsedTime = clock.getElapsedTime();

    controls.update(); // Update controls

    // Animate Electrons
    electronData.forEach(data => {
      const { mesh, radius, initialAngle, shellIndex, orbitRotation } = data;
      const speed = 2.0 / (shellIndex + 1.5);
      const currentAngle = initialAngle + elapsedTime * speed;

      // Calculate position on the orbit's local XY plane
      const positionVector = new THREE.Vector3(
          radius * Math.cos(currentAngle),
          radius * Math.sin(currentAngle),
          0
      );

      // Apply the specific orbit's rotation
      positionVector.applyEuler(orbitRotation);

      mesh.position.copy(positionVector);
    });

    // Optional nucleus rotation
     const nucleusGroup = scene.children.find(c => c instanceof THREE.Group && c !== camera); // Find nucleus group
     if (nucleusGroup) {
         nucleusGroup.rotation.y += 0.003;
         // nucleusGroup.rotation.x += 0.001;
     }

    // Use composer to render instead of renderer directly
    composer.render(elapsedTime); // Pass delta time if needed by passes
  };
  animate();

  // --- Setup ResizeObserver --- //
  resizeObserver = new ResizeObserver(entries => {
    // We only observe one element, so entries[0] is fine
    if (entries[0]) {
       // Use requestAnimationFrame to avoid layout thrashing and ensure smoothness
       requestAnimationFrame(handleResize);
    }
  });
  resizeObserver.observe(container.value);

  // Initial resize call after setup
  // handleResize(); // Call once initially *after* observer is set up
  // Let's rely on the observer's initial trigger or the nextTick draw

  // Cleanup is now handled in onUnmounted
});

watch(() => props.selectedElement, (newElement) => {
  // Debounce or throttle this if elements can be selected very quickly
  if (scene && newElement && renderer) { // Ensure scene & renderer exist
    drawBohrModel(newElement);
    // Optional: Reset camera view smoothly
    // controls.reset(); // or animate camera back to a default position
  }
}, { deep: true });

onUnmounted(() => {
  cancelAnimationFrame(animationFrameId);

  // Disconnect ResizeObserver
  if (resizeObserver && container.value) {
    resizeObserver.unobserve(container.value);
  }
  resizeObserver = null;

  // Remove the old window event listener (if it was somehow still attached)
  window.removeEventListener('resize', handleResize);

  if (controls) controls.dispose();

  // Dispose scene objects
  if (scene) {
      while(scene.children.length > 0){
          const child = scene.children[0];
          if (child.geometry) child.geometry.dispose();
          if (child.material) {
              if (Array.isArray(child.material)) {
                  child.material.forEach(material => material.dispose());
              } else {
                  child.material.dispose();
              }
          }
          scene.remove(child);
      }
  }

  if (composer) {
      // Dispose composer passes if they have dispose methods
      composer.passes.forEach(pass => {
          if (pass.dispose) pass.dispose();
      });
  }

  if (renderer) {
      renderer.dispose();
      if (renderer.domElement && container.value) {
          try {
             container.value.removeChild(renderer.domElement);
          } catch (e) { /* Ignore */ }
      }
  }
  // Nullify refs
  scene = null;
  camera = null;
  renderer = null;
  controls = null;
  composer = null;
  bloomPass = null;
  electronData = [];
  clock = null;
  smaaPass = null;
});

</script>

<style scoped>
.atom-visualizer-container {
  width: 100%;
  height: 100%;
  position: relative; /* Add relative position for absolute child */
}

.atom-visualizer-container h2 {
    /* color: #eee; */
    display: none; /* Hide the internal title */
}

.atom-visualizer-container > div { /* This is the ref="container" */
  width: 100%;
  height: 100%; /* Remove !important */
  background-color: #000000;
  position: absolute; /* Change to absolute */
  top: 0; /* Add top */
  left: 0; /* Add left */
  overflow: hidden;
}

:deep(canvas) {
    display: block;
}

.atom-visualizer-container p { /* "No element selected" message */
  /* Style or hide this message as needed */
  position: absolute; /* Position over the canvas if shown */
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  color: #ccc;
  background-color: rgba(0,0,0,0.5);
  padding: 5px 10px;
  border-radius: 4px;
  z-index: 10;
  text-align: center;
}
</style> 