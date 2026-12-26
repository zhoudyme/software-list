# agy（Antigravity CLI）装到 D 盘 —— 手把手安装指南（CMD 版）

> 本指南教你**一步一步手动执行命令**，把 `agy`（Google Antigravity CLI）安装到 `D:\Program Files\agy`（而不是默认的 `%LOCALAPPDATA%\agy`）。
> 只有第 1 步在 `D:\Program Files` 下建目录并赋权需要 **管理员 CMD**，后续全部在**普通 CMD** 里执行。
> 本机参考环境：`agy` CLI `1.6.3`，安装目录 `D:\Program Files\agy`。

---

## 0. 先看最终效果（目标结构）

```
D:\Program Files\agy
└── bin
    └── agy.exe      ← agy CLI 单文件本体（约 320 MB，支持后台自更新）
```

| 用途 | 位置 | 说明 |
|------|------|------|
| 程序本体 | `D:\Program Files\agy\bin\agy.exe` | 实际占用 D 盘空间 |
| 兼容入口（方案一） | `%LOCALAPPDATA%\agy` → `D:\Program Files\agy` | 目录联接（Junction），不占 C 盘空间 |
| 用户 PATH | `%LOCALAPPDATA%\agy\bin`（方案一）或 `D:\Program Files\agy\bin`（方案二） | 官方安装脚本自动写入 |
| CLI 配置 | `%USERPROFILE%\.gemini\antigravity-cli\settings.json` | 体积很小，留在默认位置即可 |
| 临时下载目录 | `%LOCALAPPDATA%\antigravity\staging` | 仅安装时使用，装完脚本自动清理 |

> 提示：如果不想处理 `D:\Program Files` 的管理员权限，把下面所有 `D:\Program Files\agy` 换成普通目录（例如 `D:\agy`）即可跳过第 1 步。

---

## 1. 创建目标目录并授予当前用户写入权限（关键）

`D:\Program Files` 默认只有管理员可写，而 `agy` CLI 是**当前用户级程序**，且会在后台自动自更新（替换 `agy.exe`）。如果不提前把目录写权限赋给当前用户，安装或后续自动更新都会报「拒绝访问」。

打开**管理员 CMD**（开始菜单搜索 `cmd` → 右键「以管理员身份运行」）执行：

```cmd
mkdir "D:\Program Files\agy"
icacls "D:\Program Files\agy" /grant "%USERNAME%:(OI)(CI)F" /T
```

每行做什么：
- `mkdir "D:\Program Files\agy"` → 在 `D:\Program Files` 下预先建好目标目录
- `icacls ... /grant "%USERNAME%:(OI)(CI)F" /T` → 给当前登录用户授予该目录及未来所有子目录/文件的**完全控制权限**（`OI` = 对象继承，`CI` = 容器继承，`F` = 完全控制）

验证权限已生效（普通 CMD 即可）：

```cmd
icacls "D:\Program Files\agy"
```

输出中出现 `<电脑名>\<你的用户名>:(OI)(CI)(F)` 即表示赋权成功。

---

## 2. 安装 agy CLI 到 D 盘（两种方案二选一）

以下操作全部在**普通 CMD** 中执行（不要用管理员 CMD，否则环境变量会写到管理员账户下）。

### 方案一：目录联接法（推荐，本机当前方案）

**优点**：保留默认路径 `%LOCALAPPDATA%\agy` 作为入口，实际文件全部落到 `D:\Program Files\agy`，无需手动改 PATH，后续重跑官方安装脚本也不会回流到 C 盘。

#### 2.1.1 重装系统 / 全新安装

先建好目录联接，再运行官方安装脚本：

```cmd
mklink /J "%LOCALAPPDATA%\agy" "D:\Program Files\agy"
powershell -ExecutionPolicy Bypass -c "irm https://antigravity.google/cli/install.ps1 | iex"
```

每行做什么：
- `mklink /J "%LOCALAPPDATA%\agy" "D:\Program Files\agy"` → 建立目录联接（Junction），普通权限即可执行；之后所有写入 `%LOCALAPPDATA%\agy` 的文件都会直接落到 D 盘
- 第二行 → 下载并执行官方安装脚本，自动检测架构（`windows_amd64`）、下载并校验 SHA512、把 `agy.exe` 写入 `D:\Program Files\agy\bin\agy.exe`，并将 `%LOCALAPPDATA%\agy\bin` 加入用户 PATH

#### 2.1.2 已有旧安装（从 C 盘迁移到 D 盘）

如果之前已经默认装在 C 盘 `%LOCALAPPDATA%\agy`：

1. **先关闭所有正在运行的 `agy` 进程**（否则 `agy.exe` 被占用，无法移动）。打开 CMD 确认无残留进程：

```cmd
tasklist /fi "imagename eq agy.exe"
```

看到「信息: 没有运行的任务匹配指定标准。」即可继续。

2. 把原目录完整搬到 D 盘，再在原位置补建目录联接：

```cmd
robocopy "%LOCALAPPDATA%\agy" "D:\Program Files\agy" /E /MOVE
mklink /J "%LOCALAPPDATA%\agy" "D:\Program Files\agy"
```

- `/E /MOVE` → 连同子目录一起移动并清理原目录
- 如果 `robocopy` 跑完后 `%LOCALAPPDATA%\agy` 空目录还在，先执行 `rmdir "%LOCALAPPDATA%\agy"` 再执行 `mklink /J`

---

### 方案二：官方 `--dir` 参数直装（不建目录联接）

官方安装脚本原生支持 `--dir` 参数，且会自动调用 `agy.exe install --dir <目录>` 将目标目录加入用户 PATH。如果不想建目录联接，可直接这样装（全新安装，普通 CMD）：

