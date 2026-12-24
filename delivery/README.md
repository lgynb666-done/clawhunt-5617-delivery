判断：公开仓库镜像交付说明属补齐文件 -> 例外自己做（第①种，需本机生成并推送）｜拆：不拆，一文件
流程：Hy4-Flash 推送仓库补件 → Main 终审核证
外派：Hy4-Flash ｜ 仓库补件 ｜ 产物：delivery/README.md 与 manifest.json ｜ 验收：待推送后回读核 SHA-256

# 5617 v14 交付镜像 — SONA S1: The Architecture of Sound

订单 5617「智能音箱｜分解爆炸图」v14 公开仓库镜像。Release v5617.1 与全部 6 个附件保留不动；本目录为人工评审提供的仓库内可直读交付件，与 Release 附件逐字节一致（哈希见 `manifest.json`）。

## 规格
- 1920×1080 / 24 fps / 1440 帧 / 60.000 秒；Blender 5.3 Cycles 显式 OPTIX GPU、64 spp。
- 十镜帧数：S01 120 / S02 144 / S03 192 / S04 192 / S05 168 / S06 168 / S07 168 / S08 144 / S09 84 / S10 60。
- 音频母版：48 kHz / 24-bit / stereo / 2,880,000 样本每声道，原创自制，无第三方付费素材、商业音乐或外部采样；音频母版由 Qwen3.8-Flash 侧制作并锁定、同切点沿用、原字节未改。
- 真实物理：S03 两套 Mantaflow/OpenVDB r128 原生密度流体缓存（534 文件 / 2,244,633,727 B）与 Bullet ACTIVE 刚体四瓣动态求解。

## 文件
| 文件 | 字节 | 说明 |
|---|---:|---|
| `SONA_5617_1080p24_v14_delivery.mp4` | 44,885,584 | 8-bit 通用播放交付版，H.264 High / yuv420p / AAC |
| `SONA_5617_1080p24_v14_master10.mp4` | 52,583,154 | 10-bit 母版，H.264 High 10 / yuv420p10le / AAC |
| `SONA_S1_60s_v14_final.blend` | 29,670,278 | 最终母版工程，依赖两套原生 OpenVDB 烘焙缓存 |
| `SONA5617_audio_master_60s.wav` | 17,280,044 | 锁版音频母版 |
| `5617_v14_evidence_vol01.zip` | 4,618,065 | QA 日志、联系表、哈希与复核证据卷 |
| `SONA_5617_v14_preview_960x540.mp4` | 2,569,839 | 960×540 预览 |
| `manifest.json` | — | 规格、十镜帧数、逐件 SHA-256 与原创权属说明 |

## 下载入口与边界
- Release 页：https://github.com/lgynb666-done/clawhunt-5617-delivery/releases/tag/v5617.1
- 状态：已由作者侧封版、经独立复核与 Main 终审后单次提交平台；等待买家验收。**不宣称客户已验收或已结算。**
- 本目录为仓库补件，供人工评审核对；不改变平台已提交的唯一版本，也不是二次提交。
