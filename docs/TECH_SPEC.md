# 墨引 InkFlow · 技术方案

> 本文档描述系统的内部设计，面向开发者与评审。产品定位与商业逻辑见 [`PROJECT_PLAN.md`](PROJECT_PLAN.md)。

---

## 1. 设计目标与非目标

**目标**

- G1 同一角色在跨镜头、跨集数、跨题材下保持可识别的外观一致性
- G2 任一镜头的失败可独立重试，不牵连已完成部分
- G3 单条内容的现金成本可预估、可封顶
- G4 一套资产可产出多平台规格，无需二次剪辑
- G5 单人在一台消费级设备上可完成部署与运维

**非目标（明确不做）**

- N1 不做基础模型训练。我们消费模型能力，不生产模型
- N2 不追求全自动出片。人工审核卡点是产品设计的一部分，不是过渡方案
- N3 不做通用剪辑器。合成只做模板化拼装，复杂后期交回剪映
- N4 不做内容分发平台。只产出符合各平台规格的成品与元数据

## 2. 分层架构

```
┌─────────────────────────────────────┐
│  Presentation   审核台 / 资产库 / 看板  (React + TS)  │
├─────────────────────────────────────┤
│  API            REST + SSE            (FastAPI)      │
├─────────────────────────────────────┤
│  Orchestration  分镜编译器 / 任务 DAG / 成本路由       │
│                 (Celery + Redis)                     │
├─────────────────────────────────────┤
│  Generation     文本 / 图像 / 视频 / 语音 / 音乐       │
│                 (方舟 API + ComfyUI Adapter)         │
├─────────────────────────────────────┤
│  Quality        一致性守门员 (InsightFace/CLIP/色彩)   │
├─────────────────────────────────────┤
│  Storage        PostgreSQL (结构化) + MinIO (对象)    │
└─────────────────────────────────────┘
```

**关键取舍**：编排层与生成层通过 Adapter 解耦，模型可替换。今天用 Seedream，明天换别的模型，资产层与质检层不动。这是长期可维护的前提。

## 3. 数据模型

```sql
-- IP 主体
CREATE TABLE ip (
  id           TEXT PRIMARY KEY,
  name         TEXT NOT NULL,
  logline      TEXT,
  style_anchor JSONB,          -- {positive:[], negative:[], refs:[]}
  owner_id     TEXT,
  created_at   TIMESTAMPTZ DEFAULT now()
);

-- 角色卡（版本化，只增不改）
CREATE TABLE character (
  id         TEXT PRIMARY KEY,
  ip_id      TEXT REFERENCES ip(id) ON DELETE CASCADE,
  name       TEXT NOT NULL,
  schema     JSONB NOT NULL,   -- 见 §4
  version    INT NOT NULL DEFAULT 1,
  seed       BIGINT,
  lora_path  TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 剧本与镜头
CREATE TABLE script (
  id          TEXT PRIMARY KEY,
  ip_id       TEXT REFERENCES ip(id),
  episode_no  INT,
  title       TEXT,
  raw_text    TEXT,
  compiled    JSONB,
  status      TEXT DEFAULT 'draft'
);

CREATE TABLE shot (
  id         TEXT PRIMARY KEY,
  script_id  TEXT REFERENCES script(id) ON DELETE CASCADE,
  seq        INT NOT NULL,
  spec       JSONB NOT NULL,   -- 景别/运镜/时长/角色/动作/台词
  status     TEXT DEFAULT 'pending',
  version    INT DEFAULT 1
);

-- 生成产物（一镜多版）
CREATE TABLE asset (
  id        TEXT PRIMARY KEY,
  shot_id   TEXT REFERENCES shot(id) ON DELETE CASCADE,
  kind      TEXT NOT NULL,     -- keyframe | clip | voice | music | final
  version   INT NOT NULL,
  url       TEXT NOT NULL,
  hash      TEXT NOT NULL,
  qc_score  NUMERIC(4,3),
  qc_detail JSONB,
  is_active BOOLEAN DEFAULT false
);

-- 任务
CREATE TABLE job (
  id         TEXT PRIMARY KEY,
  shot_id    TEXT REFERENCES shot(id),
  stage      TEXT NOT NULL,    -- image | video | tts | compose | export
  model      TEXT,
  params     JSONB,
  cost_cny   NUMERIC(8,3),
  attempts   INT DEFAULT 0,
  status     TEXT DEFAULT 'queued',
  error      TEXT,
  started_at TIMESTAMPTZ,
  ended_at   TIMESTAMPTZ
);

-- 分发记录
CREATE TABLE publish (
  id           TEXT PRIMARY KEY,
  asset_id     TEXT REFERENCES asset(id),
  platform     TEXT NOT NULL,
  spec         JSONB,
  title        TEXT,
  tags         TEXT[],
  published_at TIMESTAMPTZ,
  stats        JSONB
);
```

