# Datum

> *datum* — 一切测量所依据的那个固定基准点。这个平台产出的，正是模型据以校准的
> 那个基准：一份下游敢信的标注真值（ground truth）。

**多模态数据治理与标注平台** —— **文本 / 图片 / 音频 / 视频**四条标注管线，采用
「AI 预标注 + 人工精标质检」双层协同：模型自动完成重复性初级标注，人工专注审核与修正。

- **后端** `backend/` — Go 1.25 · Gin · GORM · **PostgreSQL** · Redis · MinIO
- **前端** `frontend/` — React 19 · TypeScript · Vite · shadcn/ui · Zustand · TanStack Query

**持续开发中** · [Roadmap：交付完善、可追溯导出与数据基础设施规划](ROADMAP.md)

---

## 架构

```mermaid
---
config:
  flowchart:
    nodeSpacing: 26
    rankSpacing: 32
    padding: 10
    wrappingWidth: 275
---
flowchart TB
    accTitle: Datum 系统架构
    accDescr: React 工作台通过 Gin API 访问 Go 后端。模型调用经能力适配层接入。业务记录、标注和快照存于 PostgreSQL，媒体及派生物存于 MinIO 或本地文件系统。

    Web["工作台 · React 19 / TypeScript / Vite<br/>shadcn/ui · Zustand · TanStack Query"]
    Web -->|HTTP| Api["Go 1.25 / Gin API<br/>角色权限 · 数据集 · 任务"]
    Api --> Asset["资产与媒体处理 · FFmpeg<br/>波形、帧索引与缩略图"]
    Api --> Task["任务与审核<br/>人工精标 · 审核 · 返工"]
    Api --> Export["导出器<br/>多媒体标注读取定稿快照"]
    Task --> Trigger["调用入口<br/>AIWorker · 工作台按需调用"]
    Trigger --> Capability["CapabilityService<br/>模型选择 · 接口转换 · 调用记录"]
    Capability --> Providers["外部模型服务<br/>LiteLLM 网关或直连 HTTP"]
    Asset --> Objects[("MinIO / 本地文件系统<br/>原始媒体和派生文件")]
    Task & Export --> Repo["GORM · goose 迁移"]
    Repo --> Pg[("PostgreSQL 16<br/>关系记录与 JSONB 载荷")]
    Capability -->|Trace| Pg
    Task -.-> Redis[("Redis<br/>锁与缓存")]

    classDef client fill:#eaf2ff,stroke:#7093bc,color:#173657
    classDef ai fill:#edf6f7,stroke:#7c9ea6,color:#1c3c44
    classDef data fill:#eff3f7,stroke:#8499ad,color:#203549
    class Web,Api client
    class Trigger,Capability,Providers ai
    class Objects,Pg,Redis data
```

```
数据集 → 资产 → 任务 → 标注 → FINALIZED 快照 → 导出
```

- **关系脊柱**（用户 / 数据集 / 资产 / 任务 / 标签 / 审计）—— 跨模态形状稳定。
- **载荷表**（标注 / track / 快照 / AI 结果 / 批注）—— 同在 PostgreSQL：
  「提升列 + jsonb payload」，与脊柱同库同事务、外键级联。
- **对象存储**（MinIO / 本地）—— 原始文件与派生物（波形 / 帧索引 / 缩略图）。

视频标注采用 CVAT 式 **track + keyframe 解耦**：不变属性在 track 层，逐帧状态在
keyframe，中间线性插值。图片、音频和视频标注导出读取 QA 通过时写入的 **FINALIZED 快照**。

### AI 预标注与工作台流水线

下面八项是图片、音频和视频工作台接入的模型服务。Go 后端在配置对应端点后注册适配器。
模型名来自仓库中的适配器默认值、网关配置或服务接口约定，实际服务可随部署配置变化。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 24
    rankSpacing: 30
    padding: 10
    wrappingWidth: 285
