# IP 纯净度体检 v1.1

单文件网页（index.html），手机、电脑浏览器直接打开就能用，不用装服务器，不用 Key 也能查。

## 怎么部署

按你一直的做法：把这个 zip 解压上传到 GitHub 仓库，开 GitHub Pages，就能手机上打开查。
也可以直接在电脑上双击 index.html 打开用（本机文件打开时个别接口可能受浏览器限制，优先用 Pages）。

## v1.1 能自动查的（免 Key，浏览器直调，2026-12-07 实测）

| 数据 | 来源 | 说明 |
|---|---|---|
| 归属 / ASN / ISP / 时区 | ipwho.is（主）、ipapi.is、ipinfo.io（备） | 三家串联，一家挂了自动换下一家 |
| 反向解析 PTR | Cloudflare DNS-over-HTTPS | 无 PTR 扣 5 分 |
| 黑名单 SpamCop / Barracuda / DroneBL / SORBS | Cloudflare DNS-over-HTTPS 查 DNSBL | 上榜分别扣 25 / 20 / 20 / 15 分 |
| IPure 纯净分、扣分项、场景分、8 个黑名单 | ipure.dev/api/lookup | 只对已收录的 IP 免 Key；没收录的 IP 填 IPure Key 才能直调，不填就点报告页过一次验证，下次就收录了。8.8.8.8 实测纯净分 68，Oracle 170.9.26.154 实测未收录 |
| 本机出口 IP | ipwho.is / ipinfo.cv | 一键填入 |

## 需要 Key 的（已留入口，Key 只存本机浏览器）

- IPure Key：没收录的 IP 靠它直调。
- CleanIP Key（api.cleanip.io，cip_ 开头）：纯净分 0-100、等级、用途、代理/VPN/Tor、8 个场景。没 Key 时不调用，只显示官网链接；没 Key 调会返回 bot not allowed（已实测）。
- AbuseIPDB / IPQualityScore / VirusTotal / Scamalytics：浏览器直调会被跨域挡住，v1 不硬调，v2 走后端代理（Cloudflare Worker）再接。

## 只能点链接去查的（没有免费任意 IP 接口）

- ping0.cc：任意 IP 的风险分是付费接口（0.1 元/次，1 万次起），免费只能查本机 IP，所以只给直达链接，进去粘贴 IP 查。
- ping.pe / itdog.cn：多节点 ping / mtr 诊断，没有公开 API，给直达链接。这是连通性复核，不是纯净度分数。
- ip-api.com：有 hosting / proxy 标记，但免费版只支持 http，https 页面调会被浏览器拦，给直达链接。
- AbuseIPDB / VirusTotal / Talos / MXToolbox / multirbl：每个 IP 一键直达，不用手输 IP。

## 没加的（截图里红叉划掉的）

Fast 测速、speedtest 测速、IPv6 连接测试、vps789 优选域名、中骨文区间测速、本机网络运营商：这些是测速 / 运营商 / 优选域名，不是纯净度，加进来只会把分数搅浑。延迟想看的话，ping.pe / itdog 够了。

## 分数口径

本站纯净分 100 起扣：SpamCop -25、Barracuda -20、DroneBL -20、SORBS -15、无 PTR -5、有 PTR 但正反解析不一致 -5。**机房 / 托管 IP 直接 -30**：分数是按“能不能注册、登录”打的，不只是“有没有上邮件黑名单”——AI、注册、流媒体平台本来就会把机房 IP 另眼相看。校准参考：IPure 给同样是机房的 8.8.8.8 只打 68 分，所以干净机房 IP 也就 65-70 分这个区间，100 分只留给家宽 / 原生住宅 IP。
Spamhaus ZEN 不计分：它拒绝公共 DNS 查询，经 Cloudflare / Google DNS 查一律返回 127.255.255.254（已实测，连测试点 127.0.0.2 也返回这个），不是真上榜。页面里 Spamhaus 只标“无法直查”，必须点直达链接去官网查。
IPure 的纯净分是另一套模型（机房属性、代理标记、黑名单、滥用举报等），和本站分数并列显示，差 20 分以上会提醒以更严的为准。

## 历史记录

每次体检自动存在本机浏览器（localStorage），有日期和分数，下次查同一个 IP 会显示变干净了还是变脏了，可导出 CSV。换浏览器、清缓存会丢。
