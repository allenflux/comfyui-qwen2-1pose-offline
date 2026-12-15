# Qwen 2.1 Pose

简体中文 · [English](README.en.md)

## 简介

按姿态参考图的宽高比和目标面积计算对齐指定倍数的画布尺寸。

**主要功能**

- 根据参考图比例和目标像素面积计算宽高
- 用 `multiple` 指定宽高对齐倍数
- 另有照片工具可调整高光、纹理与颗粒

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>按姿态图比例计算画布尺寸</summary>

根据姿态参考图的宽高比和目标像素面积计算画布尺寸。设置宽高需要对齐的倍数后，可直接将两个整数输出接到下游尺寸参数。

相关节点　[自动计算姿势画布尺寸 / Auto Pose Canvas Size](#node-2)

![按姿态图比例计算画布尺寸](docs-cn/art/workflow.svg)

![自动计算姿势画布尺寸 / Auto Pose Canvas Size 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>按像素面积计算画布宽度</summary>

根据方形参考图和 `262144` 像素的目标面积计算宽度，按 `32` 的倍数对齐。

示例节点　[自动计算姿势画布尺寸 / Auto Pose Canvas Size](#node-2)

![按像素面积计算画布宽度](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

[按像素面积计算画布宽度 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/079-pose-canvas.json)

预览文本应包含 `512`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-qwen2-1pose-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `自动计算姿势画布尺寸 / Auto Pose Canvas Size`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>真实感去油 / Photo De-Oil</summary>

工作流标识 `PhotoDeOil`　·　菜单 `image/postprocessing`

![真实感去油 / Photo De-Oil · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `specular_rolloff` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `desaturate` | `FLOAT` | 0.0 ～ 0.5 |
| 必填 | `matte_lift` | `FLOAT` | 0.0 ～ 0.1 |
| 必填 | `contrast_relax` | `FLOAT` | 0.0 ～ 0.35 |
| 必填 | `micro_texture` | `FLOAT` | 0.0 ～ 0.8 |
| 必填 | `film_grain` | `FLOAT` | 0.0 ～ 0.1 |
| 必填 | `chroma_grain` | `FLOAT` | 0.0 ～ 0.04 |
| 必填 | `optical_softness` | `FLOAT` | 0.0 ～ 0.5 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

</details>

<a name="node-2"></a>

<details>
<summary>自动计算姿势画布尺寸 / Auto Pose Canvas Size</summary>

工作流标识 `AutoPoseCanvasSize`　·　菜单 `image/transform`

![自动计算姿势画布尺寸 / Auto Pose Canvas Size · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_area` | `INT` | 262144 ～ 4194304 |
| 必填 | `multiple` | `INT` | 8 ～ 128 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-qwen2-1pose-offline

Offline-ready, memory-guarded repackaging of [comfyui-qwen2.1pose](https://github.com/lufei-monkey/comfyui-qwen2.1pose.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