---
flowchart TB
    accTitle: Datum 多媒体预标注与审核流程
    accDescr: 图像任务可自动路由到 OCR 或视觉语言模型，也可在工作台补跑或点选分割。音频可按需转写，视频支持检测追踪和跨帧分割。人工质检通过后写入快照，再生成导出数据。

    Input["导入资产 · 创建标注任务"] --> Image & Audio & Video

    Image["图片 · 版面探测与自动路由<br/>灰区可调用 SigLIP2"] --> ImageModels["自动预标：PP-OCRv4 或 Qwen-VL<br/>按需补跑：YOLOv8m-seg<br/>点选预览：MobileSAM · ViT-T"]
    Audio["音频 · 波形工作台<br/>按需选择转写服务"] --> AudioModels["FunASR · Paraformer：分段转写<br/>Qwen2.5-Omni-7B：整段转写"]
    Video["视频 · 帧索引与轨迹工作台<br/>按需调用，可开启自动检测"] --> VideoModels["YOLO26x / RT-DETR + 跟踪器<br/>SAM 2.1 Hiera Base Plus：跨帧传播"]

    ImageModels --> ImageDraft["文字框、描述、多边形或预览"]
    AudioModels --> AudioDraft["带时间戳的转写片段"]
    VideoModels --> VideoDraft["候选框轨迹或逐帧遮罩"]
    ImageDraft & AudioDraft & VideoDraft --> Edit["人工采纳、标注、修订与提交"]
    Input -.->|可直接手工标注| Edit
    Edit --> Review{"人工质检通过？"}
    Review -->|待修订| Edit
    Review -->|通过| Final["写入 FINALIZED 快照"]
    Final -->|读取定稿| Output["导出标注数据集"]

    classDef modality fill:#eaf2ff,stroke:#7093bc,color:#173657
    classDef human fill:#fff3dc,stroke:#b49051,color:#553a17
    classDef final fill:#e5f5ed,stroke:#5e907a,color:#1b4939
    class Image,Audio,Video modality
    class Edit,Review human
    class Final,Output final
```

| 服务与模型 | 能力与服务接口 | 接入流水线 |
|---|---|---|
| LiteLLM → DashScope Qwen-VL | `vlm.structured_extract` / `vlm.caption` · `/v1/chat/completions` | 图像自动路由可选结构化提取，工作台可补跑描述与标签。仓库配置将 `qwen-vl` 指向 `qwen-vl-max`，失败时可降级到 `qwen-vl-plus`。 |
| PaddleOCR · `PP-OCRv4` | `ocr.structure` · `/ocr` | 路由可先做文字框探测。选中 OCR 路线后，AIWorker 保存识别结果，工作台也可按需补跑。 |
| YOLOv8-seg · `yolov8m-seg` | `seg.instance` · `/segment` | 工作台按需补跑实例分割，将候选多边形载入草稿后人工精修。 |
| MobileSAM · `vit_t` | `seg.interactive` · `/segment` | 画布点选或框选后返回轮廓预览，确认后加入草稿。 |
| FunASR · Paraformer | `asr.transcribe` · `/transcribe` | 工作台按需调用，返回文本与时间戳，可带说话人和情绪字段。配置页标为 `paraformer-zh`，适配器默认标识为 `paraformer-large`，响应可覆盖模型名。 |
| Qwen2.5-Omni-7B | `audio.transcribe` · `/infer` | 工作台按需调用，整段转写封装成覆盖音频全长的单个片段。 |
| 检测追踪 · YOLO26x / RT-DETR + BoT-SORT / ByteTrack | `video.detect_track` · `/track` | 按采样帧检测并按追踪 ID 聚合关键帧。默认按需调用，数据集可启用自动预标。 |
| SAM 2.1 · `sam2.1_hiera_base_plus` | `video.sam2_propagate` · `/propagate` | 用当前帧的点或框提示生成跨帧遮罩轨迹，供工作台采纳或直接写入人工草稿。 |

- **图像路由**可配置 SigLIP2，在 OCR 版面特征处于灰区时判断图像类别，辅助选择 OCR、VLM 或人工路线。
- **视频资源控制**在检测追踪和遮罩传播的适配器内分别使用有界队列，视频检测采样受数据集 `max_frames` 上限约束。
- **文本标注**使用独立的 `text.chat` 适配器，通过数据库配置 Ollama 或 OpenAI 兼容模型。问答候选可由多个模型生成和比对，人工采纳后进入编辑流程。
- **医学影像**通过独立适配器接入体数据遮罩传播和切片细胞检测。

实现入口：[服务注册](backend/cmd/main.go) · [图片自动路由](backend/internal/service/router_service.go) · [AIWorker](backend/internal/service/ai_worker_service.go) · [工作台调用入口](backend/internal/server/routes.go) · [LiteLLM 模型配置](config/litellm-config.yaml)

---

## 跑起来

依赖：**PostgreSQL 16**(:5432) · **Redis**(:6379) ·
**ffmpeg**（视频帧索引需要）。

```bash
# PostgreSQL（关系库唯一方言；schema 由 goose 迁移自动建出）
docker run -d --name data_governance_postgres \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=data_governance \
  -p 5432:5432 postgres:16
