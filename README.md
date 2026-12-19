# 3D on the web and mobile

How 3D and augmented reality work in browsers and phones, and what I have learned building with them.

![130,000+ blocks displayed in a browser; 0 app installs to view products in AR; No LiDAR 3D scans with a regular phone](metrics.svg)

**My experience:** I built an interactive 3D product viewer with augmented reality, a browser editor that displays more than 130,000 blocks, and an Android app that scans objects and rooms with a regular camera (in development).

**Stack:** Three.js, React Three Fiber, WebGL, Next.js, Java, ARCore

## How it usually fits together

```mermaid
flowchart LR
  S[3D model or scan] --> O[Optimize]
  O --> W[Browser viewer]
  O --> A[AR on the phone]
  O --> P[3D printing file]
```

## Examples

**From a 3D model to blocks, in the browser**

![A 3D character next to its version made of blocks](voxel-editor.jpg)

**Point cloud scanned with a regular phone**

![Colored point cloud of a scanned object](point-cloud.jpg)

## The main pieces
- **GLB:** a common format for 3D on the web. iPhones use USDZ for their built-in AR viewer.
- **Draw calls:** each separate object costs time to draw. Instancing draws many copies of a shape at once.

## How a device measures depth

A photo is flat. To scan something in 3D, the device needs the distance to each point.

| Method | How it works | Strong | Weak |
|---|---|---|---|
| LiDAR | Sends laser light and measures how long it takes to return | Works in the dark and on plain walls | Needs a sensor that few phones have |
| Depth from motion | Compares camera images taken from different positions | Works on a regular phone | Needs light, texture and movement |
| Photogrammetry | Compares many photos after taking them | Fine detail | Slow, and not live |

**How LiDAR gets the distance:** light travels about 30 cm per nanosecond. The sensor measures the round trip, so `distance = speed of light x time / 2`. A wall 3 m away returns the light in about 20 nanoseconds.

**From distances to a 3D model:**

```mermaid
flowchart LR
  D[Distance of each pixel] --> P[Points in space]
  C[Position of the phone] --> P
  P --> F[Combine many views]
  F --> M[Surface made of triangles]
```

1. Each pixel with a distance becomes a point in space.
2. The phone tracks its own position, so points from different moments land in the same place.
3. Space is divided into small cubes, called **voxels**. Each one averages the readings that fall inside it, which removes noise.
4. The cubes become a surface, or **mesh**, that can be drawn and measured.

Glass, mirrors and very shiny objects are hard for all three methods, because light passes through them or bounces away. For depth from motion, [Google recommends](https://developers.google.com/ar/develop/depth) staying between half a meter and five meters from the scene.

## How to show 3D on the web without slowing it down

A web page has about 16 milliseconds to draw each frame at 60 frames per second. First find what is slow, then choose the fix:

| Problem | Fix |
|---|---|
| Thousands of equal objects | `InstancedMesh`: one draw call for all of them |
| Many small, different objects | Merge the ones that share a material |
| The file takes long to download | Compress the geometry with Meshopt or Draco |
| Textures fill the graphics memory | Make them smaller, or use KTX2, which stays compressed in memory |
| Too many triangles | Simplify the model, or use a simpler version when it is far away |
| Blocks hidden inside other blocks | Don't create the faces that nobody can see |
| The page uses the GPU while nothing moves | Draw only when something changes |
| Slow on phones with sharp screens | Limit the pixel ratio to 2 |
| Memory grows after each model | Call `dispose()` on geometry, materials and textures |

In Three.js, `renderer.info.render` shows the draw calls and triangles of the last frame. It is the first place to look.

One command can do a large part of the work:

```bash
npx @gltf-transform/cli optimize model.glb model-web.glb --compress meshopt --texture-compress webp --simplify false
```

I ran it on a 3D car generated with AI on my computer. The file went from **27.3 MB to 5.2 MB** with the same 892,532 triangles.

## What I have learned
- Test on an ordinary phone from the first week. A fast computer hides performance problems.
- Free geometry, materials and textures when they are no longer used, or memory keeps growing.
- Converting between 3D formats can lose animations or materials, so check every result.
- Depth from a regular camera is noisy. Treat measurements as estimates and say so.

## Common choices

| Option | Good for |
|---|---|
| `<model-viewer>` | Showing one product, with AR, in a few lines of HTML |
| Three.js | Full control over the scene |
| React Three Fiber | Three.js inside a React app |
| ARCore | Native Android apps that need depth or motion tracking |

## Start a project with this stack

```bash
npm create vite@latest my-3d-app -- --template react-ts
cd my-3d-app
npm install three @react-three/fiber @react-three/drei
npm install -D @types/three
```

Draw 10,000 blocks in a single draw call, in `src/App.tsx`:

```tsx
import { useLayoutEffect, useRef } from "react";
import { Canvas } from "@react-three/fiber";
import { OrbitControls } from "@react-three/drei";
import * as THREE from "three";

const SIDE = 100;

function Blocks() {
  const mesh = useRef<THREE.InstancedMesh>(null!);

  useLayoutEffect(() => {
    const position = new THREE.Matrix4();
    for (let i = 0; i < SIDE * SIDE; i++) {
      const x = i % SIDE;
      const z = Math.floor(i / SIDE);
      position.setPosition(x - SIDE / 2, Math.sin(x / 6) * Math.cos(z / 6) * 4, z - SIDE / 2);
      mesh.current.setMatrixAt(i, position);
    }
    mesh.current.instanceMatrix.needsUpdate = true;
    mesh.current.computeBoundingSphere();
  }, []);

  return (
    <instancedMesh ref={mesh} args={[undefined, undefined, SIDE * SIDE]}>
      <boxGeometry />
      <meshStandardMaterial color="#4493f8" />
    </instancedMesh>
  );
}

export default function App() {
  return (
    <div style={{ height: "100vh" }}>
      <Canvas camera={{ position: [60, 50, 60] }}>
        <ambientLight intensity={0.6} />
        <directionalLight position={[20, 40, 10]} intensity={2} />
        <Blocks />
        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

## Related projects
- [local-image-to-3d](https://github.com/FulkiDevOps/local-image-to-3d): create 3D models from a photo on your own computer.
- [blender-to-threejs](https://github.com/FulkiDevOps/blender-to-threejs): animate a model and show it on a web page.

## Learn more
- [Three.js manual](https://threejs.org/manual/)
- [React Three Fiber: introduction](https://r3f.docs.pmnd.rs/getting-started/introduction)
- [React Three Fiber: performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance)
- [glTF Transform](https://gltf-transform.dev/cli)
- [model-viewer](https://modelviewer.dev/)
- [ARCore: depth](https://developers.google.com/ar/develop/java/depth/developer-guide)

---
These are general notes from my own experience. The projects behind them are private, so there is no client code, data or names here. More about my work: [matias-pozzi.dev](https://matias-pozzi.dev)
