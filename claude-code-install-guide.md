# Claude Code 装到 D 盘 —— 手把手安装指南（CMD 版）

> 本指南教你**一步一步手动执行命令**，把 Claude Code（Windows 原生版）安装到 `D:\Program Files\claude`（而不是默认的 `%USERPROFILE%\.local`）。
> 只有第 1 步在 `D:\Program Files` 下建目录并赋权需要 **管理员 CMD**，后续全部在**普通 CMD** 里执行。
> 本机参考环境：Claude Code `2.1.333`，安装目录 `D:\Program Files\claude`。

---

## 0. 先看最终效果（目标结构）

```
D:\Program Files\claude
├── bin
│   └── claude.exe                  ← 当前使用的可执行文件（约 400 MB）
├── share
│   └── claude
│       └── versions
│           └── 2.1.333             ← 版本仓库（自动更新的本体存放处，每版约 400 MB）
└── state
    └── claude
        └── locks                   ← 自动更新锁文件
```

| 用途 | 位置 | 说明 |
|------|------|------|
| 程序本体与版本库 | `D:\Program Files\claude` | 实际占用 D 盘空间（约 800 MB~1.2 GB） |
| 兼容入口 | `%USERPROFILE%\.local` → `D:\Program Files\claude` | 目录联接（Junction），不占 C 盘空间 |
| 用户 PATH | `%USERPROFILE%\.local\bin` | 指向 `claude.exe` |
| 配置与插件 | `%USERPROFILE%\.claude`、`%USERPROFILE%\.claude.json` | 体积较小（约几十 MB），留在默认位置即可 |

> 说明：
> - Claude Code 的 Windows 原生安装脚本（`install.ps1`）和内置自动更新固定写入 `%USERPROFILE%\.local`，不支持通过参数改路径，因此采用**目录联接（Junction）**是最稳的方案。
> - 如果不想处理 `D:\Program Files` 的管理员权限，把下面所有 `D:\Program Files\claude` 换成普通目录（例如 `D:\claude`）即可跳过第 1 步。

---

## 1. 创建目标目录并授予当前用户写入权限（关键）

`D:\Program Files` 默认只有管理员可写，而 Claude Code 是**当前用户级程序**，会在后台自动下载新版本到 `share\claude\versions` 并替换 `bin\claude.exe`。如果不提前赋权，安装或自动更新会报「拒绝访问」。

打开**管理员 CMD**（开始菜单搜索 `cmd` → 右键「以管理员身份运行」）执行：

```cmd
mkdir "D:\Program Files\claude"
icacls "D:\Program Files\claude" /grant "%USERNAME%:(OI)(CI)F" /T
```

每行做什么：
- `mkdir "D:\Program Files\claude"` → 在 `D:\Program Files` 下预先建好目标目录
- `icacls ... /grant "%USERNAME%:(OI)(CI)F" /T` → 给当前登录用户授予该目录及未来所有子目录/文件的**完全控制权限**（`OI` = 对象继承，`CI` = 容器继承，`F` = 完全控制）

验证权限已生效（普通 CMD 即可）：

```cmd
icacls "D:\Program Files\claude"
```

输出中出现 `<电脑名>\<你的用户名>:(OI)(CI)(F)` 即表示赋权成功。

---

## 2. 安装或迁移 Claude Code 到 D 盘（按场景二选一）

以下操作全部在**普通 CMD** 中执行（不要用管理员 CMD，否则会装到管理员账户下）。

### 2.1 重装系统 / 全新安装（推荐）

先确认 `%USERPROFILE%\.local` 尚不存在（或里面没有其他工具），先建好目录联接，再跑官方原生安装脚本：

```cmd
mklink /J "%USERPROFILE%\.local" "D:\Program Files\claude"
powershell -ExecutionPolicy Bypass -c "irm https://claude.ai/install.ps1 | iex"
```

每行做什么：
- `mklink /J "%USERPROFILE%\.local" "D:\Program Files\claude"` → 建立目录联接（普通权限即可执行）；后续所有写入 `%USERPROFILE%\.local` 的文件都会直接落到 D 盘
- 第二行 → 下载并执行官方安装脚本，自动安装 `claude.exe` 到 `D:\Program Files\claude\bin` 与 `share\claude\versions`

> 如果安装完成后提示未自动加入 PATH，请将 `%USERPROFILE%\.local\bin` 手动加入用户环境变量 `Path`（见第 6 节常见问题）。

---

### 2.2 已有旧安装（从 C 盘迁移到 D 盘）

如果之前已经默认装在 C 盘 `%USERPROFILE%\.local`：

1. **先关闭所有正在运行的 `claude` 进程**（否则文件被占用无法移动）。打开普通 CMD 确认：

```cmd
tasklist /fi "imagename eq claude.exe"
```

看到「信息: 没有运行的任务匹配指定标准。」即可继续。

2. **检查 `%USERPROFILE%\.local\bin` 里是否还有其他工具**：

```cmd
dir "%USERPROFILE%\.local\bin"
```

- 如果里面只有 `claude.exe`（本机情况），直接把整个 `.local` 迁到 D 盘并建联接：

```cmd
robocopy "%USERPROFILE%\.local" "D:\Program Files\claude" /E /MOVE
mklink /J "%USERPROFILE%\.local" "D:\Program Files\claude"
```

