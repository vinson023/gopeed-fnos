# Gopeed for 飞牛 fnOS — 应用包源码

把 Gopeed 官方 headless Web 版（`cmd/web`，内嵌 Flutter Web UI）打包成 fnOS `.fpk`。
纯 Native 应用：不依赖 Docker / Node / Python，二进制静态链接。

## 目录

```
fpk/
├── build.py            生成 build/gopeed-all（默认推荐：platform=all 双架构合一）以及
│                       build/gopeed-x86 / build/gopeed-arm（单架构小包）
├── src/                应用包源码（构建时的唯一真源）
│   ├── manifest        platform=__PLATFORM__，由 build.py 替换
│   ├── ICON.PNG       64x64
│   ├── ICON_256.PNG   256x256
│   ├── LICENSE        Gopeed 的 GPL-3.0（随包分发必须附带）
│   ├── app/bin/       构建时写入主程序（单架构包为 gopeed；all 包为 gopeed-x86 + gopeed-arm）；
│   │                  gopeed-tunnel.py 是 HTTP/HTTPS 自适应隧道
│   ├── app/ui/config  桌面入口（端口为构建期常量，默认 38099；protocol="" 自适应 http/https）
│   ├── app/ui/images/ 入口图标 icon_64 / icon_256
│   ├── cmd/main       生命周期总控（start/stop/status/install/config/uninstall）
│   ├── cmd/{install,upgrade,uninstall,config}_{init,callback}  薄壳，exec main
│   ├── config/privilege  run-as=package（应用用户 gopeed），join-groups=["www-data"]（读飞牛 TLS 证书）
│   ├── config/resource   data-share: gopeed/downloads
│   └── wizard/{install,config,uninstall}
├── build/              构建产物（gopeed-all / gopeed-x86 / gopeed-arm）
└── scratch/            实验用最小包（验证权限模型，可删）
```

## 构建

```bash
# 1. 上游二进制放到 ../dist/<goarch>/gopeed-web-v<VERSION>-linux-<goarch>/gopeed
#    amd64 -> dist/amd64/...   arm64 -> dist/arm64/...
# 2. 生成应用目录（默认 Web 端口 38099，可指定）
python build.py                 # 生成 build/gopeed-x86、gopeed-arm、gopeed-all
python build.py --only all      # 只生成双架构合一的 build/gopeed-all（上架用）
python build.py --port 38123    # 换端口

# 3. 用 fnpack 1.3.4 签名打包（Windows 版可直接在开发机运行）
FN="/d/fnOS开发文档2026-12-14/tools/fnpack-1.3.4-windows-amd64.exe"
"$FN" cert status
"$FN" build --directory build/gopeed-all    # 当前目录得到 gopeed.fpk（含 META-INF 签名）
"$FN" build --directory build/gopeed-x86    # 可选：单架构小包
"$FN" build --directory build/gopeed-arm
```

- 证书一次性导入（本机已导入到 `%APPDATA%/fnpack/certificates/`）：
  `fnpack cert import -key <developer.key> -crt <developer.crt>`；
  也可显式 `fnpack build --key ... --cert ...`；本地调试可 `--nosign`。
  **私钥不要提交到仓库或放进 `.fpk` 包。**
- 证书来自飞牛开发者中心（`CN=fnOS Development: dev_c9b8a7df2b`, `O=fnOS`, `OU=P1`,
  Issuer `fnOS App Center CA`，有效期 2026-12-15 ~ 2027-12-15）。
  2.0.0-2 起为正式开发者证书签名包（2.0.0-4 为当前版本）；2.0.0-1 及更早是自签名
  （只能手动安装并提示签名风险）。
- 端口会同时写入三处，`build.py` 自动替换：`manifest.service_port`、
  `app/ui/config` 的 `port`、`cmd/main` 的 `DEFAULT_PORT`。

`build.py` 顶部的 `VERSION` 与 `src/manifest` 的 `version` 需保持一致
（fnOS 版本号格式：`x.y.z` 或 `x.y.z-r`，不接受四段版本）。注意 `build.py` 的
`VERSION` 是**上游 Gopeed 版本**（决定 `dist/` 目录名），`manifest.version` 是**应用包版本**。

## 关键设计（踩过的坑）

1. **端口是构建期常量（默认 38099）**：桌面图标 URL 在安装时固化到
   `appcenter` 库，`${wizard_port}` 在旧系统中不会被替换（实测存的是字面量）。
   改端口 = `python build.py --port <端口>` 重新出包 + 卸载重装；
   直接改 conf 里的端口会让图标指向旧端口。
   （fnOS 1.2.1200+ 的 `service_port` 开始支持向导变量与多端口，本包暂未采用。）
