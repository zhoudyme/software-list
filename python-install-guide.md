# Python 装到 D 盘 + pip 缓存放 E 盘 —— 手把手安装指南

> 本指南教你**一步一步手动执行**，把 Python 本体装到 D 盘、pip 下载缓存放到 E 盘。
> 全程在 **CMD（命令提示符）** 里执行；只有装到 `Program Files` 这一步需要管理员权限，其余不需要。
> 每步都有「打开 CMD 执行：」标注，每行命令都有解释，方便你调整。
> 文中以 **Python 3.15** 为例，换版本号照着改即可。

---

## 0. 先看最终效果（目标结构）

| 用途 | 位置 | 说明 |
|------|------|------|
| Python 本体 | `D:\Program Files\Python315` | `python.exe`、`Lib\site-packages` 等 |
| pip 下载缓存 | `E:\Python\pip-cache` | `pip install` 下载的 wheel、索引缓存，可随时清空重建 |
| 已装的第三方包 | `D:\Program Files\Python315\Lib\site-packages` | 跟着 Python 本体在 D 盘 |
| 用户级包（`pip install --user`） | `C:\Users\<你>\AppData\Roaming\Python\Python315\site-packages`（默认） | 见第 5 节可改 |

对应环境变量：

```
PIP_CACHE_DIR = E:\Python\pip-cache
```

> 关键点：Python 装在 `Program Files` 受保护目录，**安装那一步要管理员 CMD**；装完之后日常 `pip install` 等普通权限即可（包写进 `site-packages`？—— 注意：普通用户对 Program Files 只有读权限，所以 `pip install` 需要管理员或装到用户目录，详见第 6 节）。

---

## 1. 背景：Python 的默认位置

- 官方安装器默认装到 `C:\Users\<你>\AppData\Local\Programs\Python\Python315`（仅当前用户），或 `C:\Program Files\Python315`（所有用户，需管理员）
- pip 的下载缓存默认在 `C:\Users\<你>\AppData\Local\pip\cache`，**与 Python 装在哪无关**，所以要单独用 `PIP_CACHE_DIR` 改
- `pip install --user` 的用户级包目录默认在 `C:\Users\<你>\AppData\Roaming\Python\Python315\site-packages`

查一下现状：

打开 CMD 执行：

```cmd
where python
python --version
python -m pip --version
python -m pip cache dir
```

| 命令 | 看什么 |
|------|--------|
| `where python` | Python 装在哪、PATH 里是否生效 |
| `python --version` | 版本 |
| `python -m pip --version` | pip 是否可用、从哪加载 |
| `python -m pip cache dir` | pip 缓存当前指向哪 |

---

## 2. 下载并安装 Python（装到 D 盘）

去官网下载对应版本的 Windows 安装包：

> https://www.python.org/downloads/windows/ （64 位 Windows 选 `Windows installer (64-bit)`）

**图形界面安装步骤：**

1. 双击安装包，**先勾选底部 `Add python.exe to PATH`** ✅（不勾就得自己配 PATH）
2. 点 **Customize installation**
3. 「Optional Features」页保持默认（`pip` 必须勾，其余按需）→ Next
4. 「Advanced Options」页：
   - 勾 `Install Python 3.15 for all users`（装到 Program Files 并写入系统 PATH；**需要管理员**）
   - **Customize install location** 填 `D:\Program Files\Python315`
   - 点 Install
5. 若弹出 UAC，点「是」

**静默安装版（可选，管理员 CMD 执行）：**

打开 CMD 执行（管理员）：

```cmd
python-3.15.3-amd64.exe /quiet InstallAllUsers=1 TargetDir="D:\Program Files\Python315" PrependPath=1 Include_pip=1
```

- `/quiet` = 无界面；`InstallAllUsers=1` = 所有用户 + 系统 PATH；`TargetDir` = 安装目录；`PrependPath=1` = 加入 PATH；`Include_pip=1` = 装 pip

**可调整**：不想用管理员权限，可以把目录换成普通目录（如 `D:\Python315`），安装页不勾 `for all users`（装成当前用户）。这样全程普通权限，但 PATH 会加在用户级，效果一样。

---

## 3. 验证 Python 安装

**新开一个 CMD 窗口**（PATH 对旧窗口不生效），打开 CMD 执行：

```cmd
where python
python --version
python -m pip --version
```

期望：

| 命令 | 期望输出 |
|------|----------|
| `where python` | `D:\Program Files\Python315\python.exe` |
| `python --version` | `Python 3.15.3` |
| `python -m pip --version` | `pip 26.x from D:\Program Files\Python315\Lib\site-packages\pip ...` |

---

## 4. 把 pip 缓存放到 E 盘

创建缓存目录并设置用户级环境变量。

打开 CMD 执行：

```cmd
mkdir E:\Python\pip-cache
setx PIP_CACHE_DIR "E:\Python\pip-cache"
```

- `mkdir` = 新建缓存目录
- `setx` = 写入**用户级**环境变量（持久保存，重启不丢）
- 不设的话 pip 缓存默认在 `C:\Users\<你>\AppData\Local\pip\cache`

**新开一个 CMD 窗口**验证：

打开 CMD 执行：

```cmd
python -m pip cache dir
```

期望输出 `E:\Python\pip-cache`。

> 想用 pip 自己的配置文件（不依赖环境变量）也可以：
> ```cmd
> python -m pip config set global.cache-dir "E:\Python\pip-cache"
> ```
> 这会写进 `C:\Users\<你>\AppData\Roaming\pip\pip.ini`，效果一样。二选一即可，推荐环境变量那种。

