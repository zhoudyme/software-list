# uv 装到 D 盘 —— 手把手安装指南（CMD 版）

> 本指南教你**一步一步手动执行命令**，把 uv 的「程序本体 + 缓存 + 工具」全部放到 D 盘。
> 全程在 **CMD（命令提示符）** 里执行，**不需要管理员权限**。
> 每步都有「打开 CMD 执行：」标注，照着复制即可；每行命令都有解释，方便你调整。

---

## 0. 先看最终效果（目标结构）

| 用途 | 位置 | 说明 |
|------|------|------|
| uv 程序本体 | `D:\uv\uv` | 3 个 exe：uv / uvx / uvw |
| 包缓存 | `D:\uv\cache` | 下载过的 wheel 等，可重建 |
| 工具环境 | `D:\uv\tools` | `uv tool install` 装的工具依赖 |
| 工具启动器 | `D:\uv\bin` | `uv tool install` 生成的 `xxx.exe` |

对应 3 个环境变量（第 4 步设置）：

```
UV_CACHE_DIR    = D:\uv\cache
UV_TOOL_DIR     = D:\uv\tools
UV_TOOL_BIN_DIR = D:\uv\bin
```

> 程序目录用 `D:\uv\uv`（普通目录），安装、升级 uv 本体都**不需要管理员权限**。
> 注意：程序要和 `cache / tools / bin` 分开，**不要**直接放进 `D:\uv\bin`（那是工具启动器的位置，且它需要单独加入 PATH，见第 5 步）。

---

## 1. 创建数据目录

先建缓存、工具用的三个文件夹（程序目录 `D:\uv\uv` 安装时会由安装器自动创建，不用自己建）。

打开 CMD 执行：

```cmd
mkdir D:\uv\cache D:\uv\tools D:\uv\bin
```

- `mkdir` = 新建文件夹，一次建三个
- 已存在时会提示「子目录或文件已经存在」，无影响，可重复执行

**可调整**：想换个位置就改成别的路径，下面所有命令跟着改即可。

---

## 2. 安装 uv 程序本体

用 uv 官方安装脚本，通过环境变量 `UV_INSTALL_DIR` 指定安装位置（普通权限即可，无需管理员）。

打开 CMD 执行：