2. **只能用端口服务**：Gopeed 的 Flutter Web 用绝对路径加载资源，
   挂不到统一网关的子路径 `/app/gopeed` 下；引擎也只监听 TCP。
3. **`run-as=package`（应用用户 `gopeed`）**：新文档 FAQ 明确
   「配置 `run-as=root`，或 Web 服务/后台监听进程长期以 root 运行的应用不能上架」。
   现在脚本、引擎、隧道全部以包用户运行，下载文件属主 = `gopeed`。
   - 默认下载目录 = `config/resource` 声明的 data-share `gopeed/downloads`，
     系统会自动给应用运行用户授予 ACL（实测可直接写入）。
   - 想下到其他目录：用户在「系统设置 → 应用设置 → Gopeed → 可访问文件」中添加并授权
     （系统授予应用用户访问权限；界面会显示为「存储空间 1/admin 的文件/...」），
     再到「运行设置 → 编辑」把默认下载目录填成该目录绝对路径，或在 Gopeed 界面里选。
     路径校验放宽为任意以 `/` 开头的绝对路径（支持中文、空格、`@` 等），
     `write_conf` 对配置值做双引号 shell 转义；未授权目录不可写时，
     `config_callback` 会在写配置/停应用**之前**校验并拒绝保存（旧配置与运行中的应用不受影响），
     启动时的 `start_app` 也会把明确提示写入 `TRIM_TEMP_LOGFILE` 并以非零退出。
   - `wizard_download_dir` 留空 = **保持当前设置**（不是重置）；只有全新安装留空才等于共享目录。
     从自定义目录改回共享目录，需填写共享目录绝对路径（例如 `/vol1/@appshare/gopeed/downloads`，
     可在「可访问文件」列表第一行看到）。
   - 不再需要 `setpriv/runuser/setfacl/psql`；旧的 `RUN_USER`（NAS 登录用户）概念已移除。
4. **配置种子走 `-c` 文件**：Gopeed 2.0 移除了 `GOPEED_DOWNLOAD_CONFIG` 环境变量，
   但 `-c <file>` 里的 `downloadConfig` 仍然有效，且依旧只在存储首次初始化时生效。
   `cmd/main` 因此在存储为空时写 `$VAR/config.json` 并传 `-c`，非首次启动则删掉该文件，
   避免它覆盖用户在界面里改过的值。种子里的 `protocolConfig` 必须写全
   （`http`/`bt`/`ed2k`），缺 `http` 会让前端解析失败、设置页全部显示 0。
5. **外网 https 必须走隧道**：飞牛把入口拼成 `${protocol||location.protocol}://host:port/path`，
   https 桌面里的 iframe 只能是 `https://域名:38099`，而 Gopeed 没有 TLS。
   `app/bin/gopeed-tunnel.py` 按首字节分流（0x16=TLS），用
   `/usr/trim/etc/network_gateway_cert.conf` 里飞牛已管理的域名证书按 SNI 选择
   （启动时复制到 `$TRIM_PKGVAR/tls`，0700），引擎只监听 `127.0.0.1:<port+1>`。
   **证书文件是 `660 root:www-data`，所以 `config/privilege` 必须带
   `"join-groups": ["www-data"]`**，否则包用户读不到证书、只能退化 http。
   依赖系统 python3；没有 python3 时自动降级为「只支持 http」。
   **必须双栈**：同时绑 `0.0.0.0` 和 `[::]`，否则 AAAA-only 的 DDNS 域名（纯 IPv6 直连）会白屏。
   **部署注意：外网要额外映射 TCP 38099。**
6. **下载目录要主动同步**：Gopeed 只在存储**首次初始化**时应用 `downloadConfig`，
   而 `@appdata` 卸载不删 → 重装不会重新播种（早期版本因此落到 `/root/Downloads`）。
   现在启动时 `HOME` 设成 `TRIM_PKGHOME`，并在引擎就绪后调 `app/bin/gopeed-sync.py`
   （GET/PUT `/api/v1/config`）把应用设置里的**下载目录、BT 端口、ED2K TCP/UDP 端口**
   写进去（`0` 都是随机端口：收不到入站连接、做种无效、ED2K 掉 LowID）。
7. **不设 `white-download-dirs`**：Gopeed 的白名单用 `filepath.Match` 匹配完整路径，
   通配符不跨 `/`，设了容易导致下载到子目录时报错；实际边界由运行身份 + 授权目录控制。