索引要点：`shot(script_id, seq)`、`asset(shot_id, is_active)`、`job(status, stage)`。

## 4. 角色卡 Schema

角色卡是整个系统的数据核心。它必须同时满足三个条件：人能读懂、模型能渲染、机器能比对。

```json
{
  "id": "lh_yunmo",
  "ip": "灵画师",
  "name": "云墨",
  "style": {
    "anchor": ["国风水墨", "宣纸肌理", "大面积留白", "淡青灰主调"],
    "negative": ["3D渲染", "塑料感", "高饱和", "油光", "现代服装", "西方奇幻"],
    "medium": "工笔淡彩"
  },
  "identity": {
    "gender": "female",
    "age_look": "18-22",
    "height_ratio": 7.2,
    "face": "鹅蛋脸，下颏线柔和，眉形细长",
    "eyes": "内双，眼尾微垂",
    "mark": "左眼角一点朱砂",
    "hair": "墨黑长直，半束，玉簪"
  },
  "palette": ["#E8E3D9", "#7A8B8F", "#A63B2E", "#2B2B2B", "#C9BFAE"],
  "outfit": {
    "base": "交领右衽长衫，素白",
    "layer": "半透明外披，淡青",
    "accent": "腰间墨玉坠",
    "forbidden": ["金属盔甲", "亮片", "蕾丝"]
  },
  "refs": {
    "front": "assets/linghuashi/yunmo/front.png",
    "side": "assets/linghuashi/yunmo/side.png",
    "back": "assets/linghuashi/yunmo/back.png",
    "expr": ["calm.png", "smile.png", "grief.png"]
  },
  "seed": 20261201,
  "lora": null,
  "notes": "情绪克制，动作幅度小，站位偏画面黄金分割点"
}
```

**渲染规则**：镜头 prompt 由 Jinja2 模板将角色卡与镜头参数合成，字段顺序固定，便于 diff 与回归。

```jinja
{{ style.anchor | join('，') }},
{{ identity.face }}，{{ identity.eyes }}，{{ identity.hair }}，
{{ identity.mark }}，
{{ outfit.base }}，{{ outfit.layer }}，{{ outfit.accent }}，
{{ shot.size }}，{{ shot.camera }}，{{ shot.action }}，{{ shot.mood }}，
背景：{{ scene.desc }}，
光照：{{ shot.light }}

Negative: {{ style.negative | join(', ') }}, {{ outfit.forbidden | join(', ') }}
```

**版本策略**：角色卡只增不改（`version` 自增）。任何镜头都记录它使用的是哪一版，保证历史产物可复现。

## 5. 镜头模型

镜头是最小重跑单元，也是分镜编译器输出的原子。

```json
{
  "seq": 3,
  "size": "中景",
  "camera": "固定机位，轻微呼吸感",
  "duration": 3.5,
  "characters": ["lh_yunmo"],
  "action": "抬手拂过案上宣纸，纸角微卷",
  "mood": "克制，若有所思",
  "dialogue": null,
  "light": "侧逆光，窗棂投影",
  "scene": "sc_studio_01",
  "transition": "叠化"
}
```

**编译流程**：故事文本 → 场次切分（LLM，JSON mode）→ 镜头切分（LLM，受 `duration` 总和与节奏曲线约束）→ 参数补全（缺省景别按情绪强度推断）→ Schema 校验 → 生成 DAG。

**节奏约束**：编译时校验总时长与目标时长偏差 ≤ 10%，否则要求重新切分。这一条能显著减少"成片节奏拖沓"的问题。

