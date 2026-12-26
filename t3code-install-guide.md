# T3 Code 装到 D 盘 + 工作区迁到 E 盘 —— 手把手安装指南（CMD 版）

> 本指南教你**一步一步手动执行命令**，把 T3 Code 安装到 `D:\Program Files\t3code`（而不是默认的 `%LOCALAPPDATA%\Programs\t3code`），同时把临时工作区 `scratch` 和 Git `worktrees` 迁移到 `E:\t3`，避免占满 C 盘。
> 只有第 1 步在 `D:\Program Files` 下建目录并赋权需要 **管理员 CMD**，后续全部在**普通 CMD** 里执行。
> 本机参考环境：T3 Code (Beta) `0.1.18`，安装目录 `D:\Program Files\t3code`，工作区目录 `E:\t3\scratch`、`E:\t3\worktrees`。

---

## 0. 先看最终效果（目标结构）

```
D:\Program Files\t3code
└── T3 Code (Beta).exe         ← 客户端程序本体（约 940 MB）

E:\t3
├── scratch                    ← 非 Git 临时对话的默认工作目录
└── worktrees                  ← Git Worktree 隔离工作区目录
```

| 用途 | 位置 | 说明 |
|------|------|------|
| 程序本体 | `D:\Program Files\t3code` | 通过 NSIS `/D=` 参数原生安装，后续自动更新也留在 D 盘 |
| 临时工作区（scratch） | `%USERPROFILE%\.t3\scratch` → `E:\t3\scratch` | 目录联接（Junction），实际占用 E 盘 |
| Git Worktree 目录 | `%USERPROFILE%\.t3\worktrees` → `E:\t3\worktrees` | 目录联接（Junction），实际占用 E 盘 |
| 配置与会话数据 | `%USERPROFILE%\.t3\userdata` | `settings.json`、`statev2.sqlite`、日志等，留在默认位置 |
| Electron 壳层缓存 | `%APPDATA%\t3code-v2` | 浏览器内核缓存（约 35 MB） |
| 更新安装包缓存 | `%LOCALAPPDATA%\t3code-updater` | 升级完可随时清理（通常 400~650 MB） |

> 提示：如果不想处理 `D:\Program Files` 的管理员权限，把下面所有 `D:\Program Files\t3code` 换成普通目录（例如 `D:\t3code`）即可跳过第 1 步。

---

## 1. 创建 D 盘安装目录并授予当前用户写入权限（关键）

`D:\Program Files` 默认只有管理员可写，而 T3 Code 是**当前用户级安装包**（`/currentuser`），且会在后台自动更新。如果不提前把目录写权限赋给当前用户，安装或后续自动更新都会报「拒绝访问」。

打开**管理员 CMD**（开始菜单搜索 `cmd` → 右键「以管理员身份运行」）执行：

```cmd
mkdir "D:\Program Files\t3code"
icacls "D:\Program Files\t3code" /grant "%USERNAME%:(OI)(CI)F" /T
```

每行做什么：
- `mkdir "D:\Program Files\t3code"` → 预先建好目标目录
- `icacls ... /grant "%USERNAME%:(OI)(CI)F" /T` → 给当前登录用户授予该目录及子目录/文件的**完全控制权限**（`OI` = 对象继承，`CI` = 容器继承，`F` = 完全控制）

验证权限已生效（普通 CMD 即可）：

```cmd
icacls "D:\Program Files\t3code"
```

输出中出现 `<电脑名>\<你的用户名>:(OI)(CI)(F)` 即表示赋权成功。

---

## 2. 安装 T3 Code 到 `D:\Program Files\t3code`

### 2.1 准备安装包

- **全新安装**：下载官方 Windows 安装包（例如放到 `D:\Downloads\T3Code-Setup.exe`）。
- **从 C 盘旧版迁移**：可以直接复制本机已缓存的安装包 `%LOCALAPPDATA%\t3code-updater\installer.exe` 到 `D:\Downloads\T3Code-Setup.exe` 备用，免重新下载。

### 2.2 （仅迁移旧安装时需要）卸载 C 盘旧版

1. **完全退出 T3 Code**（确认任务管理器中无 `T3 Code (Beta).exe` 和 `t3-resource-monitor.exe`）。
2. 在**普通 CMD** 执行卸载（⚠️ 不会删除 `%USERPROFILE%\.t3`，会话记录、配置与 MCP 都会完整保留）：

