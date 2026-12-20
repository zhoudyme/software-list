# Docker Desktop 装到 D 盘 —— 手把手安装指南（CMD 版）

> 本指南教你**一步一步手动执行命令**，把 Docker Desktop 默认安装到 `D:\Program Files\Docker`（而不是默认的 `C:\Program Files\Docker\Docker`）。
> Docker Desktop 安装需要 **管理员权限**，全程在**管理员 CMD** 里执行。
> 装完后的数据盘位置（镜像/容器数据）也一并说明，建议放到 D/E 盘，避免占满 C 盘。
> 本机参考环境：Docker Desktop 4.99.0（245822），WSL2 后端，安装目录 `D:\Program Files\Docker`。

---

## 0. 先看最终效果（目标结构）

| 用途 | 位置 | 说明 |
|------|------|------|
| 程序本体 | `D:\Program Files\Docker` | 安装器 `--installation-dir` 指定的目录 |
| 命令行工具 | `D:\Program Files\Docker\resources\bin` | `docker.exe`、`docker-compose.exe`、`kubectl.exe` 等，安装器自动加入 PATH |
| 镜像/容器数据（WSL2 磁盘） | `E:\Docker\DockerDesktopWSL` | 第 5 步设置，本机当前配置 |
| 用户配置与日志 | `%APPDATA%\Docker`、`%LOCALAPPDATA%\Docker` | 配置 `settings-store.json`，安装日志 `install-log.txt` |

> 注意：本机安装目录就是 `D:\Program Files\Docker`（**没有**再套一层 `Docker` 子目录）。
> Docker Desktop 默认装在 `C:\Program Files\Docker\Docker`，下面用 `--installation-dir` 改成 D 盘。

---

## 1. 前置条件：启用 WSL2

Docker Desktop 使用 WSL2 后端，先确认 WSL2 已就绪。打开**管理员 CMD** 执行：

```cmd
wsl --version
```

- 能看到 WSL 版本号（WSL 2.x）即可。
- 如果提示未安装，执行下面命令安装 WSL2 并重启电脑：

```cmd
wsl --install
wsl --update
```

- 如果 `wsl --version` 报错但 `wsl -l -v` 有输出，也说明可用；执行 `wsl --update` 升级到最新版。

再确认 WSL 里没有残留的同名发行版（如 `docker-desktop`），有的话先卸载旧版 Docker Desktop（见第 7 步）。

---

## 2. 下载安装包

到官网下载 Windows 版安装包：

- 下载地址：<https://www.docker.com/products/docker-desktop/>
- 得到文件：`Docker Desktop Installer.exe`（本机版本为 4.99.0）
- 建议放到普通目录，例如 `D:\Downloads`，下面命令按这个路径写，放别处就改路径。

> 安装器启动后会联网下载组件到 `%TEMP%\DockerDesktopInstallers`，需要网络可用。

---

## 3. 安装到 D:\Program Files\Docker（核心步骤）

打开**管理员 CMD**（开始菜单搜索 cmd → 右键「以管理员身份运行」）执行：

```cmd
cd /d D:\Downloads
"Docker Desktop Installer.exe" install --accept-license --backend=wsl-2 --installation-dir="D:\Program Files\Docker" --quiet
```

每行/每个参数做什么：

- `cd /d D:\Downloads` → 切到安装包所在目录
- `install` → 命令行安装模式（不弹图形界面）
- `--accept-license` → 同意许可协议
- `--backend=wsl-2` → 使用 WSL2 后端（推荐，性能好）
- `--installation-dir="D:\Program Files\Docker"` → **关键参数**：把程序装到 D 盘指定目录；目录不存在会自动创建
- `--quiet` → 静默安装，不弹界面；去掉它会显示进度界面

> 如果更喜欢图形界面：直接双击 `Docker Desktop Installer.exe`，在安装选项里取消/勾选「Use WSL 2 instead of Hyper-V」后安装，默认会装到 C 盘；要装到 D 盘请用上面的命令行方式，参数最可靠。
>
> 安装完成后，安装器会提示**注销/重启电脑**，按提示重启一次。

**验证安装位置与版本**（重新打开 CMD）：

```cmd
dir "D:\Program Files\Docker\Docker Desktop.exe"
"D:\Program Files\Docker\resources\bin\docker.exe" --version
```

- 第一条能看到 `Docker Desktop.exe` 存在
- 第二条能看到 `Docker version xx.x.x, build xxxxxxx`（本机为 `29.9.3`）
- 再执行 `where docker` 应输出 `D:\Program Files\Docker\resources\bin\docker.exe`

**查看安装日志确认目录**（可选）：

```cmd
findstr /i "installation-dir" "%LOCALAPPDATA%\Docker\install-log.txt"
```