8. **删除任务要兜底清理 `.part`**：上游 `doDelete()` 对单文件任务只删最终名
   （`SafeRemove(SingleFilepath())`），而 BT 未完成数据写在 `<name>.part` → 任务删了、
   分片还在（多文件种子走 `RemoveAll`，没这个问题）。隧道因此解析明文 HTTP 请求：
   `DELETE /api/v1/tasks/<id>?force=true` 与界面的批量路由
   `DELETE /api/v1/tasks?id=..&force=true` 都会先 GET 任务 meta，转发删除后再补删
   `<file>.part`（严格校验路径在该任务下载目录内）。`force=false` 一律不动，不会误删。
   Gopeed 2.0 下 DELETE 可能返回空响应，隧道补 200。
9. **卸载清理可选**：`wizard/uninstall` 提供「保留 / 全部清空」两项。清空时删除
   `@appconf`（conf）、`@appdata`（任务库、缓存、日志、证书副本）、`@apptemp`（临时文件）
   与 `@apphome`（应用 HOME）里的全部内容，路径按白名单校验。
   注意：这些顶层目录位于 root 属主的 `/vol*/@app*` 下，包用户只能清空内容、
   删不掉目录本身；目录变空后下次安装会复用，系统卸载时会清掉自己管理的 `@apptemp` 等。
   **共享目录 `@appshare/<app>`（下载目录/共享文件）无论哪种选择都不动。**
10. **旧版（run-as=root）迁移**：`gopeed` 包用户无权读写旧数据（旧 conf 属主 admin:Users 600）。
    实测 fnOS 1.2.1202 在「卸载（保留数据）→ 安装 2.0.0-2」时会自动把
    `@appdata/@appconf/@apphome` 等目录 chown 给新包用户，旧配置/任务正常保留并启动。
    脚本里的 `require_app_dirs_access` 会在目录/配置仍不可读写时把明确处理方式
    （卸载选「不保留，全部清空」后重装）写到 `TRIM_TEMP_LOGFILE`。
11. **登录保护必填**：端口不经过飞牛登录态校验，安装向导要求必须填写登录密码
    （默认 `gopeed`，建议修改）；不再允许留空关闭鉴权。
12. **双架构合一（`platform=all`）**：最新官方文档 FAQ「platform 填 x86、arm 还是 all？」
    明确 `all` = 同时支持 x86_64 和 aarch64，原生应用可把两种架构产物一起打进包内、
    运行时选择（注意旧版 manifest 页面「all 仅限无架构二进制」的表述已过时）。
    `build/gopeed-all` 的 `app/bin` 同时含 `gopeed-x86`（amd64）与 `gopeed-arm`（arm64），
    `cmd/main` 按 `uname -m` 选择（`x86_64/amd64 → gopeed-x86`，`aarch64/arm64 → gopeed-arm`），
    日志记录 `arch=<uname -m> bin=<选中文件>`；架构不受支持或包内缺对应主程序时
    把明确原因写入 `TRIM_TEMP_LOGFILE` 并退出。单架构包仍用 `app/bin/gopeed`，逻辑兼容。
    代价是包体从 ~56 MB 增至 ~106 MB（fnpack 签名后），官方也建议包大时可拆成两个包；
    上架选择单包 `all` 时只需上传一个文件。

## 升级流程

1. 替换 `../dist` 下的新版本二进制（改 `build.py` 的 `VERSION`），改 `src/manifest` 的
   `version`/`changelog`（面向用户、简洁）
2. `python build.py`（上架用 `--only all`）
3. `fnpack build --directory build/gopeed-all`（用已导入的正式证书签名）
4. 真机测试：应用中心「手动安装」上传 `.fpk`
   （`appcenter-cli install-fpk` 不支持覆盖升级；带卸载向导的应用 CLI 卸载会提示走 Web UI）
5. 上架：开发者中心 console 创建应用 → 上传签名 fpk → 等待解析 → 提交审核 → 审核通过后发布上线

## 兼容性记录

| 项 | 值 |
|---|---|
| 验证系统 | fnOS 1.2.1202（x86_64，192.0.2.10） |
| 应用包版本 | 2.0.0-4（`platform=all` 双架构合一；2.0.0-3 为 x86/arm 分包） |
| 签名 | 正式开发者证书 `dev_c9b8a7df2b`（fnOS App Center CA），fnpack 1.3.4 签名 |
| `os_min_version` | 1.1.3100（与同类原生包一致，未在更低版本验证） |
| fnpack | 1.3.4（Windows 版本地打包） |
| appcenter-cli | 1.0.3 |
| Gopeed | 2.0.0（`cmd/web`，内嵌 Flutter Web UI） |

### 2.0.0-4 在 1.2.1202 上的实测（最终提交版，all 单包）

- 包：`gopeed-2.0.0-4-all.fpk`，111,512,012 B，sha256
  `a9ce4b83dd69774f6d755d18fbdf987276e653beffb7cb3a90bc09f4db9e6cc2`，`platform=all`，
  正式证书签名（`META-INF/checksums.json` 19 项与包内文件一致（含 app.tgz））。