```cmd
"%LOCALAPPDATA%\Programs\t3code\Uninstall T3 Code (Beta).exe" /currentuser
```

### 2.3 使用 `/D=` 参数装到 D 盘（核心步骤）

打开**普通 CMD**（不要用管理员 CMD）执行：

```cmd
D:\Downloads\T3Code-Setup.exe /D=D:\Program Files\t3code
```

> ⚠️ **NSIS 参数铁律（非常重要）**：
> 1. `/D=` 必须放在整条命令的**最后**；
> 2. 等号后面的路径**千万不要加引号**（即使路径里带空格也不要加），在 CMD 下直接按上面写即可；
> 3. 如果在 PowerShell 里执行，因为空格会被拆参，必须这样写：
>    ```powershell
>    Start-Process -FilePath "D:\Downloads\T3Code-Setup.exe" -ArgumentList '/D=D:\Program Files\t3code'
>    ```

### 2.4 验证程序安装位置与注册表

打开普通 CMD 执行：

```cmd
dir "D:\Program Files\t3code\T3 Code (Beta).exe"
reg query HKCU\SOFTWARE\e9197887-efb3-55e0-985e-d6d3b5dd594a /v InstallLocation
```

期望结果：
- `D:\Program Files\t3code\T3 Code (Beta).exe` 存在
- 注册表 `InstallLocation` 显示为 `D:\Program Files\t3code`（说明后续自动更新也会直接装到 D 盘）

> 兜底方案：如果以后遇到某个版本安装包忽略了 `/D=` 仍装回 C 盘，可退出程序后用 `robocopy "%LOCALAPPDATA%\Programs\t3code" "D:\Program Files\t3code" /E /MOVE` + `mklink /J "%LOCALAPPDATA%\Programs\t3code" "D:\Program Files\t3code"` 迁移。

---

## 3. 将 `scratch` 和 `worktrees` 转移到 `E:\t3`（普通 CMD）

T3 Code 新建非 Git 临时对话时默认在 `%USERPROFILE%\.t3\scratch` 建目录，使用 Git Worktree 模式时默认在 `%USERPROFILE%\.t3\worktrees` 建目录。用目录联接（`mklink /J`）映射到 E 盘，**不需要管理员权限**，且对 T3 Code 完全透明。

> ⚠️ **操作前必须先完全退出 T3 Code**（否则当前打开的 scratch 目录会被进程占用，无法移动）。

### 3.1 全新安装（尚未生成 `scratch` / `worktrees`）

打开**普通 CMD** 执行：

```cmd
mkdir "E:\t3\scratch" "E:\t3\worktrees"
mkdir "%USERPROFILE%\.t3"
mklink /J "%USERPROFILE%\.t3\scratch" "E:\t3\scratch"
mklink /J "%USERPROFILE%\.t3\worktrees" "E:\t3\worktrees"
```

### 3.2 已有旧数据（从 C 盘搬到 E 盘）

先完全退出 T3 Code，再在**普通 CMD** 执行：

```cmd
mkdir "E:\t3\scratch" "E:\t3\worktrees"
robocopy "%USERPROFILE%\.t3\scratch" "E:\t3\scratch" /E /MOVE
mklink /J "%USERPROFILE%\.t3\scratch" "E:\t3\scratch"
robocopy "%USERPROFILE%\.t3\worktrees" "E:\t3\worktrees" /E /MOVE
mklink /J "%USERPROFILE%\.t3\worktrees" "E:\t3\worktrees"
```

- `/E /MOVE` → 连同子目录一起移动到 E 盘并移除原目录
- 如果 `robocopy` 执行完后原空目录还在、导致 `mklink /J` 提示「当文件已存在时，无法创建该文件」，先执行 `rmdir "%USERPROFILE%\.t3\scratch"`（或 `worktrees`）清掉空壳，再执行 `mklink /J`

### 3.3 验证目录联接

```cmd
dir /AL "%USERPROFILE%\.t3"
```

期望输出中同时看到两条：
```
<JUNCTION>     scratch [E:\t3\scratch]
<JUNCTION>     worktrees [E:\t3\worktrees]
```

> 说明：重新打开 T3 Code 后，设置页「工作副本」里文字仍会显示 `C:\Users\<你>\.t3\scratch`，这是正常的；底层实际读写和空间占用全部落在 `E:\t3\scratch`。

