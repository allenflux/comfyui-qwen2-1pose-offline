# Qwen 2.1 Pose

[简体中文](README.md) · English

## About

Calculate canvas dimensions from a pose reference, target pixel count, and alignment multiple. A separate node adjusts highlights and skin texture.

**Features**

- Derive dimensions from a reference aspect ratio and target pixel count
- Align both dimensions to a chosen `multiple`
- Adjust highlights, texture, and grain with a separate photo tool

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Size the canvas from a pose reference</summary>

1. Load the pose reference.
2. Choose a target pixel count.
3. Set the alignment multiple.
4. Read the aspect-matched dimensions.

Nodes · [自动计算姿势画布尺寸 / Auto Pose Canvas Size](#node-2)

![Size the canvas from a pose reference (Chinese diagram)](docs-cn/art/workflow.svg)

![自动计算姿势画布尺寸 / Auto Pose Canvas Size wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Calculate canvas width from pixel area</summary>

Calculate the width for a square reference and a target area of `262144` pixels, aligned to a multiple of `32`.

Example node · [自动计算姿势画布尺寸 / Auto Pose Canvas Size](#node-2)

![Calculate canvas width from pixel area](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

[Calculate canvas width from pixel area · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/079-pose-canvas.json)

The preview should contain `512`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-qwen2-1pose-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `自动计算姿势画布尺寸 / Auto Pose Canvas Size`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>真实感去油 / Photo De-Oil</summary>

Workflow ID `PhotoDeOil` · Menu `image/postprocessing`

![真实感去油 / Photo De-Oil · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `specular_rolloff` | `FLOAT` | 0.0 to 1.0 |
| Required | `desaturate` | `FLOAT` | 0.0 to 0.5 |
| Required | `matte_lift` | `FLOAT` | 0.0 to 0.1 |
| Required | `contrast_relax` | `FLOAT` | 0.0 to 0.35 |
| Required | `micro_texture` | `FLOAT` | 0.0 to 0.8 |
| Required | `film_grain` | `FLOAT` | 0.0 to 0.1 |
| Required | `chroma_grain` | `FLOAT` | 0.0 to 0.04 |
| Required | `optical_softness` | `FLOAT` | 0.0 to 0.5 |
| Required | `seed` | `INT` | Integer |
| Output 1 | `image` | `IMAGE` | Image batch |

</details>

<a name="node-2"></a>

<details>
<summary>自动计算姿势画布尺寸 / Auto Pose Canvas Size</summary>

Workflow ID `AutoPoseCanvasSize` · Menu `image/transform`

![自动计算姿势画布尺寸 / Auto Pose Canvas Size · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `target_area` | `INT` | 262144 to 4194304 |
| Required | `multiple` | `INT` | 8 to 128 |
| Output 1 | `width` | `INT` | Integer |
| Output 2 | `height` | `INT` | Integer |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