## 6. 流水线状态机

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> generating: 调度
    generating --> qc_failed: S < 0.60
    generating --> qc_review: 0.60 ≤ S < 0.75
    generating --> qc_passed: S ≥ 0.75
    qc_failed --> generating: 自动重试 (≤3)
    qc_failed --> manual: 超过重试上限
    qc_review --> manual
    manual --> generating: 修改后重跑
    manual --> qc_passed: 人工放行
    qc_passed --> approved
    approved --> composed: 全镜通过
    composed --> exported
    exported --> [*]
```

设计要点：

- **失败不是异常，是状态。** 重试、降级、人工接管都是状态机的正常路径
- **每个状态迁移写事件日志**，便于复盘"这条片子为什么花了 4 小时"
- **`approved` 是可回退的**，已通过镜头在新素材进来时可标记失效并重跑

## 7. 一致性守门员

### 7.1 评分

$$
S = w_f S_{\text{face}} + w_p S_{\text{palette}} + w_c S_{\text{clip}},\qquad (w_f,w_p,w_c)=(0.5,\,0.3,\,0.2)
$$

| 分项 | 算法 | 归一化 |
| --- | --- | --- |
| $S_{\text{face}}$ | InsightFace 提取 embedding，与角色参考集取**最大**余弦相似度 | $\max(0,\,(\cos-0.2)/0.6)$ 截断至 [0,1] |
| $S_{\text{palette}}$ | LAB 空间 k-means 取 5 主色，与角色卡色板匈牙利匹配，求平均 ΔE₀₀ | $1-\min(\Delta E/25,\,1)$ |
| $S_{\text{clip}}$ | CLIP 图文余弦相似度 | 线性映射至 [0,1] |

取**最大**而非平均相似度的原因：参考集内部本身存在角度与表情差异，平均值会系统性低估。

### 7.2 重生成策略（递进式，不是随机重试）

| 次数 | 动作 | 目的 |
| --- | --- | --- |
| 第 1 次 | `seed += 1` | 排除随机性 |
| 第 2 次 | 参考图权重 ↑，CFG ↓ | 强化角色约束，放松文本约束 |
| 第 3 次 | 脸部区域局部重绘（inpaint） | 只修出问题的地方 |
| 兜底 | 进入人工队列，失败样本入负样本库 | 转为资产 |

**负样本回写**：人工驳回时必须选择一个理由标签（脸型偏移 / 服装错误 / 风格跑偏 / 构图问题 / 肢体异常）。系统性高频出现的标签自动追加进角色卡 `negative` 字段的候选区，经人工确认后生效。这是系统"越用越准"的机制。

### 7.3 阈值设定

初始 $T_{\text{pass}}=0.75$、$T_{\text{reject}}=0.60$。M2 阶段用 200 张人工标注样本做一次 ROC 校准，按"漏放率 < 10%、误杀率 < 25%"重新确定阈值。阈值写入配置，不硬编码。

## 8. 成本路由与预算控制

| 档位 | 用途 | 规格 | 后端 | 单镜估算 |
| --- | --- | --- | --- | --- |
| draft | 分镜预演、构图试错 | 720p / 低帧 | 本地 5060 | ≈ 0 元 |
| standard | 正片 | 1080p | 云端主力模型 | ≈ 1.0–1.2 元 |
| hero | 封面、首帧、关键情绪镜 | 2K 静帧 | 云端旗舰 | ≈ 0.6–0.8 元 |

**预算闸门**：任务创建时预估总成本，超过单条预算（默认 40 元）则拒绝入队并提示；运行中成本达 80% 时告警，达 100% 暂停待确认。

**典型 60 秒成片成本拆解**：22 镜 × 草稿 1 次（0 元）+ 22 镜 × 定稿 1 次（约 24 元）+ 3 张封面（约 2 元）+ 配音配乐（约 3 元）≈ **29 元**。

## 9. 接口设计

```
POST   /api/v1/ips                          创建 IP
POST   /api/v1/ips/{ip_id}/characters       创建角色卡（自动 version+1）
GET    /api/v1/characters/{id}              读取角色卡
POST   /api/v1/characters/{id}/refs         上传参考图

POST   /api/v1/scripts                      创建剧本
POST   /api/v1/scripts/{id}/compile         编译为镜头列表
GET    /api/v1/scripts/{id}/shots           查看镜头