- 包内 `app/bin/gopeed-x86`（ELF x86-64，sha256 `8a941d53…aa9e`）与 `app/bin/gopeed-arm`
  （ELF AArch64，sha256 `1d070263…faca`）与 `build/gopeed-all` 逐文件一致；后者与 2.0.0-3 的
  ARM64 包主程序为同一份上游 arm64 二进制。
- 真机（x86_64）由 2.0.0-3 **保留数据就地升级**最终签名包成功（应用中心 → 手动安装 → 上传本地 fpk）：
  版本显示 `2.0.0-4`，`manifest` 解析为 `platform=all`；日志
  `starting: arch=x86_64 bin=gopeed-x86 ... run_user=gopeed`，进程为
  `/vol1/@appcenter/gopeed/bin/gopeed-x86`（用户 `gopeed`）；HTTP 与 HTTPS（同一 38099）均 200；
  `gopeed.conf`（账号/密码/下载目录）与 `storage` 任务库保留，启动后 `sync config rc=0`。
- 架构选择逻辑用伪造 `uname -m` 本地验证：`x86_64 → gopeed-x86`、`aarch64 → gopeed-arm`、
  其他架构 → 报「当前设备架构不受支持」；单架构包（只有 `gopeed`）回退到 `gopeed`。
- 说明：`appcenter-cli install-fpk` 对已安装应用不会覆盖升级（提示 installed 但版本不变），
  升级需走应用中心 Web UI 手动安装。

### 2.0.0-3 在 1.2.1202 上的实测

- 包：`gopeed-2.0.0-3-x86.fpk` sha256 `710e9ed6ffc3ff428f4784c5d5fb9c4dc3b411428cefc3474df1231728d97b76`；
  `gopeed-2.0.0-3-arm.fpk` sha256 `c7ea3afb4819a9c9dd670e2c483a8e742ec353cdac97acabdddb89da4a0ddb63`；
  正式证书签名（`META-INF/checksums.json` 19 项全匹配）。
- 修复并实测：
  - 路径校验支持中文、空格、`@`：`/vol1/1000/下载 测试` 通过前端校验；
    `wizard_download_dir` 原正则不允许 `@`，导致无法改回共享目录。
  - 配置保存前先校验可写性：填写未授权目录 `/vol1/1000/gopeed-dl-test` 保存时，
    `config_callback` 报错拒绝、配置保持原共享目录、应用继续运行（HTTP 200）；
    修复前会先停应用导致「配置指向不可写目录 + 应用停摆」。
  - 恢复路径实测：旧配置指向已取消授权的目录导致启动失败（exit 1），
    在「运行设置 → 编辑」填入 `/vol1/@appshare/gopeed/downloads` 保存后配置更新、引擎启动、HTTP 200。
  - `write_conf` 双引号/`$`/反引号/反斜杠转义 round-trip 通过。
- App Center Web UI 安装最终包通过（接受本地签名风险提示后正常安装）；
  系统设置 → 应用设置 → Gopeed 的「运行设置」显示并编辑自定义配置、
  「可访问文件」添加/移除授权目录（添加后应用用户对该目录可写，`touch` 验证）。
- 说明：`appcenter-cli list` 在配置回调重启后有时仍显示旧状态，UI 的停用/启用一次即刷新；
  实际进程与 38099/38100 监听、HTTP 200 正常。

### 2.0.0-2 在 1.2.1202 上的实测

- 全新安装：`gopeed` 用户自动加入 `www-data` 组（712）；`@appdata/@appconf/@apphome` 属主 `gopeed`；
  `@appshare/gopeed/downloads` 由系统授予 ACL，HTTP 任务落盘属主 `gopeed`、sha256 一致。
- HTTP `GET /` 200；HTTPS（SNI `fnos.vinson023.eu.org`）返回 Let's Encrypt 证书且 200；
  引擎仅监听 `127.0.0.1:38100`，隧道监听 `0.0.0.0:38099` + `[::]:38099`。
- 配置同步：`dir=<share>/downloads bt=51413 ed2k=4662/4672 maxRunning=5`；
  应用设置改 BT 端口后自动重启并读回新值。
- 批量删除 `DELETE /api/v1/tasks?id=..&force=true` → 200/3ms，`.part`/文件被清理。
- 未授权目录启动失败：exit 1，明确中文提示写入 `TRIM_TEMP_LOGFILE`。
- 旧版（2.0.0-1 root 模式）卸载保留数据后安装 2.0.0-2：系统自动修正目录属主，
  旧任务（2 条）与配置（下载目录 `/vol1/1000/downloads`、账号密码）保留并正常运行。
- ARM 包沿用同一份脚本与已构建的 arm64 二进制，仅签名更新；未上 ARM 真机复测。
