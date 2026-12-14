<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Qwen 2.1 Pose · 按姿态参考图的比例计算对齐后的画布尺寸"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/079-pose-canvas.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

按姿态参考图的宽高比和目标面积计算对齐指定倍数的画布尺寸。另有照片质感调整工具，可压低油亮高光，细调肤质纹理和颗粒。

## 使用示例

![载入姿态参考图 → 指定目标像素面积 → 设置尺寸对齐倍数 → 取出保持比例的宽高](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-qwen2-1pose-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **真实感去油 / Photo De-Oil**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [真实感去油 / Photo De-Oil](#node-1) | `PhotoDeOil` | 11 / 0 | `IMAGE` |
| [自动计算姿势画布尺寸 / Auto Pose Canvas Size](#node-2) | `AutoPoseCanvasSize` | 3 / 0 | `INT` |

<a name="node-1"></a>

### 真实感去油 / Photo De-Oil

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

<a name="node-2"></a>

### 自动计算姿势画布尺寸 / Auto Pose Canvas Size

工作流标识 `AutoPoseCanvasSize`　·　菜单 `image/transform`

![自动计算姿势画布尺寸 / Auto Pose Canvas Size · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_area` | `INT` | 262144 ～ 4194304 |
| 必填 | `multiple` | `INT` | 8 ～ 128 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
