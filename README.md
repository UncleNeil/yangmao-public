# 羊毛情报局公开页

零依赖 Node 服务，静态展示羊毛情报局在架福利（S/A/B/C 分级、风险标注、截止倒计时、官方领取链接、搜索筛选，移动端适配）。数据在 `public/deals.json`，更新数据只需替换该文件后重新部署。

## 本地运行

```bash
npm start          # 默认 http://localhost:3000
PORT=8080 npm start
```

## 部署到 Altare Always Free

Altare 免费档：1 个应用位、4 GiB RAM、125% CPU、15 GiB 磁盘，应用不休眠，自带 HTTPS 地址 `xxx.go.altare.global`，可绑自定义域名。注意：免费档托管需先绑手机号（首次购买前），且为沙箱环境，重启后常驻服务可能需手动 SSH 拉起，不建议把生产唯一入口只押在它上面。

### 方式一：GitHub 连接（推荐）

1. 在 GitHub 新建仓库（如 `yangmao-public`），把本目录全部文件推上去（`package.json`、`server.js`、`public/`）。
2. 登录 Altare 控制台 → 创建 App → 选择 GitHub 连接，授权并选中该仓库。
3. 构建/启动命令：无需构建，Start Command 填 `npm start`（服务监听 `process.env.PORT`，Altare 会注入端口）。
4. 部署完成后打开分配的 `xxx.go.altare.global` 地址验证页面和数据条数。

之后每次更新 `public/deals.json` 并 push，Altare 会自动重新构建部署。

### 方式二：Docker

仓库根目录已可直接用官方 Node 镜像运行，Dockerfile 示例：

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY . .
ENV PORT=3000
EXPOSE 3000
CMD ["npm", "start"]
```

在 Altare 选择 Docker 应用，填镜像地址或连接仓库构建即可。

## 绑定自定义域名 jayada.eu.cc

1. 在 Altare 应用设置里添加自定义域名 `jayada.eu.cc`（或子域名如 `www.jayada.eu.cc`），记下它给出的目标地址（通常是分配的 `xxx.go.altare.global`）。
2. 到 GNAME 域名管理 → DNS 解析，为 `jayada.eu.cc` 添加记录：
   - 子域名（如 `www`）：类型 `CNAME`，主机记录 `www`，记录值填 Altare 分配地址 `xxx.go.altare.global`。
   - 根域名 `jayada.eu.cc` 本身：多数 DNS 不支持根域 CNAME，若 GNAME 支持 ALIAS/ANAME 就用它指向 Altare 地址；不支持则用 `www` 做主站，根域做 URL 转发到 `https://www.jayada.eu.cc`。
3. 等 DNS 生效（几分钟到数小时），回到 Altare 确认域名验证通过并自动签发 HTTPS 证书。
4. 打开 `https://jayada.eu.cc`（或 www）验证。

免费域名提醒：jayada.eu.cc 到期 2027-12-26，免费续费只能在到期前 90 天内通过 GNAME 活动页办理，记得提前续。

## 数据更新

`public/deals.json` 结构：`{ generatedAt, count, deals: [...] }`，每条含 product/brand/category/benefit/originalPrice/condition/deadlineAt/permanent/claimUrl/claimIsOfficial/sourceName/tier/featured/requiresCard/requiresRealName/autoRenew/newUserOnly/regionLimit 等字段。从羊毛情报局空间导出新数据后覆盖此文件并重新部署即可。
