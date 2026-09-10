# maimai Chart Studio Wiki

[English Home](Home-English) | 中文首页

当前公开版本为 **1.1.0**。本项目从音乐音频、BPM、游戏版本和目标定数生成 maimai DX Simai 谱面。生成器负责提出谱面，CUDA Harness 负责候选与整谱检查；只有完整通过并完成 Simai 等价回读的谱面才会发布。

1.1.0 的主要变化包括：

- BASIC / ADVANCED 使用轻量 V4 联合采样；EXPERT / MASTER / Re:MASTER 使用 joint WHAT + relational WHERE。
- `no allowed factor ids` 不再直接失败，而进入有界 resume 重采样。
- 自动歌曲 ID 使用跨进程锁，多 Studio 实例不会重复分配。
- 新音频会清空上一首的封面与 BGA；素材支持固定尺寸拖放区、清空与本地预览。
- BGA 预览改为 FFmpeg 提取静态帧；带音轨 MP4 可一次作为音乐与 BGA 导入，发布时拆成真实 320 kbps `track.mp3` 与仅视频流 `pv.mp4`。
- 音频试听统一使用 320 kbps MP3 缓存代理；最终 `track.mp3` 复用同一缓存，避免重复转码。
- FFmpeg 已随发布包内置；MiaCode 与 MajdataViewX 作为两个独立外部预览入口。
- WHEN 对首小节异常空白和真实尾部 fade 增加边界校准，中间段仍由模型决定。
- MaiMuriDX 的同 pad Hold/Tap/Touch 叠键边界已前移到候选采样；resume 冻结已验证前缀并复用缓存，不再无谓重算大半首。

## 导航

- [安装与运行](安装与运行)
- [架构与工作流](架构与工作流)
- [限制与故障排查](限制与故障排查)
- [English Home](Home-English)

自研源码采用 Apache-2.0。MERT 模型材料采用 CC BY-NC 4.0，因此包含权重的分发仅限非商业用途。