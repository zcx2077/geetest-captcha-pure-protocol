# GeeTest 纯协议与识别（v4 图标点选 / v3 文字点选）

> 极验 GeeTest v4 图标点选与 v3 文字点选的纯协议实现和本地识别：不依赖浏览器，不依赖 JS 引擎；协议层自写，识别层用 OpenCV / 本地模型。

**关键词 / Keywords**：`GeeTest` · `极验` · `极验 v4` · `极验 v3` · `图标点选` · `文字点选` · `点选验证码` · `icon click` · `word click` · `click captcha` · `click_w` · `OpenCV` · `模板匹配` · `NCC` · `各向异性拉伸` · `pure Python`

## 如果你正在遇到这些问题

- v4 `load` / `verify` 返回 `forbidden`，或者 `fail_count` 一直增加
- 图标点选的 NCC 分数很低，总落到暗背景 / 空背景伪峰
- 图标不是等比缩放，横向或纵向被拉伸，模板匹配对不上
- 同一站点有时出 v4 图标，有时出 v3 文字，不知道入口怎么分
- 文字点选的提示字数会变（2–4 个），提交坐标顺序不对
- 下图后马上提交就失败，不知道要不要等、要等多久

## 做了什么

### GeeTest v4 图标点选

- 自己实现 `load → 构造 w → verify` 的纯协议链路（AES + RSA 封装、PoW / payload / process_token 拼接）。
- 识别部分纯 OpenCV：高斯平滑 → LAB 分通道归一化互相关 → 多尺度多角度粗搜 → 局部精修 → 各向异性拉伸救援 → 前景 IoU 伪峰惩罚 → 三选一全局指派。
- 发现题目里的图标不是等比缩放，而是横向 / 纵向约 0.7–1.55 倍随机拉伸；加入各向异性搜索后，边界样本明显改善。
- 用业务返回的 `status` / `data.result` / `fail_count` 区分坐标错误与风控 `forbidden`。

### GeeTest v3 文字点选

- 自己实现 v3 的 `gettype / get / ajax` 协议和 `click_w` 加密。
- 识别用本地模型按提示顺序输出坐标，兼容 2–4 个提示字，并处理候选字中的干扰项。
- 处理同站点 v4 / v3 入口差异（cookie 对 `pre` 返回题型的影响）、旧接口和降级路径。
- 下图后保留合理提交时间窗口，避免过早校验失败。

## 实测结果（真实接口，单发不重试）

| 题型 | 通过率 | 单轮耗时 | 说明 |
|---|---|---|---|
| GeeTest v4 图标点选 | 36/40 = **90%**（最优单批 19/20 = 95%；离线人工核验 47/48 ≈ 97.9%） | ~3.2s | 纯 OpenCV，无训练模型；换干净出口补测 15/15 |
| GeeTest v3 文字点选 | 13/13 = **100%** | ~2.9s | 协议全自写，本地识别；k=2/3/4 均覆盖 |

## 已知边界

- 图标点选失败主要集中在低对比度、极端拉伸和同类近义诱饵；纯模板匹配继续往上提，需要小模型重排或分割。
- 高频请求会触发 `forbidden` 风控，与坐标是否正确无关；换出口或降低频率可恢复。
- 文字点选的本地识别依赖模型，协议层完全自写；不同题型的识别成本不同。
- 这里只记录思路与指标，不公开核心实现代码、密钥、接口参数和可直接复用的成品。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：GeeTest v3 / v4 协议差异、图标各向异性匹配、文字点选识别、失败样本分析
- 不公开：核心实现代码、密钥、接口参数、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Pure protocol implementations and local recognition for GeeTest v4 icon click and v3 word click — no browser and no JS engine. Protocol layer is self-implemented; recognition uses OpenCV / a local model.

**Keywords**: `GeeTest` · `GeeTest v4` · `GeeTest v3` · `icon click` · `word click` · `click captcha` · `click_w` · `OpenCV` · `template matching` · `NCC` · `anisotropic stretch` · `pure Python`

### Problems this work addresses

- v4 `load` / `verify` returns `forbidden`, or `fail_count` keeps increasing
- Icon matching scores are low and keep landing on dark / empty background false peaks
- Icons are not uniformly scaled — they are stretched horizontally or vertically and templates do not match
- The same site sometimes serves v4 icon click and sometimes v3 word click, with unclear entry differences
- The number of prompt characters in word click varies (2–4) and coordinates are submitted in the wrong order
- Submitting immediately after downloading the image fails; unclear whether to wait and for how long

### What I did

#### GeeTest v4 icon click

- Implemented the `load → build w → verify` pure protocol flow (AES + RSA wrapping, PoW / payload / process_token assembly).
- Recognition is pure OpenCV: Gaussian smoothing → per-channel LAB normalized cross-correlation → multi-scale / multi-angle coarse search → local refinement → anisotropic stretch rescue → foreground-IoU false-peak penalty → global 3-way assignment.
- Found that icons are not uniformly scaled but randomly stretched ~0.7–1.55× horizontally / vertically; adding anisotropic search significantly improved borderline cases.
- Used the response fields `status` / `data.result` / `fail_count` to separate wrong coordinates from `forbidden` risk control.

#### GeeTest v3 word click

- Implemented the v3 `gettype / get / ajax` protocol and `click_w` encryption.
- Recognition uses a local model to output coordinates in prompt order, supporting 2–4 prompt characters and handling distractor characters.
- Handled v4 / v3 entry differences on the same site (cookie-dependent challenge type in `pre`), legacy endpoints, and downgrade paths.
- Kept a reasonable submission timing window after image download to avoid failing too early.

### Results (real endpoint, single attempt, no retry)

| Challenge type | Pass rate | Per-round time | Notes |
|---|---|---|---|
| GeeTest v4 icon click | 36/40 = **90%** (best batch 19/20 = 95%; offline human-verified 47/48 ≈ 97.9%) | ~3.2s | Pure OpenCV, no trained model; 15/15 on a clean egress |
| GeeTest v3 word click | 13/13 = **100%** | ~2.9s | Self-implemented protocol, local recognition; k=2/3/4 covered |

### Known limits

- Icon click failures are mostly low contrast, extreme stretch, and visually similar decoys; going further with pure template matching needs a small reranking or segmentation model.
- High-frequency requests trigger `forbidden` risk control regardless of coordinate correctness; switching egress or lowering frequency recovers.
- Word click recognition relies on a local model while the protocol layer is fully self-implemented; different challenge types have different recognition costs.
- Only approach and metrics are documented here; core implementation code, keys, endpoint parameters, and ready-to-use end products are not published.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: GeeTest v3 / v4 protocol differences, anisotropic icon matching, word click recognition, failure sample analysis
- Not shared: core implementation code, keys, endpoint parameters, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