```cmd
powershell -ExecutionPolicy Bypass -c "& ([scriptblock]::Create((irm https://antigravity.google/cli/install.ps1))) --dir 'D:\Program Files\agy\bin'"
```

- `--dir 'D:\Program Files\agy\bin'` → 直接把 `agy.exe` 装到 `D:\Program Files\agy\bin\agy.exe`，并写入用户 PATH
- 注意：`irm ... | iex` 无法直接传参，因此用 `scriptblock::Create` 包装后传入 `--dir`

---

## 3. 验证安装（新开一个普通 CMD）

环境变量 `Path` 变更只对**新开的窗口**生效，请**新开一个普通 CMD** 执行：

```cmd
where agy
agy --version
dir "D:\Program Files\agy\bin"
```

如果用的是**方案一（目录联接）**，再额外确认联接指向正确：

```cmd
dir /AL "%LOCALAPPDATA%" | findstr /i "agy"
```

期望输出对照：

| 命令 | 期望输出 |
|------|----------|
| `where agy` | 方案一：`C:\Users\<你>\AppData\Local\agy\bin\agy.exe`<br>方案二：`D:\Program Files\agy\bin\agy.exe` |
| `agy --version` | `1.6.3`（或当前最新版本号） |
| `dir "D:\Program Files\agy\bin"` | 能看到 `agy.exe` |
| `dir /AL "%LOCALAPPDATA%" \| findstr /i "agy"` | `<JUNCTION> agy [D:\Program Files\agy]`（仅方案一） |

---

## 4. 首次登录与使用

新开 CMD 运行：

```cmd
agy
```

按终端提示在浏览器中完成 Google / Workspace / 企业 SSO 账号登录即可开始使用。常用退出方式：输入 `/exit` 或按两次 `Ctrl + D`。

---

## 5. 维护、清理与卸载

### 5.1 清理自动更新残留的 `.old` 文件

`agy.exe` 在后台自动升级时，会把旧版重命名为 `agy.exe.<时间戳>.old`（每个约 280~300 MB）留在 `bin` 目录里。确认新版本正常且当前无 `agy.exe` 运行时，可随时删掉腾空间：

```cmd
del "D:\Program Files\agy\bin\agy.exe.*.old"
```

### 5.2 卸载 / 重装

1. 先退出所有 `agy.exe` 进程。
2. 如果用了方案一，先**安全移除目录联接**（⚠️ 必须用 `rmdir`，**不要用 `rd /s`**）：

```cmd
rmdir "%LOCALAPPDATA%\agy"
```

3. 删除 D 盘程序目录：

```cmd
rmdir /s /q "D:\Program Files\agy"
```

4. 如需彻底清除用户配置，可按需删除 `%USERPROFILE%\.gemini\antigravity-cli`。
5. 若要强制重新安装，删掉 `agy.exe` 后重新执行第 2 步即可。

---

## 6. 常见问题

| 现象 | 原因 / 解决 |
|------|------------|
| 安装或自动更新报 `Permission denied` / 拒绝访问 | 未执行第 1 步的 `icacls` 赋权，或 `agy.exe` 正在运行被占用 |
| 装完后新开 CMD 提示 `'agy' 不是内部或外部命令` | 未重启终端，或 PATH 未写入；按 `Win + R` → `sysdm.cpl` → 高级 → 环境变量，在「用户变量 → Path」手动添加 `%LOCALAPPDATA%\agy\bin`（方案一）或 `D:\Program Files\agy\bin`（方案二） |
| 下载脚本或二进制报网络/DNS 错误 | 需要可用的代理环境；在当前 CMD 先设置代理再执行：<br>`set HTTP_PROXY=http://127.0.0.1:7890` 和 `set HTTPS_PROXY=http://127.0.0.1:7890`（端口按本机代理改） |
| 安装脚本提示 `'agy.exe' is already installed` | 脚本检测到目标路径已存在 `agy.exe` 会跳过安装；强制重装前先删除该文件 |
| 迁移时 `robocopy` 提示文件被占用 | 还有 `agy.exe` 进程在后台运行；先关闭相关进程并用 `tasklist /fi "imagename eq agy.exe"` 确认 |
| 担心删联接会把 D 盘文件删掉 | 对 Junction 执行 `rmdir "%LOCALAPPDATA%\agy"` 只删除联接本身，不会影响 `D:\Program Files\agy` 里的文件 |

---

## 7. 安装检查清单

- [ ] 管理员 CMD 已建好 `D:\Program Files\agy` 并用 `icacls` 给当前用户授完全控制权限
- [ ] 已通过方案一（`mklink /J` + 官方脚本）或方案二（`--dir`）安装 `agy.exe`
- [ ] `D:\Program Files\agy\bin\agy.exe` 存在
- [ ] 新开普通 CMD 中 `where agy` 路径正确，`agy --version` 正常输出版本号
- [ ] （方案一）`dir /AL "%LOCALAPPDATA%"` 可见 `agy` 指向 `D:\Program Files\agy`
- [ ] 运行 `agy` 可正常启动并完成登录

---

## 附：新装机器一键速查命令（方案一）

**① 管理员 CMD：**

```cmd
mkdir "D:\Program Files\agy"
icacls "D:\Program Files\agy" /grant "%USERNAME%:(OI)(CI)F" /T
```

**② 普通 CMD：**

```cmd
mklink /J "%LOCALAPPDATA%\agy" "D:\Program Files\agy"
powershell -ExecutionPolicy Bypass -c "irm https://antigravity.google/cli/install.ps1 | iex"
```

**③ 新开普通 CMD 验证：**

```cmd
where agy
agy --version
dir /AL "%LOCALAPPDATA%" | findstr /i "agy"
```
