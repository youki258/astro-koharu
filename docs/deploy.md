# 博客生产部署

北京 Caddy 直接提供公网 HTTPS，运行 Astro SSR、Suite、Waline 和 GoatCounter。香港负责外部监控和异地备份。个人主页独立管理。

统计服务使用 /script.js 采集，/gc/views 返回历史基线与新增浏览量。发布后检查文章和页脚，不应再依赖旧脚本覆盖或 Umami 分享接口。

## 发布与核对

1. 核对 `git status --short`、远端 `main` 和本次范围。执行 `pnpm lint:fix`、`pnpm check`、相关测试和 `pnpm build`，检查是否生成额外改动。
2. 获授权后推送到 `main`。`.github/workflows/docker-image.yml` 使用 `docker/Dockerfile` 的 `dynamic` 目标和 `KOHARU_SUITE_URL=https://suite.youki.fun`，将 `latest` 与完整提交 SHA 标签发布到 GHCR。仅改 `docs/**` 不触发构建。确认 Actions 成功。
3. 在北京用 `systemctl --user list-timers astro-deploy.timer` 和 `journalctl --user -u astro-deploy.service -n 30` 核对每小时更新。加急发布用 `~/bin/astro-deploy <完整提交SHA>`。脚本只更新 `/opt/blog` 的 `blog` 服务，保留 Suite TLS 代理。先核对实际运行位置和 Compose 服务，若与说明不符，停止并查明原因。
4. 对比 `docker inspect -f '{{.Image}}' koharu-blog-blog-1` 和 `docker image inspect -f '{{.Id}}' ghcr.io/youki258/astro-koharu:<完整提交SHA>`。分别检查北京本地及 `https://blog.youki.fun` 的首页、最新文章、RSS、友链和碎碎念。核对正文标记、实际媒体及浏览器交互。仅凭 HTTP 200 无法证明版本正确。

## 故障处理

拉取失败时检查 GHCR 连通性及磁盘。新容器未通过健康检查时脚本尝试回退并记录失败镜像。公网异常时分别检查北京本地响应、北京 Caddy 及 DNS。检查日志时避免披露私有信息。

手动回退时先在北京执行 `systemctl --user disable --now astro-deploy.timer`，确认发布进程已退出。核对 `ghcr.io/youki258/astro-koharu:rollback` 对应版本后，在 `/opt/blog` 将其重新标记为同仓库的 `latest`，执行 `docker compose up -d --no-deps --pull never --force-recreate blog`。重复发布验收。确认上游版本修复后再用 `systemctl --user enable --now astro-deploy.timer` 恢复更新。

博客回退无需改数据库。Suite 只能有一个写入端，恢复数据库前先停写、备份并核对增量，避免旧快照覆盖新数据。
