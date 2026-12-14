# qwen2.1pose

按姿态参考图的宽高比和目标面积计算对齐指定倍数的画布尺寸。另有照片质感调整工具，可压低油亮高光，细调肤质纹理和颗粒。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/079-pose-canvas.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入姿态参考图"] --> B["指定目标像素面积"] --> C["设置尺寸对齐倍数"] --> D["取出保持比例的宽高"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-qwen2-1pose-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **真实感去油 / Photo De-Oil**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [真实感去油 / Photo De-Oil](#node-1) | `PhotoDeOil` | 11 / 0 | `IMAGE` |
| [自动计算姿势画布尺寸 / Auto Pose Canvas Size](#node-2) | `AutoPoseCanvasSize` | 3 / 0 | `INT` |

<a name="node-1"></a>

### 真实感去油 / Photo De-Oil

工作流标识 `PhotoDeOil`　·　菜单 `image/postprocessing`

```mermaid
flowchart LR
    N["真实感去油 / Photo De-Oil"]
    A["image · IMAGE<br/>strength · FLOAT<br/>specular_rolloff · FLOAT<br/>desaturate · FLOAT<br/>另有 7 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["自动计算姿势画布尺寸 / Auto Pose Canvas Size"]
    A["image · IMAGE<br/>target_area · INT<br/>multiple · INT"] -->|必填| N
    N -->|输出| Z["width · INT<br/>height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `target_area` | `INT` | 262144 ～ 4194304 |
| 必填 | `multiple` | `INT` | 8 ～ 128 |
| 输出 1 | `width` | `INT` | 整数 |
| 输出 2 | `height` | `INT` | 整数 |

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
