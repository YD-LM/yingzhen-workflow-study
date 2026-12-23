<div align="center">

# 🎬 映帧 · ComfyUI 图像生成实测与提示词对照

**基于固定种子与受控变量的 Krea 2 Turbo 异机适配验证、A/B 对照与可复现工作流档案**

![ComfyUI](https://img.shields.io/badge/ComfyUI-0.42.1-00A8E8?style=flat-square)
![Model](https://img.shields.io/badge/Model-Krea_2_Turbo_NVFP4-6F42C1?style=flat-square)
![Encoder](https://img.shields.io/badge/Encoder-Qwen3--VL_4B_FP8-2EA043?style=flat-square)
![Hardware](https://img.shields.io/badge/GPU-RTX_4070_Laptop_8GB-76B900?style=flat-square&logo=nvidia&logoColor=white)

</div>

> 一句话概括：**不只展示“好看的图”，更完整保留真实运行环境、实际 API JSON、模型量化偏差、耗时/显存峰值和失败观察**，让每一轮 Prompt 迭代都可追溯、可复核。

---

## 📊 首轮实测性能与显存基准

以下数据直接读取自本仓库 [`results.json`](results.json)（RTX 4070 Laptop GPU，总显存 `8188 MiB`，`--lowvram` 启动，`nvidia-smi` ~1Hz 轮询观测峰值）：

![映帧 Krea 2 Turbo NVFP4 首轮实测耗时与显存峰值](assets/benchmark-summary.png)

| 案例 | 分辨率 | 步数 / CFG / 采样 | 耗时 | 整卡峰值显存 | 核心验证点 |
| --- | --- | --- | ---: | ---: | --- |
| `01 · 棱镜流光` | `2048 × 1152` | 8 / 1 / Euler Simple | `90.91 s` | `7251 MiB` | 近侧眼睛完整度、玻璃厚度与局部色散 |
| `03 · 放映余晖` | `2048 × 1152` | 8 / 1 / Euler Simple | `89.13 s` | `7533 MiB` | 侧脸枕臂受力、暗场眼神、亮黑袖与红绒区分 |
| `05A · 晴窗剪影（基础反光）` | `1152 × 2048` | 8 / 1 / Euler Simple | `90.20 s` | `7149 MiB` | 双眼清晰度、镜框投影与大块掌影 |
| `05B · 晴窗剪影（边角反光）` | `1152 × 2048` | 8 / 1 / Euler Simple | `88.37 s` | `7317 MiB` | 同种子单变量对照：精细镜片反光句 |

---

## 🖼️ 生成效果与 A/B 对照

### 01 · 棱镜流光（16:9）& 03 · 放映余晖（16:9）

| 01 · 棱镜流光 | 03 · 放映余晖 |
| --- | --- |
| ![首轮棱镜流光生成结果](assets/result-01.jpg) | ![首轮放映余晖生成结果](assets/result-03.jpg) |

### 05A vs 05B · 晴窗剪影（9:16 同种子单变量对照）

相同 seed（`20391214`）、相同模型与采样参数，**仅修改一句镜片反光描述**：

| 05A · 基础反光 | 05B · 镜片边缘反光 |
| --- | --- |
| ![05A 基础反光](assets/05A.jpg) | ![05B 镜片边缘反光](assets/05B.jpg) |

- **05A 原句**：`Sunlight reflects off the clear lenses of her black-framed glasses.`
- **05B 原句**：`One thin white reflection follows the outside corner of the lens, leaving both pupils clearly visible.`
- **客观结论**：两版眼睛和瞳孔均清晰，可见度**持平**。05B 的遮阳手势稍接近横向目标，但手指间窄亮带与精细镜片高光仍不稳定；单固定 seed 适合首轮筛查，不能单独证明该句普遍有效。

### 参考图与实测图并排对照页（`compare.html`）

![参考图与实测图并排对照预览](assets/compare-preview.jpg)

---

## ⚠️ 实际模型偏差与诚实记录

> 工程实测里，**如实记录偏差比“宣称复现”更重要**。

- 测试包指定的 `krea2_turbo_fp8_scaled.safetensors` 与 `krea2_raw_fp8_scaled.safetensors` 在实测机器上缺失；
- 本轮在运行副本中将 `UNETLoader` 切换为本机可用的 **`krea2_turbo_nvfp4.safetensors`**，原始工作流与提示词均未篡改；
- 因此本仓库图像与耗时仅代表 **Turbo NVFP4 适配结果**，不宣称严格复现 Turbo FP8；RAW FP8 未测；
- ComfyUI `/object_info` 中未安装 `K2EditorialBuilder` 插件节点，对应功能未测。

---

## 🛠️ 技术栈

`ComfyUI 0.42.1` · `Krea 2 Turbo NVFP4` · `Qwen3-VL 4B FP8` · `Qwen Image VAE` · `KSampler (Euler / Simple)` · `JSON API Workflow` · `HTML / CSS`

---

## 📁 目录结构（已规范化整理）

```text
.
├── assets/                   # README 展示图、参考缩略图与实测基准图
├── workflows/                # 实际提交的 ComfyUI API JSON 与 05B 网页导出工作流
├── prompts/                  # 四组实际使用的英文原稿 Prompt（01 / 03 / 05A / 05B）
├── outputs/                  # 四张原始生成 PNG（SHA-256 记录于 results.json）
├── references/               # 三张原始参考图
├── reports/
│   ├── first-round-report.md # 十维度逐项观察记录、A/B 结论与网页功能实测
│   └── environment-notes.txt # 运行环境与模型权重替换说明
├── compare.html              # 本地参考图 vs 实测图并排对照页
└── results.json              # seed、分辨率、节点配置、耗时、显存峰值与 SHA-256
```

---

## 👤 我的工作与迭代方法

- 独立完成异机部署适配、4 组固定种子实测、每秒显存轮询记录与输出 SHA-256 校验。
- 按 10 个视觉维度逐张复核成图，产出下一轮优先验证的英文改写句（详见 [`reports/first-round-report.md`](reports/first-round-report.md)）。
- 实测验证网页端“一键生成 / 逐项定制 / 图片参考主色提取 / 英文原稿识别 / 工作流导出” 5 项链路。

### 📝 迭代记录

| 阶段 | 说明 |
| --- | --- |
| `2026-12-22` · 初次归档 | 上传四组生成图、参考图、Prompt、API 工作流与首轮实测报告，明确标注 NVFP4 量化偏差 |
| `2026-12-23` · 结构整理与可视化 | 将根目录混杂文件归类到 `workflows/`、`prompts/`、`outputs/`、`references/`、`reports/`，更新 `results.json` 与 `compare.html` 路径，新增耗时/显存基准图与面试官可读 README |

### 下一步计划

- 在多组固定 seed 下复测 05A / 05B 的镜片反光控制稳定性。
- 补测 Turbo FP8 / RAW FP8 原指定权重与 `K2EditorialBuilder` 节点差异。