- `/E /MOVE` → 连同子目录一起移动到 D 盘并清理原目录
- 如果 `robocopy` 跑完后 `%USERPROFILE%\.local` 空目录还在，先执行 `rmdir "%USERPROFILE%\.local"` 再执行 `mklink /J`

> 如果 `%USERPROFILE%\.local` 里还装了其他工具、不想一起迁，也可以只对 `share\claude` 和 `state\claude` 分别建联接（这两个目录占大头），再单独保留 `.local\bin`。

---

## 3. 验证安装（新开一个普通 CMD）

环境变量 `Path` 变更只对**新开的窗口**生效，请**新开一个普通 CMD** 执行：

```cmd
where claude
claude --version
dir "D:\Program Files\claude\bin"
dir /AL "%USERPROFILE%" | findstr /i ".local"
```

期望输出对照：

| 命令 | 期望输出 |
|------|----------|
| `where claude` | `C:\Users\<你>\.local\bin\claude.exe` |
| `claude --version` | `2.1.333 (Claude Code)`（或当前最新版本号） |
| `dir "D:\Program Files\claude\bin"` | 能看到 `claude.exe` |
| `dir /AL "%USERPROFILE%" \| findstr /i ".local"` | `<JUNCTION> .local [D:\Program Files\claude]` |

---

## 4. 首次登录与使用

切到任意项目目录，在普通 CMD 中运行：

```cmd
claude
```

- 按提示登录 Anthropic 账号，或在 `%USERPROFILE%\.claude\settings.json` 中配置自定义 API 环境变量（如 `ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN`）。
- 退出方式：输入 `/exit` 或按 `Ctrl + C`。

---

## 5. 维护、清理与卸载

### 5.1 清理自动更新残留的旧版本

Claude Code 每次后台自动升级后，会在 `D:\Program Files\claude\share\claude\versions` 里保留旧版本文件（每个约 370~400 MB）。确认当前版本稳定、不需要回退时，可以删掉旧版腾空间：

1. 查看当前版本与已存版本列表：

```cmd
claude --version
dir "D:\Program Files\claude\share\claude\versions"
```

2. 删除不再需要的旧版本文件（将 `<旧版本号>` 替换为实际文件名，例如 `2.1.330`）：

```cmd
del "D:\Program Files\claude\share\claude\versions\<旧版本号>"
```

### 5.2 卸载 / 重装

1. 先退出所有 `claude.exe` 进程。
2. **安全移除目录联接**（⚠️ 必须用 `rmdir`，**不要用 `rd /s`**）：

```cmd
rmdir "%USERPROFILE%\.local"
```

3. 删除 D 盘程序目录：

```cmd
rmdir /s /q "D:\Program Files\claude"
```

4. 如需彻底清除配置、插件与 MCP 记录，可按需删除 `%USERPROFILE%\.claude` 和 `%USERPROFILE%\.claude.json`。

---

## 6. 常见问题

| 现象 | 原因 / 解决 |
|------|------------|
| 安装或自动更新报 `Permission denied` / 拒绝访问 | 未执行第 1 步的 `icacls` 赋权，或 `claude.exe` 正在运行被占用 |
| 装完后新开 CMD 提示 `'claude' 不是内部或外部命令` | 未重启终端，或 PATH 缺少入口；按 `Win + R` → `sysdm.cpl` → 高级 → 环境变量，在「用户变量 → Path」添加 `%USERPROFILE%\.local\bin` |
| 下载 `install.ps1` 或安装包失败 | 需要可用的代理环境；在当前 CMD 先设置代理再执行：<br>`set HTTP_PROXY=http://127.0.0.1:7890` 和 `set HTTPS_PROXY=http://127.0.0.1:7890`（端口按本机代理改） |
| 迁移时 `robocopy` 提示文件被占用 | 还有 `claude.exe` 进程在后台运行；关闭后用 `tasklist /fi "imagename eq claude.exe"` 确认再重试 |
| 担心删联接会把 D 盘文件删掉 | 对 Junction 执行 `rmdir "%USERPROFILE%\.local"` 只删除联接本身，不会影响 `D:\Program Files\claude` 里的文件 |
| 以后有其他工具也要装进 `%USERPROFILE%\.local` | 同样会通过联接落到 `D:\Program Files\claude`，不影响使用；如果不想混放，可改为只联接 `%USERPROFILE%\.local\share\claude` |

---

## 7. 安装检查清单

- [ ] 管理员 CMD 已建好 `D:\Program Files\claude` 并用 `icacls` 给当前用户授完全控制权限
- [ ] `%USERPROFILE%\.local` 已建立 Junction 指向 `D:\Program Files\claude`
- [ ] `D:\Program Files\claude\bin\claude.exe` 与 `share\claude\versions` 存在
- [ ] 新开普通 CMD 中 `where claude` 指向 `%USERPROFILE%\.local\bin\claude.exe`，`claude --version` 输出正常
- [ ] 运行 `claude` 可正常启动

---

## 附：新装机器一键速查命令

**① 管理员 CMD：**

```cmd
mkdir "D:\Program Files\claude"
icacls "D:\Program Files\claude" /grant "%USERNAME%:(OI)(CI)F" /T
```

**② 普通 CMD：**

```cmd
mklink /J "%USERPROFILE%\.local" "D:\Program Files\claude"
powershell -ExecutionPolicy Bypass -c "irm https://claude.ai/install.ps1 | iex"
```

**③ 新开普通 CMD 验证：**

```cmd
where claude
claude --version
dir /AL "%USERPROFILE%" | findstr /i ".local"
```
