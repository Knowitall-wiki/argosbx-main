## 现状与结论
- 当前脚本已支持 WARP 作为出站链路；并内置一个本机 Socks5“入站”服务用于局域网或应用内置代理使用（见 argosbx.sh:687）。
- 脚本未提供把“全部流量出站经外部 Socks5（带账号密码）”的开关；Xray/Sing-box 内核本身支持 Socks5 出站，因此可以通过：
  - 手动修改已生成的配置文件实现；或
  - 扩展脚本，加入一个 Socks5 出站开关和凭据变量。

## 手动配置方案（无需改脚本）
### Xray（~/agsbx/xr.json）
1) 在 outbounds 区块中加入一个 socks 出站（位于 argosbx.sh:747 构建的 outbounds 列表内，下方示例放在 "direct" 后面）：
```
{
  "protocol": "socks",
  "tag": "socks-out",
  "settings": {
    "servers": [
      {
        "address": "8.222.154.58",
        "port": 52520,
        "users": [{ "user": "knowitall", "pass": "Zong2012@Zong2012" }]
      }
    ]
  }
}
```
2) 在 routing.rules 的两个规则里，把 `outboundTag` 统一改为 `"socks-out"`（见 argosbx.sh:789-805 与 800-803）。如无需分流，两个规则都指向 socks-out。
3) 去掉/忽略 WARP 出站（argosbx.sh:779）或保持存在但不在路由中引用。
4) 重启：`agsbx res`（或执行主脚本的 `res`）。

### Sing-box（~/agsbx/sb.json）
1) 在 outbounds 增加：
```
{
  "type": "socks",
  "tag": "socks-out",
  "server": "8.222.154.58",
  "server_port": 52520,
  "version": "5",
  "username": "knowitall",
  "password": "Zong2012@Zong2012"
}
```
（outbounds 由 argosbx.sh:848 开始生成，默认仅含 direct）
2) 将 route.final 改为 `"socks-out"` 并确保无其它规则强制指向 direct/warp（见 argosbx.sh:880-895）。
3) 重启：`agsbx res`。

## 脚本扩展方案（推荐，一次性可复用）
- 新增环境变量开关和凭据：
  - `sxout=y`：启用外部 Socks5 出站。
  - `sxhost=8.222.154.58`、`sxport=52520`、`sxuser=knowitall`、`sxpass='Zong2012@Zong2012'`。
- Xray：在 argosbx.sh 的 `xrsbout()`（argosbx.sh:743 起）里：
  - 按上述 JSON 添加 `socks-out` 出站；
  - 若 `sxout=y`，则把 `x1outtag/x2outtag` 置为 `socks-out`（替代 warpsx 的默认 direct/warp）；
  - 保留 WARP 配置但不路由到它，除非以后需要“warp 通过 socks”再加 `proxySettings` 链式。
- Sing-box：在 `sb.json` 的 outbounds（argosbx.sh:848 起）加入 `socks-out`；将 `route.final`（argosbx.sh:894-895）改为 `socks-out` 当 `sxout=y`。
- 容器脚本同步修改：container/nodejs/start.sh 的对应生成段（Xray 出站见 start.sh:681 起；Sing-box 出站见 start.sh:785 起）。

## 运行示例（你的参数）
- 替代你目前的命令，把 WARP 相关去掉，加入 Socks5 出站变量：
```
sxout=y sxhost=8.222.154.58 sxport=52520 sxuser=knowitall sxpass='Zong2012@Zong2012' \
uuid=11cd4a77-141a-43c9-991b-08263cfe9c10 vmpt=54321 agn=idx1.6666656.xyz \
agk='eyJhIjoiNmRjY2EyMjg0NDgxZTMwMjVhOWI5NTdlYWU0M2NiODUiLCJ0IjoiYTE0MzM3NGUtNzJkMS00YzgzLWIxYTItNmVlNmQwZTZmMDdjIiwicyI6IlpXRm1aV0U0TTJRdE9HVTVaQzAwWlRGa0xUbGpObUl0TnpNMlpEQTFPRFV3TTJJMyJ9' \
bash <(curl -Ls https://raw.githubusercontent.com/yonggekkk/argosbx/main/argosbx.sh)
```
- 若暂时不扩展脚本，按“手动配置方案”修改 `xr.json` 或 `sb.json` 后用 `agsbx res` 重启即可。

## 验证与回滚
- `agsbx list` 查看当前节点输出；确认 “Socks5 客户端信息” 部分不再作为入站使用，而是流量已改走外部 `socks-out`（Xray/Sing-box 的“出站”）。
- 若需回滚到 WARP：将路由的 `outboundTag`/`final` 改回 `warp-out` 或 `direct` 并重启。

请确认采用“手动配置”还是“扩展脚本”方案；确认后我就按你选择的方案执行配置或提交脚本改动。