```cmd
set UV_INSTALL_DIR=D:\uv\uv
powershell -ExecutionPolicy Bypass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

每行做什么：
- `set UV_INSTALL_DIR=D:\uv\uv` → 告诉安装器「装到这个目录」（目录不存在会自动创建）
- 第二行 → 调用 PowerShell 的 `irm`（下载）+ `iex`（执行）来跑官方安装脚本；`|` 在引号内，CMD 不会拦截，会原样交给 PowerShell

安装完**立即验证**：

打开 CMD 执行：

```cmd
D:\uv\uv\uv.exe --version
```

能看到 `uv x.x.x` 就成功了。

---

## 3. （升级时可选）把旧的缓存搬过来

如果你这台机器**以前装过 uv**，C 盘 `%LOCALAPPDATA%\uv\cache` 里可能有旧缓存。想搬就搬（缓存只是加速，删掉也会自动重建，不是必须的）。

打开 CMD 执行：

```cmd
robocopy C:\Users\<你的用户名>\AppData\Local\uv\cache D:\uv\cache /MOVE /E
```

- `/MOVE` = 拷完删源文件（搬家）
- `/E` = 包含所有子目录

**注意**：如果旧缓存里有些文件以前是管理员权限的 uv 创建的、或正被运行中的进程占用（比如某 Python 服务），普通权限可能删不掉，会提示「拒绝访问 / 设备或资源忙」。先关掉相关进程；还不行就用**管理员 CMD** 重跑这条 robocopy。残留几个文件不影响使用。

---

## 4. 设置 3 个环境变量（用户级）

打开 CMD 执行：

```cmd
setx UV_CACHE_DIR "D:\uv\cache"
setx UV_TOOL_DIR "D:\uv\tools"
setx UV_TOOL_BIN_DIR "D:\uv\bin"
```

- `setx` = 写入**用户级**环境变量（持久保存，重启不丢）
- 三个变量各自管一块：缓存、工具环境、工具启动器（见开头表格）
- 不设哪个变量，对应那块就留在 C 盘默认位置

> ⚠️ `setx` 对**当前窗口不生效**，只对新开的窗口生效——所以后面要新开终端验证。
>
> 想用图形界面改也可以：`Win + R` → `sysdm.cpl` → 高级 → 环境变量 → 在「用户变量」里新增。

---

## 5. 把两个目录加进 PATH

**5.1 新装机器：** 把 uv 程序目录和工具启动器目录加到用户 PATH。

打开 CMD 执行：

```cmd
setx Path "%Path%;D:\uv\uv;D:\uv\bin"
```

- `%Path%` = 当前 CMD 的完整 PATH（系统 + 用户），在这基础上追加两个目录再写回用户 PATH
- 这条**只执行一次**即可，别重复跑（每次都会把当前值再累加一次）

> ⚠️ 两个注意：
> 1. 如果 PATH 很长（接近 1024 字符），`setx` 会**截断**。遇到这种情况改用 GUI（`sysdm.cpl`）手动追加最稳。
> 2. 这台机器如果**升级旧 uv**，`%Path%` 里可能还带着旧的 uv 路径，跑完这条后记得去 GUI 里把旧入口删掉（见 5.2）。

**5.2 升级旧 uv（可选清理）：** 先看看旧目录里有没有**其他工具**（尤其别误删 claude 之类）。

打开 CMD 执行：

```cmd
dir C:\Users\<你的用户名>\.local\bin
```

- 如果 `.local\bin` 里**只有 uv** 的三个 exe → 可以删掉：
  ```cmd
  del C:\Users\<你的用户名>\.local\bin\uv.exe C:\Users\<你的用户名>\.local\bin\uvx.exe C:\Users\<你的用户名>\.local\bin\uvw.exe
  ```
  再去 GUI（`sysdm.cpl`）里把 `C:\Users\<你的用户名>\.local\bin` 从用户 PATH 移除。
- 如果里面**还有别的工具**（比如 claude.exe）→ **只删 uv 那三个文件**，`.local\bin` 保留在 PATH 里，否则别的工具就找不到了。

**可调整**：不删旧 uv 也可以，但 PATH 里两个 uv 会以排在前面的为准，容易混乱，建议删。

---

## 6. 验证（新开一个 CMD 窗口）

环境变量和 PATH 只对**新开的窗口**生效，所以请新开 CMD，然后：

打开 CMD 执行：

```cmd
uv --version
uv cache dir
uv tool dir
```

三条都符合预期就大功告成：

| 命令 | 期望输出 |
|------|----------|
| `uv --version` | `uv x.x.x` |
| `uv cache dir` | `D:\uv\cache` |
| `uv tool dir` | `D:\uv\tools` |

> `UV_TOOL_BIN_DIR`（`D:\uv\bin`）没有专门的查询命令，验证方式：装一个工具看它是否落到 D 盘且能被找到。

打开 CMD 执行：

```cmd
uv tool install ruff
where ruff
```

- `where ruff` 期望输出 `D:\uv\bin\ruff.exe`，说明启动器位置和 PATH 都正确

---

## 7. 常见问题

| 问题 | 原因 / 解决 |
|------|------------|
| 新开 CMD 后 `uv` 还是旧版 | 窗口没重启，或 PATH 里旧 uv 排在新 uv 前面（去 GUI 删旧入口） |
| `uv self update` 报权限错误 | 程序在受保护目录才需要管理员；本指南放在普通目录，**正常不会遇到** |
| `uv cache dir` 还显示 C 盘路径 | `UV_CACHE_DIR` 没生效——确认 `setx` 成功、且窗口是**新开的** |
| 搬家时部分文件删不掉 | 被运行中的进程占用，关掉进程再删（见第 3 节） |
| `setx` 显示「命令太长」 | PATH 超过 1024 字符被截断，改用 GUI 修改（`sysdm.cpl`） |
| 想换回 C 盘默认安装 | 删掉 `UV_*` 三个变量 + PATH 里 `D:\uv\uv` 和 `D:\uv\bin`，再跑官方默认安装器 |

---

## 附：一条命令复习全流程

下面是「我的最终调整版」速查，可对照你的实际选择修改后使用（普通 CMD）：

```cmd
mkdir D:\uv\cache D:\uv\tools D:\uv\bin
set UV_INSTALL_DIR=D:\uv\uv
powershell -ExecutionPolicy Bypass -c "irm https://astral.sh/uv/install.ps1 | iex"
setx UV_CACHE_DIR "D:\uv\cache"
setx UV_TOOL_DIR "D:\uv\tools"
setx UV_TOOL_BIN_DIR "D:\uv\bin"
setx Path "%Path%;D:\uv\uv;D:\uv\bin"
```

然后**新开 CMD** 验证：

```cmd
uv --version
uv cache dir
uv tool dir
```