# 单测/集成测试用的一次性库（勿放开发数据）
docker exec data_governance_postgres psql -U postgres \
  -c "CREATE DATABASE data_governance_test"
# 非默认连接串经 DATABASE_URL / TEST_DATABASE_URL 覆盖

# Redis（锁与缓存，非权威存储）
docker run -d --name data_governance_redis -p 6379:6379 redis:7-alpine

# 后端 → :8280（空库自动建 admin/admin123）
cd backend && go build -o app.exe ./cmd && ./app.exe

# 前端 → :5173
cd frontend && npm install && npm run dev
```

Windows + PowerShell 开发者可用 `scripts/start-backend.ps1 -WaitForReady`
（每次启动自动重新编译，并从 `scripts/secrets.local.ps1` 加载本地密钥）。

**密钥不进仓库**：复制 `scripts/secrets.local.example.ps1` 为
`scripts/secrets.local.ps1` 并填入真实值（该文件被 `.gitignore` 挡着）。

**ffmpeg** 不随仓库分发：`winget install ffmpeg` / `apt install ffmpeg`，或放进
`tools/bin/`。缺它 → 视频帧索引出不来（工作台总帧数为 0）。

---

## 测试

三层，全部要过（CI 三个 job 对应）：

```bash
# 后端（71 个测试文件，全部跑真 Postgres：每个夹具一个独立 schema + 真迁移；
# 需要上面的 data_governance_test 库，不可达时相关测试会跳过并大声提示）
cd backend && go vet ./... && go test ./...

# 前端（vitest 单测 + lint + 构建）
cd frontend && npm run lint && npm test && npm run build

# 端到端（Playwright，需后端在跑）
cd frontend && npx playwright test
```

e2e 数据靠 `frontend/e2e/seed.ts` **幂等播种**（按名字找，找不到才建），
CI 在空库上从零播种。**不要硬编码开发机的 dataset/task ID。**

---

## 目录

| 路径 | 内容 |
|---|---|
| `backend/internal/api` | HTTP handlers |
| `backend/internal/service` | 业务逻辑（含导出器、插值、AI 适配） |
| `backend/internal/model` | 关系库模型（`relational/`）+ 载荷文档模型（`payload/`） |
| `backend/internal/repository` | 数据访问 + 迁移 |
| `frontend/src/pages` | 各模态工作台与列表页 |
| `frontend/src/lib` | 帧号数学、插值（与后端共享 `testdata/interpolation/` 夹具） |
| `testdata/interpolation` | Go 与 TS 两端插值实现共享的 golden 夹具 |
