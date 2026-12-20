# Docker MySQL 8.4 使用与重装恢复手册

本手册用于记录本机 Docker 部署 MySQL 的配置与恢复流程，方便重装系统或更换电脑后快速还原。

## 1. 环境与目录结构

### 核心路径

| 用途 | 路径 |
| :--- | :--- |
| Compose 配置目录 | `E:\Docker\Compose` |
| Compose 配置文件 | `E:\Docker\Compose\docker-compose.yml` |
| 数据持久化根目录 | `E:\Docker\Data\MySQL` |
| 数据目录（挂载到 `/var/lib/mysql`） | `E:\Docker\Data\MySQL\data` |
| 配置目录（挂载到 `/etc/mysql/conf.d`） | `E:\Docker\Data\MySQL\conf` |
| 日志目录（挂载到 `/var/log/mysql`） | `E:\Docker\Data\MySQL\log` |

### 基本信息

- 镜像版本：`mysql:8.4.13.1`
- 容器名称：`mysql-docker`
- Root 密码：`123456`（如已修改，请以实际为准）
- 端口映射：
  - `3306:3306`（传统 MySQL 协议，客户端连接用）
  - `33060:33060`（X Protocol，一般业务用不到）
- 自定义网络：`my-custom-net`（bridge 驱动）
- 启动策略：`restart: "no"`（不随 Docker 自动启动，需要手动启动）

### 重要概念

- `E:\Docker\Compose\docker-compose.yml`：环境“图纸”，定义镜像、端口、挂载、网络。
- `E:\Docker\Data\MySQL`：真实数据文件，容器删除不会丢这里的数据。
- `.sql` 备份文件：逻辑备份，跨版本迁移/重装恢复最安全的后备手段。

---

## 2. 重装电脑后的快速恢复步骤

### 2.1 安装 Docker Desktop

1. 安装 Windows 版 Docker Desktop（启用 WSL2 后端）。
2. 启动 Docker Desktop，确认左下角引擎状态为 Running。

### 2.2 配置 E 盘共享权限

Docker Desktop -> Settings -> Resources -> File Sharing：
- 添加并勾选 `E:` 盘。
- 点击 Apply & Restart。

### 2.3 恢复文件到原目录

将之前备份的以下内容放回原路径：

- `E:\Docker\Compose\docker-compose.yml`
- 如果恢复旧数据：`E:\Docker\Data\MySQL\data`、`conf`、`log`
- 如果全新初始化：确保 `E:\Docker\Data\MySQL\data` 是空文件夹

> 注意：如果只是导入 SQL 恢复，`data` 必须为空；如果要保留物理文件直接启动，`data` 内必须有完整旧数据文件。

### 2.4 检查 3306 端口是否被占用

打开 CMD 执行：

```cmd
netstat -ano | findstr :3306
```

如果有输出，说明 3306 被占用。常见原因是本机安装了 Windows 版 MySQL 服务，需要停止或卸载：

```cmd
net stop MySQL80
sc delete MySQL80
```

（`sc delete` 需管理员 CMD 执行；若报“已标记为删除”，重启电脑即可。）

### 2.5 设置文件夹权限（如遇 Permission denied）

如果容器启动失败并报权限错误：

1. 右键 `E:\Docker\Data\MySQL\data`（以及 conf、log）
2. 属性 -> 安全 -> 编辑 -> 添加 `Everyone`
3. 勾选“完全控制” -> 应用

### 2.6 启动容器

打开 CMD：

```cmd
cd /d E:\Docker\Compose
docker compose up -d
```

看到容器启动提示后，检查状态：

```cmd
docker ps
```

应能看到 `mysql-docker` 状态为 `Up`。

---

## 3. 日常启动与停止

因为配置了 `restart: "no"`，电脑重启后 MySQL 不会自动启动，需要手动启动。

### 方式一：Docker Desktop 图形界面

- Containers 列表找到 `mysql-docker`
- 点击启动/停止按钮即可

### 方式二：命令行

```cmd
cd /d E:\Docker\Compose

# 启动已存在的容器（推荐日常用）
docker compose start

# 停止容器
docker compose stop

# 重启容器
docker compose restart
```

### `up -d`、`start`、`down` 的区别

| 命令 | 作用 | 何时用 |
| :--- | :--- | :--- |
| `docker compose up -d` | 创建并启动容器；配置变化时自动重建 | 首次部署、换电脑、改配置后 |
| `docker compose start` | 仅启动已存在容器 | 日常手动启动 |
| `docker compose stop` | 停止容器，保留容器 | 日常关闭 |
| `docker compose down` | 删除容器和网络（绑定挂载的数据保留） | 清理容器、重建前 |
| `docker compose restart` | 重启容器 | 改配置后重载 |

> 注意：`down` 不会删 `E:\Docker\Data\MySQL` 中的绑定数据，但会删除容器和网络；之后需 `up -d` 重新创建。

---

## 4. 连接数据库

### 客户端连接参数

- 主机：`127.0.0.1`
- 端口：`3306`
- 用户名：`root`
- 密码：`123456`

### 命令行进入容器

```cmd
docker exec -it mysql-docker mysql -u root -p123456
```

进入后执行：

```sql
SHOW DATABASES;
SELECT VERSION();
```

退出：

```sql
exit;
```

### 查看容器网络

```cmd
docker inspect mysql-docker --format "{{json .NetworkSettings.Networks}}"
```

应能看到 `my-custom-net` 及分配的内部 IP。

---

## 5. 备份与恢复数据

### 5.1 备份（逻辑备份，推荐）

将全部数据库导出为 SQL 文件：

```cmd
docker exec mysql-docker mysqldump -u root -p123456 --all-databases > E:\backup.sql
```