### 4.1 搬运已有缓存（可选）

如果 C 盘已有旧缓存：

打开 CMD 执行：

```cmd
robocopy C:\Users\<你的用户名>\AppData\Local\pip\cache E:\Python\pip-cache /MOVE /E
```

- `/MOVE` = 拷完删源；`/E` = 含所有子目录
- 缓存只是加速，也可以直接删掉让它以后自动重建

---

## 5. 重要：普通用户 `pip install` 会落到 C 盘（默认行为）

Python 装在 `D:\Program Files\Python315` 时，`Lib\site-packages` 普通用户**不可写**（实测确认）。
此时直接跑 `pip install xxx`，pip 会自动打印：

```
Defaulting to user installation because normal site-packages is not writeable
```

并装到**用户级包目录**（默认在 **C 盘**）：

```
C:\Users\<你>\AppData\Roaming\Python\Python315\site-packages
```

想让这类安装也不进 C 盘，设用户级环境变量 `PYTHONUSERBASE`（用户级 site-packages 变成 `%PYTHONUSERBASE%\Python315\site-packages`）：

打开 CMD 执行：

```cmd
setx PYTHONUSERBASE "E:\Python\user-base"
```

- 设置后**新开 CMD** 生效，可用 `python -m site --user-site` 验证 → 期望 `E:\Python\user-base\Python315\site-packages`
- 不设也能用，只是 `pip install` 装的包默认落在 C 盘用户目录

---

## 6. 几种 `pip install` 的目标位置对比

| 方式 | 包实际装到哪 | 需要管理员? | 推荐度 |
|------|-------------|-----------|--------|
| 普通 `pip install xxx`（Program Files 不可写时自动降级 user install） | 用户级 `%PYTHONUSERBASE%\...`（不设则 C 盘） | 否 | 可接受（设了 `PYTHONUSERBASE` 后在 E 盘） |
| **管理员 CMD** 里 `pip install xxx` | `D:\Program Files\Python315\Lib\site-packages` | ✅ 要 | 一般 |
| **虚拟环境** `python -m venv` + 在里面 `pip install` | 你指定的 venv 目录（建在 D 或 E 盘） | 否 | ✅ **最推荐** |

虚拟环境示例：

打开 CMD 执行：

```cmd
python -m venv D:\venv\myproj
D:\venv\myproj\Scripts\activate.bat
pip install requests
```

- 第一个命令在 D 盘建隔离环境；第二个激活（提示符前会出现 `(myproj)`）；之后 `pip install` 全进 `D:\venv\myproj\Lib\site-packages`，不动 C 盘、不要管理员

---

## 7. 完整验证清单（新开 CMD）

打开 CMD 执行：

```cmd
where python
python --version
python -m pip --version
python -m pip cache dir
python -m site --user-site
```

| 命令 | 期望 |
|------|------|
| `where python` | `D:\Program Files\Python315\python.exe` |
| `python --version` | `Python 3.15.x` |
| `python -m pip --version` | `pip 26.x from D:\Program Files\Python315\Lib\site-packages\pip ...` |
| `python -m pip cache dir` | `E:\Python\pip-cache` |
| `python -m site --user-site` | `E:\Python\user-base\Python315\site-packages`（设了 `PYTHONUSERBASE` 后） |

---

## 8. 常见问题

| 问题 | 原因 / 解决 |
|------|------------|
| 新开 CMD 后 `python` 找不到 | 安装时没勾 `Add python.exe to PATH`；重新运行安装包选 Modify → 勾 Add to PATH，或手动把 `D:\Program Files\Python315` 和 `...\Scripts` 加入 PATH |
| `pip` 命令找不到 | `python -m pip` 一定可用；`pip.exe` 在 `D:\Program Files\Python315\Scripts`，把该目录加进 PATH 即可 |
| 装完包提示 `Defaulting to user installation` | 正常：Program Files 的 site-packages 普通用户不可写，pip 自动装到用户目录（见第 5 节） |
| `pip cache dir` 还是显示 C 盘 | `PIP_CACHE_DIR` 对新窗口才生效；确认 `setx` 成功、且窗口是**新开的** |
| 重装 Python 要重新设 `PIP_CACHE_DIR` / `PYTHONUSERBASE` 吗 | **不用**：都是用户级环境变量，不随 Python 卸载消失（换电脑 / 换 Windows 账户才要重设） |
| 想清空 pip 缓存 | `python -m pip cache purge`（清完下次装包自动重建） |
| 想恢复 C 盘默认 | 删除 `PIP_CACHE_DIR` / `PYTHONUSERBASE` 环境变量（或 `setx VAR ""`） |

---

## 附：一条命令复习全流程

下面是速查版（普通 CMD；安装那步见第 2 节的向导或静默命令）：

```cmd
:: 1) 安装 Python（管理员 CMD，静默版）
python-3.15.3-amd64.exe /quiet InstallAllUsers=1 TargetDir="D:\Program Files\Python315" PrependPath=1 Include_pip=1

:: 2) 建 pip 缓存目录 + 设环境变量
mkdir E:\Python\pip-cache
setx PIP_CACHE_DIR "E:\Python\pip-cache"

:: 3) 让 pip install 的用户级包也不进 C 盘
setx PYTHONUSERBASE "E:\Python\user-base"
```

然后**新开 CMD** 验证：

```cmd
where python
python --version
python -m pip cache dir
python -m site --user-site
```
