# Javascript-Client-Character-Animations-API-Utility-Class-ES-Module

# `CharacterAnimationsAgent` — 3D Character & Animation Client Engine (Three.js / IndexedDB)

`CharacterAnimationsAgent` is an ES6+ JavaScript client library built on top of **Three.js** to render, scale, animate, and manipulate 3D character skeletons (*rigs*) in `.glb` / `.gltf` formats. It integrates persistent binary browser storage via **IndexedDB**, real-time dynamic procedural code execution (`new Function`), AI-driven bone tweening (`TWEEN`), and visual skeleton debugging tools.

---

## 📋 Table of Contents
- [Key Features](#-key-features)
- [Static Constants & Requirements](#-static-constants--requirements)
- [3D Scene Setup (`constructor`)](#-3d-scene-setup-constructor)
- [Local Persistence with IndexedDB](#-local-persistence-with-indexeddb)
- [Model & Animation Management](#-model--animation-management)
- [Procedural Execution & AI Commands](#-procedural-execution--ai-commands)
- [Visual Bone Debugging (`remarkBone`)](#-visual-bone-debugging-remarkbone)
- [Render Loop & Utilities](#-render-loop--utilities)
- [Complete Integration Example](#-complete-integration-example)
- [Sequence Diagram (Mermaid)](#-sequence-diagram-mermaid)

---

## ✨ Key Features
* **Automatic Scale Normalization & Centering:** Any loaded model is proportionally scaled to exactly **1.80 meters** tall, centered along the `X`/`Z` axes, and grounded at `Y = 0`.
* **Offline Binary Storage (IndexedDB):** Stores and retrieves 3D model `Blob` files directly in the browser to avoid redundant network downloads, automatically replacing existing records sharing the same `name`.
* **Smooth Animation Blending (`crossFadeTo`):** Blends clips via `THREE.AnimationMixer` using `0.5s` cross-fades and automatically plays the `"Idle"` clip by default.
* **Live Scripting Engine (`compileCustomCode`):** Compiles and runs custom per-frame JavaScript movement functions with runtime error isolation and relative time tracking (`customStartTime`).
* **Visual Skeleton Inspector (`remarkBone`):** Renders spheres, local coordinate axes (`AxesHelper`), and hierarchy lines on a single bone or across the entire skeleton while compensating for internal rig world scaling.

---

## ⚙️ Static Constants & Requirements

### Dependencies
* `three` (supporting `THREE.Timer`, `ACESFilmicToneMapping`, `OrbitControls`, and `GLTFLoader`).
* `@tweenjs/tween.js` (global `TWEEN` object required when calling `executeAIData`).

### Class Static Properties

| Static Property | Value | Description |
| :--- | :--- | :--- |
| `DB_NAME` | `"GlbViewerDB"` | Local IndexedDB database name. |
| `DB_VERSION` | `1` | IndexedDB schema version. |
| `STORE_NAME` | `"models"` | Object store name keyed by `id`. |
| `loader` | `new GLTFLoader()` | Shared GLTF/GLB loader instance. |
| `timer` | `new THREE.Timer()` | High-precision timer for `delta` and `elapsedTime` tracking. |

---

## 🎥 3D Scene Setup (`constructor(container)`)

Initializes the WebGL environment inside the target DOM `container`:
* **Scene & Fog:** Neutral gray background (`0xdcdcdc`) with exponential fog (`FogExp2`, density `0.05`) and a ground `GridHelper(30, 30)`.
* **Camera & Controls:** `PerspectiveCamera` (`45° FOV`, near `0.1`, far `100`) positioned at `(0, 3, 6)` with damped `OrbitControls` (`enableDamping = true`) and polar angle clamping to prevent clipping beneath the floor.
* **Renderer:** `WebGLRenderer` with `antialias: true`, `ACESFilmicToneMapping`, and automatic `window.devicePixelRatio` scaling.
* **Lighting:** Ambient light (`1.2`) + directional light (`2.0`) placed at `(5, 12, 8)`.

---

## 💾 Local Persistence with IndexedDB

### `initDB()`
Opens the connection to `GlbViewerDB` and creates the `"models"` object store (`keyPath: "id"`) during `onupgradeneeded`.
* **Returns:** `Promise<IDBDatabase>`

### `saveModelInDB(id, name, fileBlob)`
Persists a binary `Blob` in IndexedDB. If an entry with the same `name` already exists, it deletes the old record via cursor iteration before inserting the new one to prevent duplicate names.
* **Parameters:** `id` (`string | number`), `name` (`string`), `fileBlob` (`Blob`).
* **Returns:** `Promise<void>`

### `getModelListFromDB()`
Queries all stored records and returns lightweight metadata without loading binary blobs into memory.
* **Returns:** `Promise<Array<{ id, name }>>`

### `getModelBlobFromDB(id)`
Retrieves the `Blob` by `id`, generates a temporary object URL (`URL.createObjectURL`), parses the asset via `GLTFLoader`, extracts all bone names (`object.isBone`), and revokes the temporary URL (`URL.revokeObjectURL`).
* **Returns:** `Promise<{ gltf: Object, bones: Array<string>, name: string }>`
---

## 🧍 Model & Animation Management

### `loadNewModelInScene(gltf, sceneInstance = this.scene)`
Mounts a GLTF/GLB model into the scene after disposing previous geometries and materials from GPU memory (`dispose()`).
1. Maps all skeleton bones into `this.bones[child.name]`.
2. Scales the character to exactly **1.80m** (`targetHeight = 1.80`) and computes `this.baseHeight` to ground it at `Y = 0`.
3. Instantiates a `THREE.AnimationMixer`, registers all clips in `this.actionsMap`, and plays `"Idle"` (or the first available clip).
* **Returns:** `{ animations: Array<string>, default: string } | null`

### `playAnimation(id)`
Performs a smooth transition (`0.5s` `crossFadeTo`) from the active animation clip to the clip identified by `id`.

### `removeCharacter()`
Removes `this.characterModel` from the scene and explicitly disposes its `BufferGeometry` and `Material` instances.

### `resetModelTransform()`
Resets character rotation to `(0, 0, 0)` and restores vertical position to `this.baseHeight`.

---

## 🤖 Procedural Execution & AI Commands

### `compileCustomCode(userCode)`
Dynamically compiles a user-supplied or AI-generated JavaScript string into an executable function with the signature:
```javascript
(model, bones, time, delta, baseHeight, THREE) => { /* userCode */ }
```
* **Returns:** `boolean` (`true` if compiled successfully or empty; `false` on syntax error).

### `tick(timestamp, useCustomCode)`
Core update method intended to be called inside `requestAnimationFrame`.
* When `useCustomCode` is `true`, executes `this.customMovementFn` passing relative elapsed time (`customTime`). Disables the custom function and returns `false` if a runtime exception occurs.
* When `useCustomCode` is `false`, advances the standard `AnimationMixer` by `delta`.

### `executeAIData(dataAI, characterGLTF = null)`
Parses structured JSON commands produced by an AI agent to tween individual bone rotations or positions via `TWEEN.Tween` (`Easing.Cubic.Out`).
* **Expected `dataAI` structure:**
  ```json
  {
    "actions": [
      { "bone": "mixamorigHead", "eje": "y", "rotation": 0.5, "duracion": 800 },
      { "bone": "mixamorigHips", "eje": "y", "position": 1.1, "duracion": 500 }
    ]
  }
  ```

---

## 🦴 Visual Bone Debugging (`remarkBone`)

### `remarkBone(boneName = 'none')`
Visually highlights the skeletal hierarchy over the rendered model while compensating for rig world scale (`1 / boneWorldScale`):
* `'none'` or empty: Hides all markers and hierarchy lines.
* `'all'`: Clones the red marker (`SphereGeometry` + `AxesHelper`) onto every bone in the rig and draws red lines (`THREE.Line`) to all child bones.
* `'<boneName>'`: Highlights only the specified bone and its direct child bone connections.

---

## 🖼 Render Loop & Utilities

| Method | Description |
| :--- | :--- |
| `updateControls()` | Updates `OrbitControls` damping inertia. |
| `render()` | Executes `this.renderer.render(this.scene, this.camera)`. |
| `resize(w, h)` | Updates camera aspect ratio and WebGL canvas dimensions. |

---

## 🚀 Complete Integration Example

```javascript
import CharacterAnimationsAgent from './CharacterAnimationsAgent.js';

const container = document.getElementById('canvas-3d');
const agent3D = new CharacterAnimationsAgent(container);

async function initViewer(glbBlob) {
  // 1. Initialize IndexedDB and store model
  await agent3D.initDB();
  await agent3D.saveModelInDB('avatar-1', 'VirtualAssistant.glb', glbBlob);

  // 2. Retrieve model and bone list for AI prompt context
  const { gltf, bones } = await agent3D.getModelBlobFromDB('avatar-1');
  console.log('Available bones:', bones);

  // 3. Load into scene and retrieve clip names
  const { animations, default: defaultAnim } = agent3D.loadNewModelInScene(gltf);

  // 4. Animation loop
  function animate(timestamp) {
    requestAnimationFrame(animate);
    agent3D.tick(timestamp, false);
    agent3D.updateControls();
    agent3D.render();
  }
  requestAnimationFrame(animate);
}
```

---

## 🔄 Sequence Diagram (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant App as Application / UI
    participant Agent as CharacterAnimationsAgent
    participant IDB as IndexedDB (GlbViewerDB)
    participant Three as Three.js Scene / Mixer

    App->>Agent: new CharacterAnimationsAgent(container)
    Agent->>Three: Creates Scene, Camera, Renderer, Lights & Controls
    App->>Agent: initDB() & saveModelInDB(id, name, blob)
    Agent->>IDB: Stores Blob in "models" objectStore
    App->>Agent: getModelBlobFromDB(id)
    Agent->>IDB: get(id) -> GLTFLoader.load(blobURL)
    Agent-->>App: Returns { gltf, bones[], name }
    App->>Agent: loadNewModelInScene(gltf)
    Agent->>Three: Scales to 1.80m, centers at Y=0 & plays "Idle"
    loop requestAnimationFrame(timestamp)
        App->>Agent: tick(timestamp, useCustomCode)
        Agent->>Three: Updates Mixer or runs customMovementFn()
        App->>Agent: updateControls() & render()
    end
```




==================================================================================================================




---

## 🧍 Gestión de Modelos y Animaciones

### `loadNewModelInScene(gltf, sceneInstance = this.scene)`
Monta un modelo GLTF/GLB en la escena liberando previamente de la GPU las geometrías y materiales del modelo anterior (`dispose()`).
1. Mapea todos los huesos en `this.bones[child.name]`.
2. Escala el personaje para medir exactamente **1.80m** (`targetHeight = 1.80`) y calcula `this.baseHeight` para apoyarlo en `Y = 0`.
3. Crea un `THREE.AnimationMixer`, registra todos los clips en `this.actionsMap` y reproduce `"Idle"` (o el primer clip disponible).
* **Retorna:** `{ animations: Array<string>, default: string } | null`

### `playAnimation(id)`
Realiza una transición suave (`crossFadeTo` de `0.5` segundos) desde la animación activa hacia la animación identificada por `id`.

### `removeCharacter()`
Elimina `this.characterModel` de la escena y libera explícitamente sus `BufferGeometry` y `Material` de la memoria WebGL.

### `resetModelTransform()`
Restaura la rotación del personaje a `(0, 0, 0)` y restablece su altura a `this.baseHeight`.

---

## 🤖 Ejecución Procedural e Inteligencia Artificial

### `compileCustomCode(userCode)`
Compila dinámicamente una cadena de código JavaScript proporcionada por el usuario o generada por una IA en una función ejecutable con la firma:
```javascript
(model, bones, time, delta, baseHeight, THREE) => { /* userCode */ }
```
* **Retorna:** `boolean` (`true` si compiló correctamente o si estaba vacío; `false` si hubo error de sintaxis).

### `tick(timestamp, useCustomCode)`
Método principal que debe invocarse dentro del bucle `requestAnimationFrame`.
* Si `useCustomCode` es `true`, ejecuta `this.customMovementFn` pasando el tiempo relativo desde que se activó el modo procedural (`customTime`). Si ocurre un error en tiempo de ejecución, desactiva la función y retorna `false`.
* Si `useCustomCode` es `false`, actualiza el `AnimationMixer` estándar con `delta`.

### `executeAIData(dataAI, characterGLTF = null)`
Interpreta comandos JSON estructurados generados por un agente de IA para interpolar rotaciones o posiciones de huesos individuales mediante `TWEEN.Tween` (`Easing.Cubic.Out`).
* **Estructura esperada de `dataAI`:**
  ```json
  {
    "actions": [
      { "bone": "mixamorigHead", "eje": "y", "rotation": 0.5, "duracion": 800 },
      { "bone": "mixamorigHips", "eje": "y", "position": 1.1, "duracion": 500 }
    ]
  }
  ```

---

## 🦴 Depuración Visual de Huesos (`remarkBone`)

### `remarkBone(boneName = 'none')`
Resalta visualmente la jerarquía ósea sobre el modelo renderizado compensando la escala mundial del *rig* (`1 / boneWorldScale`):
* `'none'` o vacío: Oculta todos los marcadores y líneas.
* `'all'`: Clona el marcador rojo (`SphereGeometry` + `AxesHelper`) en cada hueso del modelo y traza líneas rojas (`THREE.Line`) hacia todos sus huesos hijos.
* `'<nombreDelHueso>'`: Resalta únicamente el hueso especificado y sus conexiones directas con huesos hijos.

---

## 🖼 Ciclo de Renderizado y Utilidades

| Método | Descripción |
| :--- | :--- |
| `updateControls()` | Actualiza la amortiguación (*damping*) de `OrbitControls`. |
| `render()` | Ejecuta `this.renderer.render(this.scene, this.camera)`. |
| `resize(w, h)` | Actualiza la relación de aspecto de la cámara y el tamaño del *canvas* WebGL. |

---

## 🚀 Ejemplo de Integración Completo

```javascript
import CharacterAnimationsAgent from './CharacterAnimationsAgent.js';

const container = document.getElementById('canvas-3d');
const agent3D = new CharacterAnimationsAgent(container);

async function initViewer(glbBlob) {
  // 1. Inicializar IndexedDB y guardar modelo
  await agent3D.initDB();
  await agent3D.saveModelInDB('avatar-1', 'AsistenteVirtual.glb', glbBlob);

  // 2. Recuperar modelo y lista de huesos para el contexto de la IA
  const { gltf, bones } = await agent3D.getModelBlobFromDB('avatar-1');
  console.log('Huesos disponibles:', bones);

  // 3. Cargar en escena y obtener animaciones
  const { animations, default: defaultAnim } = agent3D.loadNewModelInScene(gltf);

  // 4. Bucle de animación
  function animate(timestamp) {
    requestAnimationFrame(animate);
    agent3D.tick(timestamp, false);
    agent3D.updateControls();
    agent3D.render();
  }
  requestAnimationFrame(animate);
}
```

---

## 🔄 Diagrama de Secuencia (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant App as Aplicación / UI
    participant Agent as CharacterAnimationsAgent
    participant IDB as IndexedDB (GlbViewerDB)
    participant Three as Three.js Scene / Mixer

    App->>Agent: new CharacterAnimationsAgent(container)
    Agent->>Three: Crea Scene, Camera, Renderer, Lights y Controls
    App->>Agent: initDB() & saveModelInDB(id, name, blob)
    Agent->>IDB: Almacena Blob en objectStore "models"
    App->>Agent: getModelBlobFromDB(id)
    Agent->>IDB: get(id) -> GLTFLoader.load(blobURL)
    Agent-->>App: Retorna { gltf, bones[], name }
    App->>Agent: loadNewModelInScene(gltf)
    Agent->>Three: Escala a 1.80m, centra en Y=0 y reproduce "Idle"
    loop requestAnimationFrame(timestamp)
        App->>Agent: tick(timestamp, useCustomCode)
        Agent->>Three: Actualiza Mixer o ejecuta customMovementFn()
        App->>Agent: updateControls() & render()
    end
```
---

## 🧍 Gestión de Modelos y Animaciones

### `loadNewModelInScene(gltf, sceneInstance = this.scene)`
Monta un modelo GLTF/GLB en la escena liberando previamente de la GPU las geometrías y materiales del modelo anterior (`dispose()`).
1. Mapea todos los huesos en `this.bones[child.name]`.
2. Escala el personaje para medir exactamente **1.80m** (`targetHeight = 1.80`) y calcula `this.baseHeight` para apoyarlo en `Y = 0`.
3. Crea un `THREE.AnimationMixer`, registra todos los clips en `this.actionsMap` y reproduce `"Idle"` (o el primer clip disponible).
* **Retorna:** `{ animations: Array<string>, default: string } | null`

### `playAnimation(id)`
Realiza una transición suave (`crossFadeTo` de `0.5` segundos) desde la animación activa hacia la animación identificada por `id`.

### `removeCharacter()`
Elimina `this.characterModel` de la escena y libera explícitamente sus `BufferGeometry` y `Material` de la memoria WebGL.

### `resetModelTransform()`
Restaura la rotación del personaje a `(0, 0, 0)` y restablece su altura a `this.baseHeight`.

---

## 🤖 Ejecución Procedural e Inteligencia Artificial

### `compileCustomCode(userCode)`
Compila dinámicamente una cadena de código JavaScript proporcionada por el usuario o generada por una IA en una función ejecutable con la firma:
```javascript
(model, bones, time, delta, baseHeight, THREE) => { /* userCode */ }
```
* **Retorna:** `boolean` (`true` si compiló correctamente o si estaba vacío; `false` si hubo error de sintaxis).

### `tick(timestamp, useCustomCode)`
Método principal que debe invocarse dentro del bucle `requestAnimationFrame`.
* Si `useCustomCode` es `true`, ejecuta `this.customMovementFn` pasando el tiempo relativo desde que se activó el modo procedural (`customTime`). Si ocurre un error en tiempo de ejecución, desactiva la función y retorna `false`.
* Si `useCustomCode` es `false`, actualiza el `AnimationMixer` estándar con `delta`.

### `executeAIData(dataAI, characterGLTF = null)`
Interpreta comandos JSON estructurados generados por un agente de IA para interpolar rotaciones o posiciones de huesos individuales mediante `TWEEN.Tween` (`Easing.Cubic.Out`).
* **Estructura esperada de `dataAI`:**
  ```json
  {
    "actions": [
      { "bone": "mixamorigHead", "eje": "y", "rotation": 0.5, "duracion": 800 },
      { "bone": "mixamorigHips", "eje": "y", "position": 1.1, "duracion": 500 }
    ]
  }
  ```

---

## 🦴 Depuración Visual de Huesos (`remarkBone`)

### `remarkBone(boneName = 'none')`
Resalta visualmente la jerarquía ósea sobre el modelo renderizado compensando la escala mundial del *rig* (`1 / boneWorldScale`):
* `'none'` o vacío: Oculta todos los marcadores y líneas.
* `'all'`: Clona el marcador rojo (`SphereGeometry` + `AxesHelper`) en cada hueso del modelo y traza líneas rojas (`THREE.Line`) hacia todos sus huesos hijos.
* `'<nombreDelHueso>'`: Resalta únicamente el hueso especificado y sus conexiones directas con huesos hijos.

---

## 🖼 Ciclo de Renderizado y Utilidades

| Método | Descripción |
| :--- | :--- |
| `updateControls()` | Actualiza la amortiguación (*damping*) de `OrbitControls`. |
| `render()` | Ejecuta `this.renderer.render(this.scene, this.camera)`. |
| `resize(w, h)` | Actualiza la relación de aspecto de la cámara y el tamaño del *canvas* WebGL. |

---

## 🚀 Ejemplo de Integración Completo

```javascript
import CharacterAnimationsAgent from './CharacterAnimationsAgent.js';

const container = document.getElementById('canvas-3d');
const agent3D = new CharacterAnimationsAgent(container);

async function initViewer(glbBlob) {
  // 1. Inicializar IndexedDB y guardar modelo
  await agent3D.initDB();
  await agent3D.saveModelInDB('avatar-1', 'AsistenteVirtual.glb', glbBlob);

  // 2. Recuperar modelo y lista de huesos para el contexto de la IA
  const { gltf, bones } = await agent3D.getModelBlobFromDB('avatar-1');
  console.log('Huesos disponibles:', bones);

  // 3. Cargar en escena y obtener animaciones
  const { animations, default: defaultAnim } = agent3D.loadNewModelInScene(gltf);

  // 4. Bucle de animación
  function animate(timestamp) {
    requestAnimationFrame(animate);
    agent3D.tick(timestamp, false);
    agent3D.updateControls();
    agent3D.render();
  }
  requestAnimationFrame(animate);
}
```

---

## 🔄 Diagrama de Secuencia (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    participant App as Aplicación / UI
    participant Agent as CharacterAnimationsAgent
    participant IDB as IndexedDB (GlbViewerDB)
    participant Three as Three.js Scene / Mixer

    App->>Agent: new CharacterAnimationsAgent(container)
    Agent->>Three: Crea Scene, Camera, Renderer, Lights y Controls
    App->>Agent: initDB() & saveModelInDB(id, name, blob)
    Agent->>IDB: Almacena Blob en objectStore "models"
    App->>Agent: getModelBlobFromDB(id)
    Agent->>IDB: get(id) -> GLTFLoader.load(blobURL)
    Agent-->>App: Retorna { gltf, bones[], name }
    App->>Agent: loadNewModelInScene(gltf)
    Agent->>Three: Escala a 1.80m, centra en Y=0 y reproduce "Idle"
    loop requestAnimationFrame(timestamp)
        App->>Agent: tick(timestamp, useCustomCode)
        Agent->>Three: Actualiza Mixer o ejecuta customMovementFn()
        App->>Agent: updateControls() & render()
    end
```