---

## 4. 日常维护、清理与卸载

### 4.1 清理更新安装包缓存（可释放约 400~650 MB）

每次安装或自动升级完成后，`%LOCALAPPDATA%\t3code-updater` 会残留历史安装包和临时下载文件，确认当前版本运行正常后可直接清理：

```cmd
rmdir /s /q "%LOCALAPPDATA%\t3code-updater"
```

### 4.2 关键数据目录速查

- 核心配置（Provider / MCP）：`%USERPROFILE%\.t3\userdata\settings.json`
- 会话主数据库：`%USERPROFILE%\.t3\userdata\statev2.sqlite`
- 运行日志：`%USERPROFILE%\.t3\userdata\logs`

### 4.3 卸载与安全移除联接

1. 完全退出 T3 Code。
2. 卸载程序：
   ```cmd
   "D:\Program Files\t3code\Uninstall T3 Code (Beta).exe" /currentuser
   ```
3. 如需取消 `scratch` / `worktrees` 联接（⚠️ 只删联接本身、**保留 E 盘文件**，必须用 `rmdir`，**不要加 `/s`**）：
   ```cmd
   rmdir "%USERPROFILE%\.t3\scratch"
   rmdir "%USERPROFILE%\.t3\worktrees"
   ```

---

## 5. 常见问题

| 现象 | 原因 / 解决 |
|------|------------|
| 安装或自动更新报「拒绝访问」 | 没做第 1 步的 `icacls` 赋权，或 T3 Code 还在后台运行 |
| 跑完安装包还是装在了 C 盘 | ① `/D=` 后面加了引号；② 在 PowerShell 直接敲了含空格的 `/D=`；③ 没先卸载 C 盘旧版导致读了旧注册表 `InstallLocation` |
| 迁移 `scratch` 时 `robocopy` 提示文件被占用 | T3 Code 或其子进程还在运行；彻底退出程序并用任务管理器确认无残留后再执行 |
| 迁移后 T3 Code 界面里仍显示 `C:\Users\...\.t3\scratch` | 正常现象，界面显示的是逻辑入口路径，实际文件已落盘在 `E:\t3\scratch` |
| 担心删联接会把 E 盘文件一起删掉 | 对 Junction 执行 `rmdir "%USERPROFILE%\.t3\scratch"` 只删除联接入口，不会动 `E:\t3\scratch` 里的内容 |

---

## 6. 安装检查清单

- [ ] 管理员 CMD 已建好 `D:\Program Files\t3code` 并用 `icacls` 给当前用户授完全控制权限
- [ ] 使用 `/D=D:\Program Files\t3code` 完成安装，`D:\Program Files\t3code\T3 Code (Beta).exe` 存在
- [ ] 注册表 `HKCU\SOFTWARE\e9197887-efb3-55e0-985e-d6d3b5dd594a\InstallLocation` 指向 `D:\Program Files\t3code`
- [ ] `dir /AL "%USERPROFILE%\.t3"` 显示 `scratch` → `E:\t3\scratch`、`worktrees` → `E:\t3\worktrees`
- [ ] 启动 T3 Code 正常，旧更新缓存 `%LOCALAPPDATA%\t3code-updater` 已按需清理

---

## 附：新装机器一键速查命令

**① 管理员 CMD：**

```cmd
mkdir "D:\Program Files\t3code"
icacls "D:\Program Files\t3code" /grant "%USERNAME%:(OI)(CI)F" /T
```

**② 普通 CMD（安装 + 建工作区联接）：**

```cmd
D:\Downloads\T3Code-Setup.exe /D=D:\Program Files\t3code
mkdir "E:\t3\scratch" "E:\t3\worktrees"
mkdir "%USERPROFILE%\.t3"
mklink /J "%USERPROFILE%\.t3\scratch" "E:\t3\scratch"
mklink /J "%USERPROFILE%\.t3\worktrees" "E:\t3\worktrees"
```

**③ 普通 CMD 验证：**

```cmd
dir "D:\Program Files\t3code\T3 Code (Beta).exe"
reg query HKCU\SOFTWARE\e9197887-efb3-55e0-985e-d6d3b5dd594a /v InstallLocation
dir /AL "%USERPROFILE%\.t3"
```
