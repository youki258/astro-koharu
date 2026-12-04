# 部署 SOP（Blog → 生产服务器）

> 部署 = 推 main 触发 CI 构建推 GHCR + **fedora 上的 systemd timer 每小时拉新镜像自动部署（含健康门禁与自动回滚）**。Agent 部署前必读本页，禁止跳步或自行猜测。
> 触发规则：`docs/**`-only 的改动不触发 CI；**`src/` 下的 .md（文章、页面）正常触发**（`**.md` 忽略项已于 2026-10-17 移除）。

## 架构链路（2026-10-17 迁移至 fedora，2026-10-25 复核验证）

```plain
本地 commit → push origin main
  → GitHub Actions build-and-push job：构建 dynamic target 镜像 → 推 GHCR（:latest + :<sha>）
  → fedora 主机用户级 systemd timer（astro-deploy.timer，每小时一跳）
  → deploy-latest.sh：pull :latest → digest 没变直接退出（不折腾容器）
      → digest 变了 → compose up -d --force-recreate
      → 健康门禁 120s（24 × 5s 轮询；不 healthy 自动回滚上一镜像，unit 标红 exit 1）
      → 预热首页与 /moments/（SSR 首请求冷启动 5-12s）
```

- **博客 + koharu-suite 全家跑在 `fedora` 主机**（家庭服务器，`~/.ssh/config` 别名 `fedora`）。compose 目录 `/home/youki/koharu/astro`，容器名 `astro-koharu`，compose 固定引用 `:latest`，部署脚本 `deploy-latest.sh` 同目录。
- timer 是**用户级 unit**（`~/.config/systemd/user/astro-deploy.{timer,service}`），已开 `loginctl enable-linger youki`，注销/无会话不影响运行。
- **`az`（Azure HK）已不再跑博客**（2026-10-17 迁出下线），上面只剩 opencode2api / derper / lucky-wheel，别去那台找博客。`youki`（阿里云）上也没有博客。
- 站点地址：`https://blog.youki.fun`（youki.fun 301 跳转过来）。
- 镜像构建完成后，等待定时器下一次运行，或手动触发部署。

## 标准部署步骤

### 1. 本地验证与推送

```bash
pnpm check            # 必跑；改了 lint 范围内的文件再跑 pnpm lint
git add <改动文件>     # 只加本次相关文件，不带未跟踪杂物
git commit -m "<type>: <subject>"
git push origin main
```

### 2. 盯 CI 到结束（只看构建，部署在服务器侧）

```bash
gh run list --repo youki258/astro-koharu --limit 3   # 拿本次 run id
gh run watch <run-id> --repo youki258/astro-koharu --exit-status --interval 15
```

- `build-and-push` 失败 → 修代码重新推，不要碰服务器。
- CI 绿了只代表镜像已推 GHCR；**上线要等 fedora timer 下一跳（通常一小时内）**。等不及就手动触发：

```bash
ssh fedora 'systemctl --user start astro-deploy.service'   # 等效于 timer 跳一次
```

### 3. 确认服务器侧部署 + 线上验证（没有证据不说完成）

```bash
ssh fedora 'journalctl --user -u astro-deploy.service -n 5 --no-pager'
# 期望看到 update: <旧digest> -> <新digest> … deployed <新digest>（没变化则显示 no change）
curl -sL -o /dev/null -w '%{http_code} %{size_download} %{url_effective}\n' https://youki.fun/favicon.ico
```

状态 200 + 字节数与改动资源一致才算完成。浏览器侧看效果需 Ctrl+F5 强刷，favicon 缓存极顽固，可开无痕窗口。

## 回滚（可执行版）

自动回滚已内置于 deploy 脚本（health 120s 不过 → 把 PREV_ID 重新 tag 成 `:latest` → force-recreate → unit 标红）。需要手动回滚时：

```bash
ssh fedora "sudo -n docker images --format '{{.ID}}\t{{.CreatedSince}}' ghcr.io/youki258/astro-koharu"   # 找旧镜像 ID
ssh fedora "cd /home/youki/koharu/astro && sudo -n docker tag <旧镜像ID> ghcr.io/youki258/astro-koharu:latest && sudo -n docker compose up -d --force-recreate"
```

**回滚后注意**：timer 下一跳 pull 到的还是坏 `latest` 会再次顶上来。先修好再推；修不好就临时冻结自动部署：

```bash
ssh fedora 'systemctl --user stop astro-deploy.timer'    # 冻结；修好后 start 回来
```

## 已踩过的坑

1. **GHCR 拉取失败**：deploy 脚本把 pull 失败视为网络抖动、沿用当前镜像退出 0，属设计行为；日志见 "pull failed (network/proxy)" 不代表部署坏了。
2. **判断进度看 `sudo docker images` 的镜像 ID 和创建时间**，不要只信 pull 日志 tail（有输出缓冲，会骗人）。
3. **容器刚重建时首请求 SSR 很慢**（/moments 可能 5-12s）：deploy 脚本已内置预热；手动重建后可自己 `curl http://127.0.0.1:4321/` 一下。
4. **compose 目录认准 `/home/youki/koharu/astro/docker-compose.yml`**（同目录有 2026-10-17 迁移时的两份 .bak，别用错）；仓库里的 `docker/docker-compose*.yml` 是本地开发用的，别拿到服务器上用。
5. **timer 是用户级 unit**：排障日志用 `journalctl --user -u astro-deploy.service`；linger 已开，但重装系统/换用户后要记得 `loginctl enable-linger youki`，否则注销即停摆。
6. **镜像层缓存**：~237MB 依赖层只在 `pnpm-lock.yaml` 或基础镜像变化时重建，平时只拉 ~110MB dist 增量；依赖层恰好变更时全量重拉属正常波动。
