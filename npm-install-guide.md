# npm 全局包 & 缓存迁到 E 盘 —— 手把手安装指南

> 本指南教你**一步一步手动执行命令**，把 npm 的「全局包 + 下载缓存」放到 E 盘。
> 全程在 **CMD（命令提示符）** 里执行，**不需要管理员权限**。
> 每步都有「打开 CMD 执行：」标注，每行命令都有解释，方便你调整。
> **node.exe 不动**（你装在 `D:\Program Files\nodejs`），这里只改 npm 的数据位置。

---

## 0. 先看最终效果（目标结构）

```
E:\npm
├── global   ← npm 全局包装这里（prefix），装完的命令启动器（如 xxx.cmd）在这
└── cache    ← npm 下载缓存
```

| 项 | 改前（默认在 C 盘） | 改后 |
|----|--------------------|------|
| 全局包 prefix | `C:\Users\<你>\AppData\Roaming\npm` | `E:\npm\global` |
| 下载缓存 cache | `C:\Users\<你>\AppData\Local\npm-cache` | `E:\npm\cache` |
| node.exe | `D:\Program Files\nodejs`（**不动**） | 不动 |

> 关键点：**`E:\npm\global` 必须加进用户 PATH**（第 4 步），否则 `npm install -g` 装出的命令在任意目录找不到。

---

## 1. 背景：怎么判断全局包装到哪个盘

npm 全局包的落点**不是看 node.exe 在哪**，而是看 npm 的全局 `prefix` 指向哪。Windows 默认 prefix 是 `%APPDATA%\npm`（C 盘），所以即使 node 在 D 盘，全局包默认也装 C 盘。

打开 CMD 执行：

```cmd
npm config get prefix
npm root -g
npm config get cache
```

- `npm config get prefix` → 全局包装哪（关键，目录所在盘就是落点）
- `npm root -g` → 全局包的 `node_modules` 具体路径
- `npm config get cache` → 下载缓存位置
- 已装的全局包：`npm ls -g --depth=0`

---

## 2. 创建目录

先建两个文件夹。

打开 CMD 执行：

```cmd
mkdir E:\npm\global E:\npm\cache
```

- `mkdir` = 新建文件夹，一次建两个
- 已存在时会提示「子目录或文件已经存在」，无影响

**可调整**：想换个位置就改成别的路径，下面所有命令跟着改即可。

---

## 3. 改 npm 配置（指向 E 盘）

把 npm 的全局包位置和缓存位置都指到 E 盘。

打开 CMD 执行：

```cmd
npm config set prefix E:\npm\global
npm config set cache  E:\npm\cache
```

- `npm config set` = 写入 npm 配置
- 写入的是**用户级**配置文件 `C:\Users\<你>\.npmrc`，只影响当前用户
- 已有项目的局部 `node_modules` **完全不受影响**（它们是独立的）

改完可以马上验证：

打开 CMD 执行：

```cmd
npm config get prefix
```

期望输出 `E:\npm\global`。

---

## 4. 把 `E:\npm\global` 加进用户 PATH（关键一步）

不然后面 `npm install -g` 装出来的命令在任意目录敲会提示「不是内部或外部命令」。

**方法 A（推荐，最稳）：图形界面**
1. `Win + R` → 输入 `sysdm.cpl` → 回车
2. 「高级」标签 → 「环境变量」
3. 在「用户变量」里找到 `Path` → 选中 → 「编辑」
4. 「新建」→ 粘贴 `E:\npm\global` → 「确定」

**方法 B（CMD 命令，注意风险）：**

打开 CMD 执行：

```cmd
setx Path "%Path%;E:\npm\global"
```

> ⚠️ 方法 B 的注意事项：
> - **只执行一次**，别重复跑（每次都会把当前值再累加一次，PATH 会越来越长）
> - `%Path%` 是「系统 + 用户」的合并值，写进用户 PATH 会造成系统条目重复（能用但不美观）
> - PATH 接近 **1024 字符**会被 `setx` **截断**——PATH 很长的话务必用方法 A

---

## 5.（可选）把已有的数据搬过去

如果这台机器**以前装过全局包**或**有旧缓存**，可以搬（没有就跳过）：

**旧缓存：**

打开 CMD 执行：

```cmd
robocopy C:\Users\<你的用户名>\AppData\Local\npm-cache E:\npm\cache /MOVE /E
```

- `/MOVE` = 拷完删源（搬家）；`/E` = 含所有子目录

**旧全局包：** 如果 `npm ls -g --depth=0` 有内容，把旧 prefix 目录整体搬过去即可（`.cmd` 启动器和 `node_modules` 要一起搬，它们按相对路径互相引用）：

打开 CMD 执行：

```cmd
robocopy C:\Users\<你的用户名>\AppData\Roaming\npm E:\npm\global /MOVE /E
```

> 搬完旧目录里若剩几个被占用的文件删不掉（有进程在用），关掉进程再删，不影响使用。

---

## 6. 验证（新开一个 CMD 窗口）

配置和 PATH 只对**新开的窗口**生效，请新开 CMD 后：

打开 CMD 执行：

```cmd
npm config get prefix
npm root -g
npm config get cache
```

| 命令 | 期望输出 |
|------|----------|
| `npm config get prefix` | `E:\npm\global` |
| `npm root -g` | `E:\npm\global\node_modules` |
| `npm config get cache` | `E:\npm\cache` |

再**实测装一个包**确认启动器落在 E 盘且能被找到（把 `<包名>` / `<命令名>` 换成你实际要装的包）：

打开 CMD 执行：

```cmd
npm install -g <包名>
where <命令名>
```

- `where <命令名>` 期望输出 `E:\npm\global\<命令名>.cmd`，说明装对位置、PATH 也生效了

---

## 7. 常见问题

| 问题 | 原因 / 解决 |
|------|------------|
| 装完命令 `where xxx` 找不到 | `E:\npm\global` 没加进 PATH，或窗口不是新开的（第 4 / 6 步） |
| `npm config get prefix` 还是 C 盘 | `.npmrc` 没写进去——确认命令没报错，或手动看 `C:\Users\<你>\.npmrc` 内容 |
| 之前装的全局包去哪了 | 旧 prefix 目录还留在 C 盘，按第 5 步搬；或直接 `npm install -g` 重装 |
| 已有项目会受影响吗 | 不会，局部 `node_modules` 独立 |
| `setx` 提示「命令太长」 | PATH 超过 1024 字符被截断，改用第 4 步方法 A（GUI） |
| 想恢复 C 盘默认 | `npm config set prefix "%APPDATA%\npm"` 和 `npm config set cache "%LOCALAPPDATA%\npm-cache"`，再删 PATH 里的 `E:\npm\global` |

---

## 附：一条命令复习全流程

下面是速查版（普通 CMD），可对照你的实际选择修改后使用：

```cmd
mkdir E:\npm\global E:\npm\cache
npm config set prefix E:\npm\global
npm config set cache  E:\npm\cache
:: PATH 加 E:\npm\global —— 用 GUI（sysdm.cpl）最稳，或用下面的命令（仅一次）：
:: setx Path "%Path%;E:\npm\global"
```

然后**新开 CMD** 验证：

```cmd
npm config get prefix
npm root -g
npm config get cache
```