日志里会出现 `CommandLine: ... --installation-dir="D:\Program Files\Docker"` 即表示按 D 盘路径安装。

---

## 4. 首次启动 Docker Desktop

1. 开始菜单打开 **Docker Desktop**（首次启动会要求登录 Docker 账号，可点「Skip」跳过）。
2. 等待左下角引擎状态变为 **Running**（绿色）。
3. 打开 CMD 验证引擎可用：

```cmd
docker version
docker ps
```

能看到 Client 和 Server 两段版本信息，且 `docker ps` 不报错，说明 Docker 正常工作。

---

## 5. 把镜像/容器数据放到其他盘（建议）

程序装在 D 盘后，镜像和容器的数据默认还在 C 盘（WSL2 虚拟磁盘）。本机把数据放到了 `E:\Docker\DockerDesktopWSL`，避免占 C 盘。

### 方式一：图形界面（推荐）

Docker Desktop → 右上角 **Settings**（齿轮）→ **Resources** → **Advanced** → **Disk image location**：

- 改为 `E:\Docker\DockerDesktopWSL`（先建好该目录）
- 点 **Apply & Restart**

对应配置文件 `%APPDATA%\Docker\settings-store.json` 中的 `"CustomWslDistroDir": "E:\\Docker\\DockerDesktopWSL"`。

### 方式二：安装时直接指定（重装时可用）

在安装命令里加参数：

```cmd
"Docker Desktop Installer.exe" install --accept-license --backend=wsl-2 --installation-dir="D:\Program Files\Docker" --wsl-default-data-root="E:\Docker\DockerDesktopWSL" --quiet
```

> 注意：如果已有容器/镜像数据，更改磁盘位置会迁移数据或需要重新拉取镜像，建议在装完还没拉镜像时设置。

---

## 6. 本机常用设置（可选，与当前配置保持一致）

Docker Desktop → **Settings**：

- **General**：取消 **Start Docker Desktop when you sign in to your computer**（本机 `AutoStart: false`，不随开机自启）
- **Resources → File Sharing**：添加并勾选 `E:` 盘（挂载 `E:\Docker\Data\MySQL` 等目录需要）
- **Software Updates**：可关闭自动更新（本机 `DisableUpdate: true`）

设置完点 **Apply & Restart**。

---

## 7. 卸载 / 重装

### 7.1 卸载旧版 Docker Desktop

管理员 CMD 执行：

```cmd
"D:\Program Files\Docker\Docker Desktop Installer.exe" uninstall --installation-dir="D:\Program Files\Docker"
```

> 若程序不在 D 盘，改成实际安装路径；也可以从「设置 → 应用 → 已安装的应用」里卸载 Docker Desktop。

### 7.2 清理残留（仅当重装报错时）

- 删除旧安装目录 `D:\Program Files\Docker`（确认无进程占用，必要时重启后再删）
- 清理 WSL 残留发行版：

```cmd
wsl --list -v
wsl --unregister docker-desktop
```

- 如需彻底重置配置，删除 `%APPDATA%\Docker` 和 `%LOCALAPPDATA%\Docker`

### 7.3 重装

按第 3 步重新执行安装命令即可。

---

## 8. 常见问题

| 现象 | 处理 |
|------|------|
| 安装命令一闪而过 / 失败 | 查看 `%LOCALAPPDATA%\Docker\install-log.txt` 或 `install-log.0.txt` 中的错误信息 |
| 提示需要重启 | 重启后重新执行安装命令 |
| 提示 `D:\Program Files\Docker` 无法删除或写入 | 确认已退出 Docker Desktop 及 `com.docker.service` 服务，重启电脑后再试 |
| 安装后 `docker` 命令找不到 | 关闭并重新打开 CMD；或检查系统 PATH 是否包含 `D:\Program Files\Docker\resources\bin` |
| 引擎一直 Starting | 确认 BIOS 已开启虚拟化；执行 `wsl --update` 后重启 Docker Desktop |
| 拉镜像慢/失败 | Settings → Docker Engine 配置镜像加速源，或检查代理设置 |

---

## 9. 安装检查清单

- [ ] WSL2 已安装并可用（`wsl --version`）
- [ ] 使用 `--installation-dir="D:\Program Files\Docker"` 安装
- [ ] `D:\Program Files\Docker\Docker Desktop.exe` 存在
- [ ] `where docker` 指向 `D:\Program Files\Docker\resources\bin\docker.exe`
- [ ] Docker Desktop 启动后引擎 Running，`docker ps` 正常
- [ ] 数据盘位置已改为 `E:\Docker\DockerDesktopWSL`（可选）
- [ ] E 盘共享权限已添加（使用 E 盘挂载时需要）
