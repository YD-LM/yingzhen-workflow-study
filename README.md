# 映帧 · ComfyUI 图像生成实测与提示词对照

记录 Krea 2 Turbo 图像生成的提示词观察、实际工作流和复核结果。每个案例保留 Prompt、实际提交的 ComfyUI API JSON、参数、生成图和记录说明，方便回看修改过程。

## 技术栈与环境

`ComfyUI 0.42.1` · `Krea 2 Turbo NVFP4` · `Qwen3-VL 4B FP8` · `Qwen Image VAE` · `KSampler` · `Euler / Simple` · `JSON` · `Python`

实测机器为 Windows 笔记本，NVIDIA GeForce RTX 4070 Laptop GPU，显存约 8 GiB。运行时启用了 `--lowvram`。

## 生成结果

### 01 · 棱镜流光 · 16:9

![首轮棱镜流光生成结果](assets/result-01.jpg)

### 03 · 放映余晖 · 16:9

![首轮放映余晖生成结果](assets/result-03.jpg)

### 05A 与 05B · 晴窗剪影 · 9:16

两张图使用相同 seed、模型、尺寸和采样设置，仅更改镜片反光描述。

| 05A 基础反光 | 05B 镜片边缘反光 |
| --- | --- |
| ![05A 基础反光](assets/05A.jpg) | ![05B 镜片边缘反光](assets/05B.jpg) |

记录结果显示两版的眼睛和瞳孔都清楚，眼睛可见度持平。05B 的手势方向稍接近目标，但手指间的细亮线和预期的精细镜片高光仍不稳定。单个固定 seed 适合首轮筛查，不能单独证明某一条描述普遍有效。

## 参数与实际模型说明

四组案例采用 seed `20391214`、8 steps、CFG `1`、`Euler` sampler、`simple` scheduler 和 batch size `1`。01、03 使用 `2048 × 1152`，05A、05B 使用 `1152 × 2048`。每张生成约需 88–91 秒。

测试包指定的 Turbo FP8 与 RAW FP8 权重在实测机器上不可用，所以本轮实际将运行副本切换到 `krea2_turbo_nvfp4.safetensors`。图像和耗时记录代表 Turbo NVFP4 的适配结果，不能用来声称复现了指定的 Turbo FP8。`K2EditorialBuilder` 节点也未安装，因此相关插件能力没有测试。

## 可复核材料

| 文件 | 内容 |
| --- | --- |
| `01-actual-api.json`、`03-actual-api.json`、`05A-actual-api.json`、`05B-actual-api.json` | 四次实际提交到 ComfyUI 的 API 工作流 |
| `01.txt`、`03.txt`、`05A.txt`、`05B.txt` | 每轮实际使用的英文 Prompt |
| `网页导出-05B-映帧.json` | ComfyUI 编辑器导出的 05B 图形工作流 |
| `results.json` | seed、尺寸、节点配置、耗时和 PNG SHA-256 |
| `映帧-首轮实测报告.md` | 四个案例的观察记录、A/B 对照结论及网页功能实测 |
| `环境说明.txt` | 实际模型权重与运行环境偏差说明 |
| `对照.html` | 参考图与生成结果对照页面 |
| `assets/` | README 使用的结果图和参考图 |

## 保留迭代过程

Prompt 沿用四份独立文件保存。修改提示词时先复制成下一轮文件，再用相同 seed 和采样参数提交；在 `results.json` 里补充实际模型、尺寸、提示词文件、耗时和输出校验值。报告继续记录观察点、有效部分、未达成部分和下一轮要验证的文字。对比试验优先一次调整一项内容，并使用多个 seed 复核。

## 本人工作

完成生成结果实测、模型与硬件记录、提示词 A/B 对照、图像逐项观察和网页工作流导出复核。整理轮次资料时保留原始结果，并明确标注实际模型权重偏差。
