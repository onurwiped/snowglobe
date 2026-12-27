<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>The Neighbourhood — 3D Snow Globe</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #120406;
      font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
      touch-action: none;
      user-select: none;
      -webkit-user-select: none;
    }
    canvas {
      display: block;
      touch-action: none;
    }

    .grain {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 10;
      opacity: 0.07;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    }

    .brand {
      position: fixed;
      top: 28px;
      left: 28px;
      z-index: 11;
      color: #f4efe6;
      letter-spacing: 0.22em;
      font-size: 13px;
      font-weight: 600;
      line-height: 1.45;
      text-transform: uppercase;
      opacity: 0.9;
    }
    .brand a {
      color: #f4efe6;
      opacity: 0.45;
      font-size: 10px;
      letter-spacing: 0.14em;
      text-transform: lowercase;
      text-decoration: none;
      display: inline-block;
      margin-top: 2px;
    }
    .brand a:hover { opacity: 0.85; }

    .shake-btn {
      position: fixed;
      bottom: 48px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      background: rgba(244, 239, 230, 0.12);
      border: 1px solid rgba(244, 239, 230, 0.35);
      color: #f4efe6;
      padding: 10px 22px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      cursor: pointer;
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      transition: background 0.2s ease, transform 0.15s ease;
    }
    .shake-btn:active {
      transform: translateX(-50%) scale(0.95);
      background: rgba(244, 239, 230, 0.24);
    }

    .sub {
      position: fixed;
      bottom: 20px;
      width: 100%;
      z-index: 11;
      text-align: center;
      color: rgba(244, 239, 230, 0.42);
      font-size: 10px;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div class="grain"></div>
  <div class="brand">
    THE<br>NEIGHBOURHOOD<br>
    <a href="https://instagram.com/nbhdtimes" target="_blank" rel="noopener noreferrer">instagram.com/nbhdtimes</a>
  </div>

  <button class="shake-btn" id="shakeBtn">Shake Globe</button>
  <div class="sub">Drag to rotate • Pinch to zoom • Double tap to shake</div>

  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
      }
    }
  </script>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#140507');
    scene.fog = new THREE.FogExp2('#140507', 0.045);

    const camera = new THREE.PerspectiveCamera(36, window.innerWidth / window.innerHeight, 0.1, 100);
    camera.position.set(0, 1.8, 10.5);

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.15;
    document.body.appendChild(renderer.domElement);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.05;
    controls.minDistance = 5.5;
    controls.maxDistance = 16;
    controls.maxPolarAngle = Math.PI / 1.85;
    controls.target.set(0, 0.2, 0);

    // === IŞIKLAR ===
    scene.add(new THREE.AmbientLight('#f5e8e8', 0.45));

    const keyLight = new THREE.DirectionalLight('#fff2df', 2.4);
    keyLight.position.set(5, 8, 6);
    scene.add(keyLight);

    const rimLight = new THREE.DirectionalLight('#c92a38', 1.6);
    rimLight.position.set(-6, 4, -5);
    scene.add(rimLight);

    const innerGlow = new THREE.PointLight('#fff4e0', 3.5, 7);
    innerGlow.position.set(0, 0.6, 0.5);
    scene.add(innerGlow);

    // === ANA KAR KÜRESİ GRUBU ===
    const globeGroup = new THREE.Group();
    scene.add(globeGroup);

    // === 1. MAT KROM / KOYU METAL KAİDE ===
    const basePoints = [
      new THREE.Vector2(0.0, -2.55),
      new THREE.Vector2(2.15, -2.55),
      new THREE.Vector2(2.22, -2.42),
      new THREE.Vector2(1.98, -2.05),
      new THREE.Vector2(1.92, -1.75),
      new THREE.Vector2(1.78, -1.58),
      new THREE.Vector2(1.68, -1.52),
      new THREE.Vector2(0.0, -1.52)
    ];
    const baseGeo = new THREE.LatheGeometry(basePoints, 64);
    const baseMat = new THREE.MeshStandardMaterial({
      color: '#1b1b1d',
      metalness: 0.78,
      roughness: 0.34
    });
    const baseMesh = new THREE.Mesh(baseGeo, baseMat);
    globeGroup.add(baseMesh);

    // Kaide üstündeki ince mat krom şerit
    const ringGeo = new THREE.TorusGeometry(1.75, 0.032, 16, 64);
    ringGeo.rotateX(Math.PI / 2);
    const ringMat = new THREE.MeshStandardMaterial({
      color: '#b8b8be',
      metalness: 0.9,
      roughness: 0.25
    });
    const ringMesh = new THREE.Mesh(ringGeo, ringMat);
    ringMesh.position.y = -1.55;
    globeGroup.add(ringMesh);

    // Kaide önündeki minimal plaka ("THE NBHD")
    const plaqueCanvas = document.createElement('canvas');
    plaqueCanvas.width = 512;
    plaqueCanvas.height = 128;
    const pCtx = plaqueCanvas.getContext('2d');
    pCtx.fillStyle = '#232326';
    pCtx.fillRect(0, 0, 512, 128);
    pCtx.strokeStyle = '#6c6c72';
    pCtx.lineWidth = 6;
    pCtx.strokeRect(10, 10, 492, 108);
    pCtx.fillStyle = '#e8e4dc';
    pCtx.font = '600 40px Helvetica Neue, Arial, sans-serif';
    pCtx.textAlign = 'center';
    pCtx.textBaseline = 'middle';
    pCtx.fillText('THE NEIGHBOURHOOD', 256, 66);

    const plaqueTex = new THREE.CanvasTexture(plaqueCanvas);
    const plaqueGeo = new THREE.PlaneGeometry(1.5, 0.38);
    const plaqueMat = new THREE.MeshStandardMaterial({
      map: plaqueTex,
      metalness: 0.5,
      roughness: 0.4
    });
    const plaque = new THREE.Mesh(plaqueGeo, plaqueMat);
    plaque.position.set(0, -2.12, 2.02);
    plaque.rotation.x = -0.14;
    globeGroup.add(plaque);

    // === 2. KÜRE İÇİ KAR ZEMİNİ ===
    const snowMoundGeo = new THREE.SphereGeometry(1.66, 48, 32, 0, Math.PI * 2, 0, Math.PI * 0.45);
    snowMoundGeo.scale(1, 0.32, 1);
    const snowMoundMat = new THREE.MeshStandardMaterial({
      color: '#ece9e2',
      roughness: 0.92,
      metalness: 0.02
    });
    const snowMound = new THREE.Mesh(snowMoundGeo, snowMoundMat);
    snowMound.position.y = -1.35;
    globeGroup.add(snowMound);

    // === 3. 3D THE NEIGHBOURHOOD TERS EV LOGOSU ===
    const logoGroup = new THREE.Group();
    const logoMat = new THREE.MeshStandardMaterial({
      color: '#f4efe6',
      metalness: 0.35,
      roughness: 0.25,
      emissive: '#f4efe6',
      emissiveIntensity: 0.22
    });

    function createBar(x1, y1, x2, y2, depth = 0.22) {
      const w = x2 - x1;
      const h = y2 - y1;
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(w, h, depth), logoMat);
      mesh.position.set((x1 + x2) / 2, (y1 + y2) / 2, 0);
      return mesh;
    }

    const extSettings = { depth: 0.22, bevelEnabled: true, bevelThickness: 0.015, bevelSize: 0.015, bevelSegments: 2 };

    // Üst çerçeve
    logoGroup.add(createBar(-0.52, 0.66, 0.52, 0.72));
    logoGroup.add(createBar(-0.52, 0.04, -0.46, 0.72));
    logoGroup.add(createBar(0.46, 0.04, 0.52, 0.72));

    // Sol kapı
    logoGroup.add(createBar(-0.36, 0.18, -0.30, 0.72));
    logoGroup.add(createBar(-0.10, 0.18, -0.04, 0.72));
    logoGroup.add(createBar(-0.36, 0.18, -0.04, 0.24));

    // Sağ pencere
    logoGroup.add(createBar(0.08, 0.46, 0.40, 0.52));
    logoGroup.add(createBar(0.08, 0.20, 0.40, 0.26));
    logoGroup.add(createBar(0.08, 0.20, 0.14, 0.52));
    logoGroup.add(createBar(0.34, 0.20, 0.40, 0.52));
    logoGroup.add(createBar(0.22, 0.20, 0.26, 0.52));
    logoGroup.add(createBar(0.08, 0.34, 0.40, 0.38));

    // Ters üçgen çatı
    const roofShape = new THREE.Shape();
    roofShape.moveTo(-0.76, 0.05);
    roofShape.lineTo(0.76, 0.05);
    roofShape.lineTo(0.0, -0.69);
    roofShape.closePath();

    const roofHole = new THREE.Path();
    roofHole.moveTo(-0.62, -0.01);
    roofHole.lineTo(0.62, -0.01);
    roofHole.lineTo(0.0, -0.61);
    roofHole.closePath();
    roofShape.holes.push(roofHole);

    const roofGeo = new THREE.ExtrudeGeometry(roofShape, extSettings);
    roofGeo.translate(0, 0, -0.11);
    logoGroup.add(new THREE.Mesh(roofGeo, logoMat));

    // Baca
    logoGroup.add(createBar(0.41, -0.60, 0.47, -0.25));
    logoGroup.add(createBar(0.24, -0.60, 0.30, -0.42));
    logoGroup.add(createBar(0.24, -0.60, 0.47, -0.54));

    logoGroup.scale.setScalar(1.38);
    logoGroup.position.set(0, 0.28, 0);
    globeGroup.add(logoGroup);

    // === 4. KÜRE İÇİ KAR TANELERİ ===
    const globeRadius = 2.08;
    const innerSnowLimit = 1.95;
    const snowCount = 360;
    const snowPositions = new Float32Array(snowCount * 3);
    const snowVelocities = [];

    for (let i = 0; i < snowCount; i++) {
      const r = Math.cbrt(Math.random()) * innerSnowLimit;
      const theta = Math.random() * Math.PI * 2;
      const phi = Math.acos(2 * Math.random() - 1);
      const x = r * Math.sin(phi) * Math.cos(theta);
      const y = Math.max(-1.05, r * Math.cos(phi));
      const z = r * Math.sin(phi) * Math.sin(theta);

      snowPositions[i * 3] = x;
      snowPositions[i * 3 + 1] = y;
      snowPositions[i * 3 + 2] = z;

      snowVelocities.push({
        vx: (Math.random() - 0.5) * 0.004,
        vy: -0.006 - Math.random() * 0.01,
        vz: (Math.random() - 0.5) * 0.004
      });
    }

    const snowGeo = new THREE.BufferGeometry();
    snowGeo.setAttribute('position', new THREE.BufferAttribute(snowPositions, 3));

    const snowMat = new THREE.PointsMaterial({
      color: '#ffffff',
      size: 0.055,
      transparent: true,
      opacity: 0.85,
      depthWrite: false
    });
    const innerSnow = new THREE.Points(snowGeo, snowMat);
    innerSnow.position.y = 0.25;
    globeGroup.add(innerSnow);

    // === 5. GERÇEKÇİ CAM KÜRE ===
    const glassGeo = new THREE.SphereGeometry(globeRadius, 64, 64);
    const glassMat = new THREE.MeshPhysicalMaterial({
      color: '#ffffff',
      metalness: 0.05,
      roughness: 0.06,
      transmission: 0.92,
      ior: 1.45,
      thickness: 0.35,
      transparent: true,
      opacity: 1.0,
      reflectivity: 0.9,
      clearcoat: 1.0,
      clearcoatRoughness: 0.05,
      depthWrite: false
    });
    const glassSphere = new THREE.Mesh(glassGeo, glassMat);
    glassSphere.position.y = 0.25;
    globeGroup.add(glassSphere);

    // === SALLAMA (SHAKE) MEKANİZMASI ===
    let shakeEnergy = 0;

    function triggerShake() {
      shakeEnergy = 1.0;
      for (let i = 0; i < snowCount; i++) {
        snowVelocities[i].vx = (Math.random() - 0.5) * 0.085;
        snowVelocities[i].vy = Math.random() * 0.09 + 0.02;
        snowVelocities[i].vz = (Math.random() - 0.5) * 0.085;
      }
    }

    document.getElementById('shakeBtn').addEventListener('click', triggerShake);
    renderer.domElement.addEventListener('dblclick', triggerShake);

    // === ANİMASYON ===
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const t = clock.getElapsedTime();

      // Sallanma efekti
      if (shakeEnergy > 0.005) {
        globeGroup.rotation.z = Math.sin(t * 28) * 0.14 * shakeEnergy;
        globeGroup.position.x = Math.cos(t * 32) * 0.12 * shakeEnergy;
        shakeEnergy *= 0.94;
      } else {
        globeGroup.rotation.z *= 0.9;
        globeGroup.position.x *= 0.9;
        shakeEnergy = 0;
      }

      // Ters ev logosunun çok hafif süzülmesi
      logoGroup.rotation.y = Math.sin(t * 0.5) * 0.18;

      // Kar küresi içi parçacık fiziği
      const posArr = snowGeo.attributes.position.array;
      for (let i = 0; i < snowCount; i++) {
        const v = snowVelocities[i];
        v.vx *= 0.985;
        v.vz *= 0.985;
        v.vy = THREE.MathUtils.lerp(v.vy, -0.007 - (i % 5) * 0.0015, 0.02);

        let x = posArr[i * 3] + v.vx + Math.sin(t * 1.1 + i) * 0.0015;
        let y = posArr[i * 3 + 1] + v.vy;
        let z = posArr[i * 3 + 2] + v.vz + Math.cos(t * 0.9 + i) * 0.0015;

        const dist = Math.hypot(x, y, z);
        if (dist > innerSnowLimit) {
          const factor = innerSnowLimit / dist;
          x *= factor;
          y *= factor;
          z *= factor;
          v.vx *= -0.4;
          v.vy *= -0.3;
          v.vz *= -0.4;
        }

        if (y < -1.12) {
          if (Math.random() < 0.02 || shakeEnergy > 0.1) {
            const nr = Math.random() * 1.2;
            const ang = Math.random() * Math.PI * 2;
            x = Math.cos(ang) * nr;
            y = 1.4 + Math.random() * 0.4;
            z = Math.sin(ang) * nr;
          } else {
            y = -1.12;
          }
        }

        posArr[i * 3] = x;
        posArr[i * 3 + 1] = y;
        posArr[i * 3 + 2] = z;
      }
      snowGeo.attributes.position.needsUpdate = true;

      controls.update();
      renderer.render(scene, camera);
    }
    animate();

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
