# Emby 反代管理面板（VPS 版）

> 由 Cloudflare Workers 版反代面板移植的 VPS 自托管版本。零依赖 Node 实现，不占用 80/443 端口，支持前后端分离（前端登录域名与后端推流域名不同）；只反代前端域名也能自动识别并回源推流。

- **文件**：`server.js`（主程序，零第三方依赖）+ `panel.html`（管理面板）+ `install.sh`（安装脚本）+ 可选 `tg-persona.js`（TG 自动化模块）
- **运行要求**：Node.js ≥ 18，任意 Linux VPS，systemd 托管
- **当前版本**：见 [VERSION](VERSION)

---

## 特性

- **节点管理**：前缀路由 `/xxx/**` → 目标地址，多目标逗号分隔自动故障切换；拖拽排序、多线路、内置 TFEL 图标库（528 个）、一键导入播放器。
- **反代模式**：`保守（抹除IP）` / `严格（透传IP）` / `兼容（双重透传）` / `强力（防403）`；支持 `/emby` 前缀回退、WebSocket 透传、静态资源缓存（带鉴权不缓存）、URL 双形式改写。
- **媒体中转**：默认把媒体 302 改成 VPS 回源，节点可单独关闭直连源站；客户端断开立即取消上游并遵守背压，5 分钟无进展自动终止；凭据只发给节点目标与显式域名。
- **前后端分离**：只需填写/反代前端域名；显式填写后端域名时按后端路径回源。
- **IPv6 / IPv4 优先**：全局 `自动 / 优先 IPv6 / 优先 IPv4`，单节点可覆盖（仅 `http://` 目标，连不通自动回退）；面板双栈监听。
- **Emby 子用户**：管理员创建子用户名/密码并绑定多个节点，播放器用子用户登录后代理换成节点配置的上游 Emby 账号，观看进度、续播、已看、NextUp 按子用户隔离（`data/subwatch.json`）。
- **安全**：源站地址对订阅者完全隐藏（后端打码）；IP 白/黑名单、CIDR、国家码封锁；`/entry` 管理员逃生入口（只认 `adminToken`，登录 IP 自动进最高白名单）；反代 Token 门禁（`/密钥/节点前缀`，不带前缀 302 到 `/catch` 并记录来访）。
- **权限**：管理员密钥 `ADMIN_TOKEN` > 网页密码 > 订阅者密钥（只读）；TG 相关接口仅管理员可用。
- **统计与测速**：节点自动测速；按节点/天统计播放次数与独立 IP，7 天趋势折线 + 今日柱状图（Chart.js，CDN 不可用自动降级）。
- **TG 签到 + TG Persona 自动化**（可选模块）：自研 MTProto 零依赖；支持关键词回复/点表情、群保号（可自动删除）、签到任务（按钮文字/表情定位、连点、关键词判定、积分提取）、抢注监控、抢红包、自定义多步 JSON 任务（可接 OpenAI 兼容视觉 API 识别验证码）、自动水群、Bark/TG 通知、会话守护。
- **在线更新**：管理员在面板顶部「系统更新」点击更新，固定 GitHub main commit、备份程序文件、校验后替换并回滚支持；`data/` 数据不动。

### 目录结构

```
/opt/emby-proxy/
├── server.js / panel.html / updater.js / VERSION / install.sh
├── tg-persona.js        # 可选：TG Persona 自动化
├── demo/                # 登录页与总览演示素材（1.jpg、2.mp4）
└── data/                # config.json / routes.json / stats.json / tg.json / persona.json / subwatch.json
```

---

## 部署

### 方式一：一键脚本（推荐）

```bash
curl -sSL https://raw.githubusercontent.com/MakkaPakka518/EmbyProxy-VPS/refs/heads/main/install.sh | bash
```

脚本会自动检测 Node → 下载程序 → 生成管理密钥 → 初始化配置 → 注册 systemd（开机自启 + 崩溃重启）→ 验证并输出**面板地址**和**管理密码**。脚本只首次询问端口（默认 3333）和密码（可回车随机生成），再次运行即升级、保留原配置。

卸载（会二次确认，删除服务与全部数据）：

```bash
curl -sSL https://raw.githubusercontent.com/MakkaPakka518/EmbyProxy-VPS/refs/heads/main/install.sh | bash -s uninstall
```

### 方式二：手动部署

