# dsh-lan-proxy

`@wingsky-1/dsh-lan-proxy` 的维护仓库（个人 fork），适配 DSH（DeepSeek Harness）
`0.3.0-rc.2`。

上游插件已在其仓库中[退役并删除](https://github.com/wingsky-1/dsh-plugin-hub/issues/1159)，
npm 上最后版本为 `0.2.10`（peer 仍锁 `0.2.1-rc.2`，无法在 0.3.x 上加载）。本仓库从退役前
最后一个源码提交恢复，并完成对新版 DSH 的适配；插件本身仍保留上游 README 描述的能力
（LAN 转发、HTTPS/自签证书、本地 CA、WS 压缩桥接等）。原始代码版权归 `wingsky-1` 所有，
沿用 MIT 许可（见 [LICENSE](LICENSE)）。

## 目录

- `packages/dsh-lan-proxy/` — 插件本体（宿主端 + 客户端、测试、文档）
- `packages/dsh-plugins-all/` — 仅含本插件的聚合 patch（保留上游的 canonical row 校验）
- `shared/`、`scripts/`、`tools/` — 上游构建/测试/共享类型工具链
- `test/smoke-lib.ts` — 测试共用的 smoke 辅助

## 需求

- Node.js（与本 fork 构建时一致的 `>=23.6`）
- pnpm（`packageManager` 声明 `pnpm@11.21.0`）
- DSH `0.3.0-rc.2`（`engines.dsh: ^0.3.0-rc.2`）

## 构建与测试

```sh
pnpm install
pnpm build       # 先建 shared，再构建 packages/dsh-lan-proxy（host + client）
pnpm test        # 28 个测试文件 / 1067 个用例
pnpm typecheck
```

构建产物在 `packages/dsh-lan-proxy/lib/`（`lib/index.js` 宿主端自包含，`lib/client.js`
浏览器端），已被 `.gitignore` 忽略；本地安装前需先 `pnpm build`。

## 安装到 DSH

```sh
dsh plugin --profile web add link:/path/to/this/repo/packages/dsh-lan-proxy
```

然后重启 `dsh web`。也可在 `~/.dsh/profiles/web/package.json` 中把
`@wingsky-1/dsh-lan-proxy` 的依赖改为 `link:...`。配置仍走插件自己的设置卡片
（官方 settings 命名空间的 `dsh-lan-proxy` 条目）。

## 相对上游 0.2.10 的适配

- **版本声明**：`engines.dsh: ^0.3.0-rc.2`；DSH peer 依赖和类型目录（catalog）
  升到 `0.3.0-rc.2`，Cordis `4.2.0`，React `^19.3.1`（客户端随宿主运行在 React 19）。
  这一个声明同时解决了 `dsh plugin` 的 `incompatible` 拒绝。
- **launch token 来源**：`@deepseek-ai/dsh-client-connection` 自 DSH 0.2.2-rc.2 起
  移除了 `connection.authenticatedUrl()`。现在改为订阅/收集官方公开事件
  `webserver/entry-url` 上的认证入口 URL 并解析 `?token=…`（`injectToken` 自动免 token
  登录继续工作）；旧 `authenticatedUrl()` 保留为旧宿主的回退。
- **WebServer 路由认证**：自 0.2.2-rc.2 起路由默认 `auth: 'required'`。本插件的配置、
  CA 下发、CA 动作与 health 路由自带 loopback + 同源 + 方法白名单围栏，现显式声明
  `auth: 'anonymous'`，官方 Connection 对匿名路由的来源检查仍然生效。
- 重新构建 host/client 产物；读取协议默认入口 URL 时仍保持「只识 `GET /` + token」
  的上游 token 铸造语义。
- 测试新增 `webserver/entry-url` 的 token 获取场景与路由 `auth: 'anonymous'` 断言。

其余行为与上游 0.2.10 相同，安全性边界见
[packages/dsh-lan-proxy/README.md](packages/dsh-lan-proxy/README.md) 的「安全模型」一节。

## 已验证

在隔离的临时 `DSH_HOME` + 独立 profile 中安装本仓库的插件并启动 `dsh web` 实测：

- 经 LAN 代理 `GET /`（无 cookie）：自动注入当前 launch token，303 铸造会话 cookie，
  重定向后返回 200 页面。
- 经 LAN 代理带 cookie 访问 `/api/dsh-lan-proxy/health`：200。
- 直连回环访问插件 health（无 cookie）：200（匿名路由 + 自带围栏）。
- 直连回环访问 `/`（无 token/cookie）：401（宿主认证仍生效）。
- HTTPS（自签证书）经 LAN 代理：token 登录与首页 200。
- WebSocket `/api/remote.mux` 经 LAN 代理：升级成功。
- 页面 boot 清单包含插件客户端，`plugins/??@wingsky-1/dsh-lan-proxy/client.js` 可取回（200）。