POST   /api/v1/shots/{id}/render            发起渲染 → job_id
GET    /api/v1/jobs/{id}                    查询任务
GET    /api/v1/jobs/{id}/events             SSE 实时进度
POST   /api/v1/shots/{id}/approve           人工放行
POST   /api/v1/shots/{id}/reject            驳回并打标

POST   /api/v1/scripts/{id}/compose         合成成片
POST   /api/v1/publish                      按平台规格导出
GET    /api/v1/metrics/cost?from=&to=       成本看板
```

**长任务一律异步**：渲染接口立即返回 `job_id`，前端通过 SSE 订阅 `queued → generating → qc → done`，避免 HTTP 超时。

## 10. 平台规格模板

规格用 YAML 配置，新增平台不改代码。

```yaml
douyin:
  video:
    resolution: [1080, 1920]
    ratio: "9:16"
    fps: 30
    max_duration: 180
  subtitle:
    position: bottom
    safe_bottom: 320      # 避开评论/点赞区
    font_size: 42
  cover:
    ratio: "3:4"
    title_max_chars: 12
  meta:
    title_max_chars: 30
    tag_count: [3, 5]

bilibili:
  video:
    resolution: [1920, 1080]
    ratio: "16:9"
  cover:
    ratio: "16:10"
    title_max_chars: 20

xiaohongshu:
  video:
    resolution: [1080, 1440]
    ratio: "3:4"
  cover:
    ratio: "3:4"
    title_max_chars: 20
```

**母版策略**：始终以 4K 横版或 2K 方形为母版，向下裁切而非拉伸。安全区在母版阶段就预留，避免裁切时切掉字幕。

## 11. 部署与算力

```yaml
# docker-compose 服务拓扑（M1）
services:
  web:      # Nginx + 静态前端
  api:      # FastAPI, 2 workers
  worker:   # Celery, 并发按后端配额分配
  beat:     # 定时任务（排期、清理）
  redis:    # 队列 + 缓存
  postgres: # 结构化数据
  minio:    # 对象存储，素材版本
```

| 资源 | 配置 | 用途 |
| --- | --- | --- |
| 本地 GPU | RTX 5060 8G | 草稿档 Flux/SDXL 量化推理、人脸与 CLIP 质检 |
| 本地 CPU | 质检 fallback、合成、转码 | 无 GPU 时降级可用 |
| 云端 | 方舟 API | 定稿图像、视频、TTS、LLM |
| 并发 | 本地 1，云端 4 | 避免限流与显存溢出 |

**降级路径**：云端不可用 → 全部走草稿档并降低分辨率 → 只产出分镜静帧 + 音轨，供人工确认后再补渲染。系统任何时刻都应能产出"可看的半成品"，而不是卡死。

## 12. 可观测性

三张看板，决定这个系统是否真的在变好：

| 看板 | 指标 | 用途 |
| --- | --- | --- |
| 成本 | 单条成本、单镜成本、单张通过镜成本、模型占比 | 判断路由策略是否有效 |
| 质量 | 一次通过率、平均重试次数、S 值分布、驳回标签 TOP5 | 判断角色卡是否在收敛 |
| 产能 | 人时/条、机时/条、返修率 | 判断是否真的省了时间 |

**核心判断标准**：如果"一次通过率"连续两周不上升，说明角色卡没有收敛，需要回到设定层改，而不是继续调 prompt。

## 13. 演进方向

1. **角色 LoRA 自动训练**：积累 30–50 张高质量过审图后自动微调角色 LoRA，把一致性从"提示词级"提升到"权重级"
2. **多角色同框一致性**：当前最难的场景，需要解决角色间遮挡与画风统一
3. **镜头语言知识库**：把"什么样的情绪配什么景别"沉淀成可检索规则，提升编译质量
4. **资产授权与分账**：角色卡可对外授权，记录使用与分成
5. **本地化离线模式**：面向不便上传素材的机构客户

---

## 附：开发优先级

如果只有两周，按这个顺序做：

1. 角色卡 Schema + Prompt 渲染（没有这个，后面都是空的）
2. 单镜头渲染 + 一致性评分（证明核心命题）
3. 3 镜头串联 + 合成（证明能出片）
4. 审核台（证明人能用）
5. 多平台导出（证明能交付）

**不要一开始就做资产库和看板。** 一致性不成立，其余都是装饰。
