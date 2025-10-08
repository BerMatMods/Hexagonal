
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>HexaGrid Animation - By AnthZz</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: #ffe0bf;
      font-family: 'Pacifico', cursive;
    }
    #credits {
      position: absolute;
      bottom: 20px;
      width: 100%;
      text-align: center;
      color: white;
      font-size: 24px;
      text-shadow:
        0 0 8px rgba(255,255,255,0.8),
        0 0 16px rgba(255,100,255,0.6),
        0 0 24px rgba(100,100,255,0.4);
      pointer-events: none;
      z-index: 10;
      letter-spacing: 1px;
    }

    /* Botón de menú ☰ */
    #menu-toggle {
      position: absolute;
      top: 20px;
      left: 20px;
      background: rgba(0,0,0,0.6);
      color: white;
      border: none;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      font-size: 20px;
      cursor: pointer;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }
  </style>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap" rel="stylesheet">
</head>
<body>
  <button id="menu-toggle">☰</button>
  <div id="credits">By AnthZz Berrocal BerMatMods</div>

  <script type="module">
    console.clear();
    import * as THREE from "https://cdn.skypack.dev/three@0.136.0";
    import { OrbitControls } from "https://cdn.skypack.dev/three@0.136.0/examples/jsm/controls/OrbitControls.js";
    import * as dat from "https://cdn.skypack.dev/dat.gui@0.7.9";

    // === CONFIGURACIÓN INICIAL ===
    const config = {
      materialColor: "#222244",
      backgroundColor: "#ffe0bf",
      speed: 1.0,
      showCredits: true,
      metalness: 0.8,
      roughness: 0.6,
      resetCamera: () => {
        camera.position.set(5, -3, 5);
        controls.reset();
      },
      developerInfo: () => {
        alert(`Desarrollado por: AnthZz Berrocal\n\nProyecto: BerMatMods\nTecnologías: Three.js, dat.GUI, WebGL\n\n¡Gracias por usar esta experiencia visual! 🌈`);
      }
    };

    // === ESCENA ===
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(75, innerWidth / innerHeight, 1, 1000);
    camera.position.set(5, -3, 5);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(innerWidth, innerHeight);
    renderer.setClearColor(new THREE.Color(config.backgroundColor));
    document.body.appendChild(renderer.domElement);

    // === CONTROLES LIBRES ===
    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.enablePan = true;
    controls.enableZoom = true;
    controls.minDistance = 3;
    controls.maxDistance = 20;

    // === LUCES ===
    const light = new THREE.DirectionalLight(0xffffff, 1.2);
    light.position.set(10, 10, 10);
    scene.add(light, new THREE.AmbientLight(0xffffff, 0.4));

    // === GEOMETRÍA INSTANCIADA ===
    const circleCount = 50;
    let baseG = new THREE.CylinderGeometry(0.5, 0.5, 1, 6);
    baseG.translate(0, 0.5, 0);
    for (let i = 0; i < baseG.attributes.uv.count; i++) {
      baseG.attributes.uv.setY(i, baseG.attributes.position.getY(i));
    }
    baseG.translate(0, -0.5, 0);
    baseG.scale(1, 10, 1);
    baseG.rotateX(Math.PI * 0.5);

    const g = new THREE.InstancedBufferGeometry().copy(baseG);
    g.instanceCount = ((circleCount * (circleCount + 1)) / 2) * 6 + 1;

    const iPos = hexagridFormation(circleCount);
    g.setAttribute("instPos", new THREE.InstancedBufferAttribute(iPos, 3));

    const moveData = [];
    for (let i = 0; i < g.instanceCount; i++) {
      moveData.push(
        Math.PI * 2 * Math.random(),
        Math.random() * 0.5 + 0.5
      );
    }
    g.setAttribute("moveData", new THREE.InstancedBufferAttribute(new Float32Array(moveData), 2));

    const uniforms = { time: { value: 0 } };

    const m = new THREE.MeshStandardMaterial({
      color: new THREE.Color(config.materialColor),
      roughness: config.roughness,
      metalness: config.metalness,
      side: THREE.DoubleSide,
      onBeforeCompile: (shader) => {
        shader.uniforms.time = uniforms.time;
        shader.vertexShader = `
          uniform float time;
          attribute vec3 instPos;
          attribute vec2 moveData;
          ${shader.vertexShader}
        `.replace(
          `#include <begin_vertex>`,
          `#include <begin_vertex>
            transformed += instPos;
            transformed.z += sin(time * moveData.y * ${config.speed.toFixed(2)} + moveData.x) * 0.5 + sin((instPos.y + time * ${config.speed.toFixed(2)}) * 0.2);
          `
        );

        shader.fragmentShader = `
          ${shader.fragmentShader}
        `.replace(
          `#include <dithering_fragment>`,
          `#include <dithering_fragment>
            vec3 col = gl_FragColor.rgb;
            col = mix(col, vec3(1.0, 0.125, 1.0), smoothstep(0.995, 0.975, vUv.y));
            col = mix(col, vec3(1.0, 0.875, 0.75), smoothstep(0.975, 0.9, vUv.y));
            gl_FragColor.rgb = col;
          `
        );
      }
    });
    m.defines = { USE_UV: "" };

    const o = new THREE.Mesh(g, m);
    o.rotation.y = Math.PI * 0.5;
    scene.add(o);

    // === ACTUALIZACIÓN DINÁMICA DE MATERIAL ===
    function updateMaterial() {
      m.color.set(config.materialColor);
      m.roughness = config.roughness;
      m.metalness = config.metalness;
      m.needsUpdate = true;
    }

    function updateBackground() {
      renderer.setClearColor(new THREE.Color(config.backgroundColor));
    }

    // === MENÚ DAT.GUI ===
    const gui = new dat.GUI({ autoPlace: false, width: 300 });
    gui.domElement.id = 'gui-container';
    gui.domElement.style.position = 'absolute';
    gui.domElement.style.top = '70px';
    gui.domElement.style.left = '20px';
    gui.domElement.style.zIndex = '99';
    gui.domElement.style.display = 'none'; // Oculto por defecto
    document.body.appendChild(gui.domElement);

    // Carpetas
    const colorFolder = gui.addFolder('🎨 Colores');
    const animFolder = gui.addFolder('🌀 Animación');
    const devFolder = gui.addFolder('👨‍💻 Desarrollador');

    colorFolder.addColor(config, 'materialColor').name('Color objetos').onChange(updateMaterial);
    colorFolder.addColor(config, 'backgroundColor').name('Fondo').onChange(updateBackground);
    colorFolder.open();

    animFolder.add(config, 'speed', 0.1, 3.0).name('Velocidad').step(0.1).onChange(() => {
      // Re-compilar shader con nueva velocidad (simulación simple)
      // En la práctica, mejor usar uniform en lugar de hardcodear
      // Pero para simplicidad, actualizamos el material
      m.onBeforeCompile = (shader) => {
        shader.uniforms.time = uniforms.time;
        shader.vertexShader = `
          uniform float time;
          attribute vec3 instPos;
          attribute vec2 moveData;
          ${shader.vertexShader}
        `.replace(
          `#include <begin_vertex>`,
          `#include <begin_vertex>
            transformed += instPos;
            transformed.z += sin(time * moveData.y * ${config.speed.toFixed(2)} + moveData.x) * 0.5 + sin((instPos.y + time * ${config.speed.toFixed(2)}) * 0.2);
          `
        );
        shader.fragmentShader = shader.fragmentShader.replace(/#include <dithering_fragment>/, `
          #include <dithering_fragment>
          vec3 col = gl_FragColor.rgb;
          col = mix(col, vec3(1.0, 0.125, 1.0), smoothstep(0.995, 0.975, vUv.y));
          col = mix(col, vec3(1.0, 0.875, 0.75), smoothstep(0.975, 0.9, vUv.y));
          gl_FragColor.rgb = col;
        `);
      };
      m.needsUpdate = true;
    });
    animFolder.add(config, 'roughness', 0, 1).name('Rugosidad').onChange(updateMaterial);
    animFolder.add(config, 'metalness', 0, 1).name('Metalicidad').onChange(updateMaterial);
    animFolder.add(config, 'showCredits').name('Mostrar créditos').onChange(() => {
      document.getElementById('credits').style.display = config.showCredits ? 'block' : 'none';
    });

    devFolder.add(config, 'resetCamera').name('Restablecer cámara');
    devFolder.add(config, 'developerInfo').name('Info del desarrollador');
    devFolder.open();

    // === BOTÓN DE MENÚ ===
    const menuBtn = document.getElementById('menu-toggle');
    menuBtn.addEventListener('click', () => {
      const guiEl = document.getElementById('gui-container');
      if (guiEl.style.display === 'none' || !guiEl.style.display) {
        guiEl.style.display = 'block';
        menuBtn.textContent = '✕';
      } else {
        guiEl.style.display = 'none';
        menuBtn.textContent = '☰';
      }
    });

    // === LOOP ===
    const clock = new THREE.Clock();
    renderer.setAnimationLoop(() => {
      controls.update();
      uniforms.time.value = clock.getElapsedTime() * config.speed;
      renderer.render(scene, camera);
    });

    // === FUNCIÓN DE FORMACIÓN ===
    function hexagridFormation(circleCount) {
      const pts = [];
      const unit = Math.sqrt(3) * 0.5 * 1.1;
      const angle = Math.PI / 3;
      const axis = new THREE.Vector3(0, 0, 1);
      const axisVector = new THREE.Vector3(0, -unit, 0);
      const sideVector = new THREE.Vector3(0, unit, 0).applyAxisAngle(axis, -angle);
      const vec3 = new THREE.Vector3();

      for (let seg = 0; seg < 6; seg++) {
        for (let ax = 1; ax <= circleCount; ax++) {
          for (let sd = 0; sd < ax; sd++) {
            vec3.copy(axisVector)
              .multiplyScalar(ax)
              .addScaledVector(sideVector, sd)
              .applyAxisAngle(axis, angle * seg + Math.PI / 6);
            pts.push(vec3.x, vec3.y, -5);
          }
        }
      }
      pts.push(0, 0, -5);
      return new Float32Array(pts);
    }

    // === RESIZE ===
    window.addEventListener('resize', () => {
      camera.aspect = innerWidth / innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(innerWidth, innerHeight);
    });
  </script>
</body>
</html>
