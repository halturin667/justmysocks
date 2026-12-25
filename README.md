# Just My Socks 使用手册：搬瓦工官方 CN2 GIA 机场，被封 IP 自动切换

> 搬瓦工官方运营的 Shadowsocks / V2ray 代理服务：一个订阅含 5 条线路，IP 被墙自动更换，看 YouTube、刷 Instagram、查 Google 学术都够用。

Just My Socks 是近年热度很高的一家机场，运营方正是搬瓦工（BandwagonHost）。每个订阅会下发 5 条线路，其中包含搬瓦工口碑最好的 CN2 GIA 直连。它最受好评的设计是 IP 保障机制：一旦节点地址被墙，系统会自动替换为可用的新 IP，不必手动开工单等待处理。对于只想稳定打开 YouTube、Instagram、Google 与 Google Scholar 的普通用户，这套方案省心且合适。

想直接体验搬瓦工官方的线路质量，可以从这里进入：[Just My Socks 官方通道](https://lihi2.me/5MtDb)

## 文章目录

1. [Just My Socks 是什么](#just-what)
2. [套餐对比与选购](#just-buy)
3. [优惠码怎么用](#just-code)
4. [注册与付款](#just-register)
5. [查看节点信息](#just-info)
6. [客户端与线路解析](#just-use)

---

## 一、Just My Socks 是什么

一句话概括：这是**搬瓦工官方出品**的 Shadowsocks / V2ray 代理服务，支持支付宝结算，交付 ss 账号，每个账号配 5 条线路（含 CN2 GIA），**承诺 IP 可用、被封自动切换**。相比自己买 VPS 再折腾自建，订阅方式更灵活也更省事。

几个高频疑问，逐条说清：

**靠谱吗？** 该服务由搬瓦工官方在 2018 年 10 月推出，至今已稳定运行近一年，背靠官方团队，可靠性有保障。

**速度怎么样？** 5 条线路里包含了搬瓦工最快的 CN2 GIA 网络，实际体验相当顺畅。

**适合哪些人？** 只想翻墙看 YouTube、刷 ins、查谷歌的用户，完全没必要自建 ss，直接订阅即可满足需求。

**有什么短板？** 不支持解锁 Netflix。

**协议是 TCP 还是 UDP？** Just My Socks 100 仅支持 TCP，日常网页浏览与 YouTube 等流媒体服务已足够；从 Just My Socks 500 起，所有套餐同时支持 TCP 与 UDP。WhatsApp 语音及部分 VOIP 实现依赖 UDP，如果你买的是 100 套餐又需要 UDP，只能升级到 500。

---

## 二、套餐对比与选购

目前共有 4 档方案：

| 方案名称 | 带宽 | 流量 | 价格 | 设备限制 | 购买入口 |
| --- | --- | --- | --- | --- | --- |
| Just My Socks 100 | 1 GB | 100 GB / 月 | $2.88 / 月 | 最多 3 台设备同时在线（当前缺货） | [立即购买](https://lihi2.me/5MtDb) |
| Just My Socks 500 | 2.5 GB | 500 GB / 月 | $5.88 / 月 | 最多 5 台设备同时在线 | [立即购买](https://lihi2.me/5MtDb) |
| Just My Socks 1000 | 5 GB | 1 TB / 月 | $9.88 / 月 | 不限设备数量 | [立即购买](https://lihi2.me/5MtDb) |
| Just My Socks 5000 | 5 GB | 5 TB / 月 | $48.99 / 月 | 不限设备数量 | [立即购买](https://lihi2.me/5MtDb) |

**该怎么挑？** 只是查资料、偶尔翻墙，选最便宜的 100 就够了；如果追剧看视频频率很高，建议 500 或 1000；注意低价档位都有设备数限制，想多人共用请直接选 1000，不限设备数量。

选定方案后点击购买，核对一遍配置，付款周期推荐选择年付（Annually）——相当于只付 10 个月的费用，然后点 Continue 进入下一步。

官网入口：[Just My Socks 官方页面](https://lihi2.me/5MtDb)

[![Just My Socks 购买页面示意，若图片无法显示请点击查看](./assets/img-aeffe5978e.png)](https://rawcdn.githack.com/killgcd/justmysocks/1b37c68c634059695a5ceb046563d13a84766b23/images/jms-1.png)

---

## 三、优惠码怎么用

结算环节填入优惠码 **JMS9272283**，可获得 5.2% 的循环折扣（续费同样享受）。输入后点 Validate Code 验证，再点 Checkout 完成付款即可。

[![Just My Socks 优惠码输入位置，若图片无法显示请点击查看](./assets/img-e040a78c5d.png)](https://rawcdn.githack.com/killgcd/justmysocks/1b37c68c634059695a5ceb046563d13a84766b23/images/jms-2.png)

---

## 四、注册与付款

这里填写你的账号资料：**不要挂代理注册，如实填写**，否则可能被判定为欺诈；省份直接用拼音（例如 Shandong）。支付方式可选 PayPal（相对更安全）或 Alipay（支付宝），勾选同意服务条款后点击 Complete Order 提交订单。

[![Just My Socks 注册表单填写示意，若图片无法显示请点击查看](./assets/img-c15277928a.png)](https://rawcdn.githack.com/killgcd/justmysocks/1b37c68c634059695a5ceb046563d13a84766b23/images/jms-3.png)

支付宝付款完成后，服务即刻开通。

---

## 五、查看节点信息

购买完成后登录官网，依次进入 Services → My Services，就能看到刚下单的服务，点击进入详情页：

[![Just My Socks 我的服务列表，若图片无法显示请点击查看](./assets/img-07c32ff6a8.png)](https://rawcdn.githack.com/killgcd/justmysocks/1b37c68c634059695a5ceb046563d13a84766b23/images/jms-4.png)

详情页里能看到 Shadowsocks / V2ray 的加密方式、端口、密码以及 5 个以域名形式下发的节点地址：

[![Just My Socks 节点参数详情，若图片无法显示请点击查看](./assets/img-346af9fdaa.png)](https://rawcdn.githack.com/killgcd/justmysocks/1b37c68c634059695a5ceb046563d13a84766b23/images/jms-5.png)

---

## 六、客户端与线路解析

拿到账号之后只剩一步：下载对应系统的客户端，把节点信息导入即可。请留意：**Just My Socks 不支持 SSR**，不要用 SSR 客户端，客户端务必从官网提供的下载链接获取。

### 前 5 条线路（cXs1–cXs5）

- cXs1、cXs2、cXs5：走 CN2 GT，并与中国联通、中国移动直连路由
- cXs3：走中国电信 CN2 GIA 路由（仅电信方向）
- cXs4：中国移动高级混合路由，回程带 CN2 GIA（仅移动方向）
- 备注：2020-08-11 的实验中，部分 cXs4 服务器的回程对三大运营商（CU / CM / CT）走荷兰 POP 的 GIA 支持

### 第 6 条线路：Freedom 服务器（s801）

Freedom 服务器按当前倍率折算流量消耗，路由成本更低，官方不对其质量与在线率作任何承诺，适合用来节省月度流量配额。

举例说明：假设当前倍率为 10，你下载了一个 20 GB 的文件。走 s1–s5 会全额计入 20 GB（另加 TCP 开销）；而走 s801 只按 1/10 计算，即 20 GB ÷ 10 = 2 GB。

官方补充：倍率随时可能调整，s801 不保证质量与在线时长，属于附赠性质，也可能随时下线。

通俗理解：第 6 条线路质量不如前 5 条，因此流量按折扣结算——牺牲一点速度换流量，按自身需求取舍即可。

### 客户端下载

在官网页面参考下图，下载对应操作系统的客户端：

[![Windows 客户端下载示意，若图片无法显示请点击查看](./assets/img-babcdb406b.jpg)](https://camo.githubusercontent.com/bfe7c1ce2a7385eed16a454069d16017d70f35243b0a18e653c6aa9d60935a0d/68747470733a2f2f72617763646e2e6769746861636b2e636f6d2f6b696c6c6763642f6a7573746d79736f636b732f316233376336386336333430353936393561356365623034363536336431336138343736366232332f696d616765732f6463636e2e6a7067)

[![macOS 客户端下载示意，若图片无法显示请点击查看](./assets/img-1f902dbf3a.jpg)](https://camo.githubusercontent.com/714da60343e7bf18137b7d912d73dc52e82d3100aefb6be40f358c56f452c700/68747470733a2f2f72617763646e2e6769746861636b2e636f6d2f6b696c6c6763642f6a7573746d79736f636b732f316233376336386336333430353936393561356365623034363536336431336138343736366232332f696d616765732f6463656e2e6a7067)

---

## 退款、反馈与免责声明

**试用不满意可以退款：** 购买后如体验不符合预期，可按官方条件申请，详见 [Just My Socks 怎么退款（退款条件）](https://github.com/killgcd/justmysocks/blob/master/jmstk.md)。

**交流反馈：** 使用中遇到任何问题，欢迎在 [Issues](https://github.com/killgcd/justmysocks/issues) 里一起讨论。

**想直接开通：** 前往 [Just My Socks 官方入口](https://lihi2.me/5MtDb) 选择适合自己的套餐即可。

**免责声明：** 本文所推荐的产品与服务，我们已尽力确认其可靠与持续可用，但不对使用结果承担任何责任。本仓库所有内容仅用于交流学习，请勿用于商业或违法用途；由此产生的任何后果，本仓库概不负责。