出现 `Using a password on the command line interface can be insecure` 是警告，不是错误，可忽略。

只备份某个库：

```cmd
docker exec mysql-docker mysqldump -u root -p123456 数据库名 > E:\备份文件名.sql
```

### 5.2 恢复 SQL 到容器

方式一（CMD 管道）：

```cmd
type E:\backup.sql | docker exec -i mysql-docker mysql -u root -p123456
```

方式二（文件较大时更稳）：

```cmd
docker cp E:\backup.sql mysql-docker:/tmp/backup.sql
docker exec -it mysql-docker mysql -u root -p123456 -e "source /tmp/backup.sql"
```

恢复前请确认容器已启动、目标数据库状态符合预期。

### 5.3 验证持久化

导入或写入数据后，查看：

```text
E:\Docker\Data\MySQL\data
```

里面应出现数据库文件夹（如 `mysql`、`sys` 及业务库目录）和 `ibdata1` 等文件。

---

## 6. 完整 docker-compose.yml 内容

```yaml
services:
  mysql:
    image: mysql:8.4.13.1
    container_name: mysql-docker
    restart: "no"  # 不随Docker自动启动，需手动启动
    environment:
      MYSQL_ROOT_PASSWORD: '123456'
    ports:
      - "3306:3306"
      - "33060:33060"
    volumes:
      # 路径已从反斜杠 \ 转换为 Docker 推荐的 /
      - E:/Docker/Data/MySQL/conf:/etc/mysql/conf.d
      - E:/Docker/Data/MySQL/data:/var/lib/mysql
      - E:/Docker/Data/MySQL/log:/var/log/mysql
    command: --socket=/tmp/mysql.sock # Windows 挂载必加参数
    networks:
      - my-custom-net   # 引用下方定义的网络

networks:
  my-custom-net:
    driver: bridge
    # 如果需要指定子网，可取消注释并修改：
    # ipam:
    #   config:
    #     - subnet: 172.25.0.0/16
```

> 注意：
> - YAML 必须使用空格缩进，不要用 Tab。
> - Windows 文件扩展名要开启显示，确保文件名是 `docker-compose.yml` 而不是 `docker-compose.yml.txt`。
> - 如果改密码，记得同步修改 `MYSQL_ROOT_PASSWORD`；已初始化过的数据目录不会因改这个变量自动改密码。

---

## 7. 常见问题排查

### 7.1 `Can't connect to server on '127.0.0.1' (10061)`

排查顺序：
1. 容器是否真的在运行：`docker ps`
2. 3306 是否被本地 MySQL 占用：`netstat -ano | findstr :3306`
3. 端口映射是否冲突：确保没有两个服务同时占用 3306
4. 防火墙/杀毒是否拦截
5. 容器日志：`docker logs mysql-docker`

### 7.2 `empty compose file`

原因：
- 文件内容为空
- 文件实际叫 `docker-compose.yml.txt`
- 当前 CMD 不在 `E:\Docker\Compose` 目录

解决：

```cmd
cd /d E:\Docker\Compose
dir
docker compose up -d
```

### 7.3 `unknown shorthand flag: 'o' in -ocker`

通常是两条命令粘在一起或参数写错，例如：

```cmd
docker compose up -ddocker compose down
```

正确做法：每条命令单独回车，先 `cd /d E:\Docker\Compose`。

### 7.4 `No such container: mysql-docker`

容器名不对或容器没创建。先执行：

```cmd
docker ps -a
```

确认名字是否为 `mysql-docker`。改名可用：

```cmd
docker rename 旧容器名 mysql-docker
```

### 7.5 旧客户端连接报认证插件错误

MySQL 8.4 默认使用 `caching_sha2_password`，很老的 Navicat/驱动可能不支持。

优先方案：
- 升级 Navicat 到 16+ 或使用新版驱动
- JDBC URL 加参数：`allowPublicKeyRetrieval=true&useSSL=false`
- MySQL 8.4 已不推荐默认启用 `mysql_native_password`；如必须兼容极老客户端，需要自行评估是否启用并调整配置。

### 7.6 残留 Windows 服务 MySQL80

管理员 CMD：

```cmd
sc delete MySQL80
```

如果提示已标记为删除，重启电脑即可。

---

## 8. 升级 MySQL 版本注意事项

1. 升级前必须先逻辑备份：

```cmd
docker exec mysql-docker mysqldump -u root -p123456 --all-databases > E:\backup_before_upgrade.sql
```

2. 修改 `docker-compose.yml` 中的 `image` 为明确目标版本，不要用 `latest`。
3. 在 Compose 目录执行：

```cmd
docker compose pull
docker compose up -d
```

4. 启动后验证：

```cmd
docker exec -it mysql-docker mysql -u root -p123456 -e "SELECT VERSION();"
```

5. 同系列小版本风险较低；跨大版本（如 8.0 -> 8.4）需先做兼容性检查并测试应用。
6. 不建议直接降级物理数据目录，恢复请走 SQL 逻辑备份。

---

## 9. 重装恢复检查清单

- [ ] Docker Desktop 已安装并运行
- [ ] E 盘已加入 File Sharing
- [ ] `E:\Docker\Compose\docker-compose.yml` 已放回
- [ ] `E:\Docker\Data\MySQL\data` 已放回旧数据，或确认为空准备导入
- [ ] 3306 未被本地 MySQL 占用
- [ ] data/conf/log 目录权限允许 Docker 访问
- [ ] `cd /d E:\Docker\Compose` 后 `docker compose up -d`
- [ ] `docker ps` 状态为 Up
- [ ] 客户端或 CLI 可连接 `127.0.0.1:3306`
- [ ] 业务库存在，必要时用 `E:\backup.sql` 导入恢复