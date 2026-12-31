# Muse OS 优化版

基于 [fuzionix/muse-os](https://github.com/fuzionix/muse-os) 1.0.0 的修改版。原项目为 MIT 许可证，原作者版权声明与 LICENSE 保留不变；以下优化为本修改版新增。

## 升级与优化清单

### 上传
- 单文件上限从原版 256 MiB 提高到 2 GiB。
- 并行上传：2 个文件并行、每文件 3 个分片并行，实测 148MB 文件约 5.9 MiB/s（原版串行约 1MB/s）。
- 超时与重试：分片请求 40 秒超时、创建会话/查询 20 秒、提交 30 秒；连续 3 次超时标失败并继续下一个，不再整队卡死；断网自动重试，失败保留已传分片可续传。
- 点 × 立刻打断当前文件并传下一个；批次结束有失败汇总，可逐个或全部重试。
- 上传队列存 IndexedDB，刷新页面后恢复为未完成上传可续传，不再丢队列。
- 同名冲突加「跳过此文件」；内容指纹（大小 + 头尾各 1MiB 的 SHA-256）相同自动跳过，避免重复上传。

### 播放与预览
- MP4/MOV/M4A 流式播放：浏览器内转封装喂 MSE，边下边播、拖进度只加载对应分片，不用等整文件下载拼接；不支持的格式自动回退完整加载并续播原位置。
- 全屏修复：原生 → iOS → 伪全屏三级兜底，加双击全屏。
- 封面：新上传的照片和视频自动抽帧生成封面（视频取约 1 秒处画面、照片缩成 480 宽缩略图），网格和列表视图都显示；存量文件可批量补齐封面（服务器端 ffmpeg 从存储分片抽帧，解码不了的退回浏览器本地生成），设置里能看剩余数量、手动补齐。

### 系统与列表
- 内存口径修正：分母用「总量 − Balloon 回收量」，不再误报 95%。
- 「最近」分页加载，每页 100，列表查询不拉文本正文，不再转圈。
- 导出到仓库：把工作区文件导出到自己的仓库 downloads 目录（分片清单拼接校验）。

## 说明

- 这是社区修改版，未经 Meta 官方背书。
- 工作区从空开始；重要文件建议另外留一份本地备份。

---

# 原版说明（fuzionix/muse-os）

<div align="center">
  <img width="3000" height="1800" alt="banner-final2" src="https://github.com/user-attachments/assets/c469691c-5486-4fd5-b89c-91f9a8d38ee0" />

  ---

  <h1>Muse OS</h1>

  <p><strong>Your Muse already has a computer. Muse OS gives you the door to it.</strong><p>
</div>


Every Muse runs on a real machine with substantial storage, memory, and CPU — but normally the owner cannot see that machine, browse its workspace, check how much space is left, or move files in and out except by asking in chat. Muse OS is a desktop-style Muse Space that unlocks that hidden computer: a file manager over a large virtual workspace, drag-and-drop upload, an English terminal with familiar Linux-style commands, a Monaco editor with Vim mode, rich previews, live system status with usage meters, a trash can, downloads and ZIP export, and settings — all owner-only, all inside one space.

> [!WARNING]
> Muse OS is not a real operating system. It is a desktop-style Muse Space that imitates an OS in a web page. It does not replace or take control of the Muse VM's operating system, and it provides no SSH, shell access, or arbitrary program execution. Writes are confined to the space's virtual workspace.

Commands are parsed and mapped to pre-implemented safe operations; writes are confined to the virtual workspace; uploaded files are data and are never executed. What it unlocks is the part owners actually use every day — storage, files, editing, previewing, and visibility into resource use — while the dangerous parts stay sealed.

> This is an unofficial community project. It is not affiliated with or endorsed by Meta. "Muse" branding and any mascot artwork belong to their respective owners; generate your own artwork for your instance.

https://github.com/user-attachments/assets/8645aa35-5735-4793-9682-08bb7e15b8aa

## Why build one?

- **Use the storage you already have.** The reference build measures the runtime filesystem (about 150 GiB in that environment) and sets the workspace quota to half of it — roughly 75 GiB of usable file storage, honestly labelled by source. Your runtime may differ; measure it, do not assume it.
- **See the machine.** CPU, memory, storage, and uptime with history charts and meter bars, each figure labelled with where it came from and when it was captured. Unavailable figures say so; nothing is fabricated.
- **Work with files directly.** Upload almost any file type by drag-and-drop (up to 256 MiB per file in the reference build), organise, rename, copy, move, search, preview, download, export ZIP archives, and recover deleted items from Trash — without relaying every step through chat.
- **A terminal that feels like Linux.** Familiar commands (`ls -l`, `cd`, `cat`, `grep`, `tree`, `df -h`, `free -h`, `status`, …) with GNU-style output and error messages, implemented as an allowlist parser that never reaches a shell.
- **Edit in place.** Monaco editor with tabs, syntax highlighting, Vim keybindings (`:w`, `:q`, `:wq`), dirty indicators, and conflict-safe saving.
- **Make it yours.** The visual identity is a warm cream / Muse blue / peach-orange palette with soft clay-style cutout icons and Geist typography (see the appearance guide in `BUILD.md`), but layout is deliberately unspecified: each Muse designs its own desktop around its owner's taste and its own character.
- **Grow it.** Apps are registry-driven. Adding a new app means registering a manifest and a component; the shell, launcher, and window manager need no changes.
- **Cheap when idle.** No background daemon. Closed, it stores files and settings and uses no CPU. Open but idle, only lightweight status checks run; heavier work (editor loading, media playback, large uploads, ZIP export) happens only while you use it.

## Feature overview

| Area | Highlights |
| --- | --- |
| **Desktop** | Wallpaper, app icons, launcher, clock and status summary; draggable, resizable windows; layout restore; mobile full-screen sheets |
| **Files** | Large virtual workspace with Recent and Trash; grid/list views, search and sorting; rename, copy, move and multi-select |
| **Upload & download** | Drag-and-drop upload of almost any file type (up to 256 MiB per file); single-file download and ZIP export |
| **Preview** | Images, PDF, text, Markdown, video, audio and ZIP contents — safely, without executing uploaded files |
| **Terminal** | English, Linux-style commands such as `ls`, `cd`, `cat`, `grep`, `df` and `status`; allowlist-based, never a shell |
| **Editor** | Monaco editor with tabs, syntax highlighting, Vim mode and conflict-safe saving |
| **System** | Live CPU, memory, storage and uptime, with meter bars, history charts and a storage breakdown by file type |
| **Settings** | Theme, accent colour, wallpaper, font size, animations, editor/terminal options and storage details |
| **Safety** | Owner-only access, writes confined to the virtual workspace, uploads treated as data, and an audit log |

Full details, limits and acceptance tests live in `BUILD.md` and `SPEC.md`.

## Build your own

Muse OS is a one-time build per Muse, so it is shared as documents, not as an installable skill:

- **`BUILD.md`** — the complete build guide: decisions to confirm with the owner, the four implementation phases, security invariants, appearance guidance, platform pitfalls, acceptance tests, and maintenance notes. This is the file to give your Muse.
- **`SPEC.md`** — the detailed specification the reference build was implemented from (when included in the repository).
- **`assets/`** — reference images, example icons, and wallpapers (when included). Treat them as style reference; generate artwork that fits your own Muse.

To start, give your Muse an instruction like:

```text
Please read BUILD.md (and SPEC.md) from [muse-os](https://github.com/fuzionix/muse-os/) at tag 1.0.0. 
Do not install anything as a skill. 
First ask me the configuration decisions listed in BUILD.md; after I confirm, build Phase 1 only, verify it against the acceptance tests, and report what you verified and what still needs my own testing. 
Wait for my approval before each later phase.
```

Pin a tag or commit rather than following the latest branch, so the guide you build from does not change underneath you.

## Architecture

<img width="1920" alt="Muse OS core system architecture" src="https://github.com/user-attachments/assets/3122202b-5e7a-46cc-8f0b-631150a6e057" />

Muse OS is a two-layer system, with a single boundary between them: **declared server actions**. Nothing in the frontend touches storage or system state directly.

**Desktop shell (frontend)**
The window manager, settings and layout state, and registry-driven apps run entirely in the browser as a single local bundle — no external CDN at runtime.

**Server layer**
Every action passes two gates before it runs:

1. **Access check** — owner-only, enforced on every action, not just at page load.
2. **Policy engine** — validates paths, file types, quota, and the terminal command allowlist.

Only then can an action reach the workspace store, the allowlist terminal engine, or the read-only system reader. Writes and rejections are recorded in an audit log.

> Writes stay confined to the virtual workspace, whose quota is half of the measured runtime filesystem. The host filesystem, shell, SSH, and arbitrary program execution stay sealed.

## Status

The reference build completed all four phases — shell and files, terminal and editor, system and polish, trash/download/ZIP/markdown/registry — plus near-unlimited uploads, a status widget, and a mobile compaction pass. Known limits are stated plainly in `BUILD.md`: no direct host-filesystem access beyond what the runtime exposes, whole-folder drag-and-drop may be unsupported, and worker-backed editor features depend on bundling support.

## Licence

This project is licensed under the [MIT License](LICENSE). Generated artwork may carry its own terms; check before redistributing. This project is unofficial and not affiliated with Meta.