1. 建目录 `/opt/emby-proxy/data`，上传 `server.js`、`panel.html`（可加 `tg-persona.js`、`updater.js`）。
2. 写 `data/config.json`（至少含 `"adminToken": "你的密钥"`，可带 `adminPass`/`subscribers`/`frontendDomain`/`backendDomain`），并建空 `data/routes.json`（内容 `[]`）。
3. 注册 `/etc/systemd/system/emby-proxy.service`：`WorkingDirectory=/opt/emby-proxy`，`ExecStart=/usr/bin/node server.js`（用 `which node` 的真实路径），`Restart=always`，`WantedBy=multi-user.target`；执行 `systemctl daemon-reload && systemctl enable --now emby-proxy`。
4. 验证：`curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3333/` 返回 200，浏览器打开 `http://服务器IP:3333/` 登录。

> 启动失败先看 `journalctl -u emby-proxy -n 30 --no-pager`：找不到 `server.js` 是文件没传对；`EADDRINUSE` 是端口冲突；`node: not found` 是 `ExecStart` 路径错。改配置/换文件后必须 `systemctl restart emby-proxy`。

---

## 管理面板

登录后点「添加节点」，填写：备注（可选）、短路径前缀（如 `emby`）、模式、图标（可选）、上游 Emby 账号/密码（子用户登录用）、线路地址（主线路必填，可加多条备用）、图片缓存、媒体 302 中转（默认开）。保存后自动测速，卡片默认隐藏源站地址，点击才展开。

- **Emby 子用户**：节点填好上游账号密码 → 账户设置 → 创建子用户名/密码并勾选绑定节点 → 播放器用 `/前缀/` + 子用户名/密码登录，代理返回虚拟 token，不暴露上游真实 token。
- **前后端分离**：只需把前端域名加到反代节点；中转开启时媒体 JSON 与 302 按源站回源，显式填后端域名时保持正确后端路径。
- **IP 访问控制**：账户弹窗设置模式（关闭/白名单/黑名单）、IP/CIDR、国家码（需反代层透传 `cf-ipcountry` 或 `x-country`）、跳转网址；系统保留路径 `/api/*`、`/entry`、`/catch` 永不拦截。被锁在外面时访问 `/entry` 输入 `adminToken` 解锁。
- **其他**：全部测速、清理缓存、导出/导入备份（含节点与前后端配置）、统计数据、深色模式、账户设置。

### TG Persona 自动化（可选）

部署 `tg-persona.js` 后：在 TG 签到卡片登录账号 → 打开 TG Persona 选择工作账号 → 添加监听群（`@username`）→ 配置规则 / 保号 / 任务。数据存 `data/persona.json`，复用 `data/tg.json` 账号。全部接口 `/api/tg-persona/*` 仅管理员，后台每 2–60 秒轮询最近消息（不使用长连接监听）；回复为群内直发，不支持群自动发现（手动填 `@username`），验证码需配置 OpenAI 兼容视觉 API。

---

## 常用运维

```bash
systemctl restart emby-proxy   # 改配置/换文件后重启
systemctl status emby-proxy    # 看状态
journalctl -u emby-proxy -f    # 实时日志
```

- **改端口**：改 `server.js` 顶部 `PORT` 后重启。
- **改密钥**：改 `data/config.json` 的 `adminToken` 后重启。
- **手动升级**：覆盖 `server.js`、`panel.html`、`tg-persona.js`、`updater.js`、`VERSION` 后重启，或在面板「系统更新」一键更新。
- **本地自测**：`node test-upstream.js &` 启动模拟源站（8096），在面板添加 `prefix=test2, target=http://127.0.0.1:8096` 测试 URL 改写。

---

## 常见问题

- **订阅者能看到源站吗？** 不能：`/api/routes` 对订阅者把 `target` 打码，`/api/ping-node` 仅管理员可用。
- **节点显示离线但 Emby 能访问？** 面板用 `HEAD` 测速，部分源站不支持会误报，点延迟徽章重测。
- **统计图不显示？** Chart.js CDN 不可用时自动降级为纯数字。
- **图标加载不出来？** 图标 PNG 托管在 `emby-icon.vercel.app`，不可达时回退默认图标；可改 `panel.html` 的 `ICONS_DATA`。
- **能否占用 80/443？** 默认 3333 就是不占用；确需修改可改 `PORT`，注意与已有服务冲突。

---

## License

本项目采用 **GNU Affero General Public License v3.0（AGPL-3.0）** 发布，Copyright (C) 2026 MakkaPakka518。

- 许可证全文：[LICENSE](LICENSE)
- 官方仓库：<https://github.com/MakkaPakka518/EmbyProxy-VPS>

AGPL-3.0 允许商业使用、修改和分发，但部署者修改本项目并作为网络服务对外提供时，必须向这些网络用户提供修改后的完整对应源码。未修改的官方版本可直接部署，保留本仓库源码链接即可；闭源修改版不在授权范围内，第三方依赖仍遵循各自许可证。
