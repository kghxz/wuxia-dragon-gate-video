# wuxia-dragon-gate-video

An AI-generated wuxia short video — a desert-dusk scene in the spirit of
*New Dragon Gate Inn*. 10.8 seconds, vertical 720×1280.

## Watch

- [▶ Watch online (player page)](https://kghxz.github.io/wuxia-dragon-gate-video/)
- [Download the video](https://github.com/kghxz/wuxia-dragon-gate-video/raw/refs/heads/main/langge-wuxia-dragon-gate-v2-final.mp4)
- [Video file in this repo](https://github.com/kghxz/wuxia-dragon-gate-video/blob/main/langge-wuxia-dragon-gate-v2-final.mp4)

## How it was made

Generated video tends to drift: faces change between shots, props
duplicate, motion loses weight. This short was built with a
**storyboard-keyframe workflow** designed to keep likeness and action
logic stable:

1. **Lock the reference first** — a fixed character reference (face,
   hairstyle, costume) and a locked setting frame define the look.
   Nothing downstream is allowed to redesign them.
2. **Approve keyframes before generating motion** — six keyframes
   (draw, slash, leap, slide, spin, sheathe) were reviewed and approved
   as stills before any video generation.
3. **Generate segments anchored on single keyframes** — each segment
   starts from one approved keyframe with minimal added camera/head
   movement, because face identity drifts most when the face is small,
   turned, or occluded.
4. **Verify frame by frame** — segments are checked against the
   approved keyframes: same face structure, same small gold hairpin,
   restrained expression, grey-blue dusk with pale orange, exactly one
   sword (empty scabbard once drawn), normal martial-arts speed with
   inertial transitions.
5. **Splice on a measured timeline** — each segment is trimmed to a
   frame-matched splice map (head/tail drift frames removed) and the
   six segments are joined under a single music track, so segment
   timing and musical beats stay where they were measured.

![Storyboard contact sheet — six segments](storyboard-contact-sheet.jpg)

## Specs

- Duration 10.8s · 720×1280 (9:16) · H.264 + AAC
- Single delivered version, original desert-wuxia-style music

## About the author

Visual designer working in brand VI, posters, packaging and AI video.
I build AI-assisted design workflows where generation is treated as a
production step: lock references, approve stills first, verify every
output against the locked reference before delivery. Related work:
[print-upscale-pipeline](https://github.com/kghxz/print-upscale-pipeline)
— print-grade image upscaling with quantitative fidelity verification.

---

## 中文说明

AI 生成的武侠短视频（《新龙门客栈》风格大漠黄昏场景），10.8 秒
竖屏成片（720×1280）。

### 观看视频

- [▶ 点击播放（在线播放页）](https://kghxz.github.io/wuxia-dragon-gate-video/)
- [下载视频](https://github.com/kghxz/wuxia-dragon-gate-video/raw/refs/heads/main/langge-wuxia-dragon-gate-v2-final.mp4)
- [仓库内文件页](https://github.com/kghxz/wuxia-dragon-gate-video/blob/main/langge-wuxia-dragon-gate-v2-final.mp4)

### 制作方法

采用分镜关键帧法：先锁定人物定妆参考与场景基准图，六张关键帧
（拔剑、挥砍、跃起、滑步、旋身、收剑）逐张审过后，再按单张
关键帧锚定生成片段，逐格对照已通过关键帧自查（面孔稳定、小金簪、
表情克制、灰蓝淡橙、一剑鞘空、正常速度），按逐帧匹配的拼接图谱
裁剪拼接（去除段首尾漂移帧），音乐整轨铺设、卡点按实测时间轴对齐。

### 关于作者

作者为平面视觉设计师，专注品牌 VI、海报、包装设计与 AI 视频创作，
正在把 AI 生成做成可核验的设计生产流程：先锁基准、静图先审、
交付前逐项验证。
