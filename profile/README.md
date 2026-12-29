先说大多数人最关心的三个答案：ISIF Cloud 的基础计算系列最低 €3.5/月（约 ¥27），1 核 1G、2.5Gbps 大带宽、2TB 月流量，香港、东京、新加坡同价；认真做回国优化的 COP 系列从 €12/月起，走 9929/4837/CMIN2 这类回程；洛杉矶 1C1G 年付 €20，是全站最便宜的入门档。但这家商家的退款是“有条件退款”，且有公开案例显示退款只退到账户余额，建议先月付试水再考虑年付。

下面按线路差异、三网实测数据、性能、风险和选购规则把这家讲透。

> **选购速览**：只要一条便宜的大带宽国际线路跑流媒体和 AI，选 HK/SG/JP 的 1C1G 基础计算（€3.5/月）或洛杉矶 1C1G（€20/年）；电信联通用户对回国质量有要求，看 COP（€12 起）或 COM（€24 起）；要防 DDoS 加无限流量，看香港 PS 系列。👉 [查看 ISIF Cloud 全部套餐与当前价格](https://cloud.isif.net/order/vm?affiliation_code=FREE20)

<img width="2840" height="1403" alt="image" src="https://github.com/user-attachments/assets/21bafd20-8ff4-40b6-81ad-08d43a5c5dff" />

## ISIF Cloud 是谁家的机器

ISIF Cloud 成立于 2022 年，自研云平台并运营 AS209554（ISIF OU），业务覆盖云计算、网络传输和 CDN 防护，不是转售商。机房目前覆盖香港、日本东京、新加坡、韩国首尔、美国洛杉矶和中国台北，其中新加坡在 2026 年还扩了一个新区 SGP-D。产品线按线路分成基础计算、大流量 HT、中国优化 COP、中国优化 MAX（COM）、动态路由 CM 和防护 PS 系列，全站在售套餐有 80 多个，支持支付宝付款。

它的定位很明确：做亚太方向的跨境互连，一部分产品线针对大陆三网做了专门回程优化，其余走国际线路。这点直接决定了“同一台 1C1G，价格从 €3.5 到 €48 都存在”的原因，差的钱买的是回程。

## 全套餐价格表

### 香港（HKG）基础计算与大流量

| 套餐 | 配置 | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| HK.HKG-A.1C1G | 1核/1G/20GB | 2.5Gbps | 2TB | €3.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-A.1C2G | 1核/2G/25GB | 2.5Gbps | 2.5TB | €4.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-A.2C2G | 2核/2G/30GB | 2.5Gbps | 3TB | €5.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-A.2C4G | 2核/4G/30GB | 2.5Gbps | 4TB | €8/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-A.4C4G | 4核/4G/60GB | 2.5Gbps | 6TB | €10/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-A.1C0G-HT | 1核/756M/5GB | 2.5Gbps | 10TB | €9/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-A.1C1G-HT | 1核/1G/10GB | 2.5Gbps | 15TB | €12/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-A.2C2G-HT | 2核/2G/20GB | 2.5Gbps | 30TB | €20/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |

### 香港中国优化 COP 与防护 PS

| 套餐 | 配置 | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| HK.HKG-B.1C0G-COP | 1核/768M/20GB | 200Mbps | 1TB | €12/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-B.1C1G-COP | 1核/1G/40GB | 500Mbps | 2TB | €20/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-B.2C2G-COP | 2核/2G/60GB | 1Gbps | 5TB | €40/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-B.4C4G-COP | 4核/4G/80GB | 2.5Gbps | 10TB | €80/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-B.2C4G-PS | 2核/4G/40GB | 10Mbps | 不限 | €28/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-B.4C8G-PS | 4核/8G/80GB | 50Mbps | 不限 | €68/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-B.8C16G-PS | 8核/16G/120GB | 100Mbps | 不限 | €168/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| HK.HKG-B.16C32G-PS | 16核/32G/160GB | 200Mbps | 不限 | €238/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |

### 新加坡（SGP）

| 套餐 | 配置 | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| SG.SGP-A.1C1G | 1核/1G/20GB | 2.5Gbps | 2TB | €3.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-A.1C2G | 1核/2G/25GB | 2.5Gbps | 2.5TB | €4.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-A.2C2G | 2核/2G/30GB | 2.5Gbps | 3TB | €5.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-A.2C4G | 2核/4G/40GB | 5Gbps | 4TB | €8/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-A.4C4G | 4核/4G/60GB | 5Gbps | 6TB | €10/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-A.1C1G-HT | 1核/1G/10GB | 10Gbps | 15TB | €12/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-A.2C2G-HT | 2核/2G/20GB | 10Gbps | 30TB | €20/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-C.1C0G-COP | 1核/768M/20GB | 200Mbps | 1TB | €12/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-C.1C1G-COP | 1核/1G/40GB | 500Mbps | 2TB | €20/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-C.2C2G-COP | 2核/2G/60GB | 1Gbps | 5TB | €40/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-C.4C4G-COP | 4核/4G/80GB | 2.5Gbps | 10TB | €80/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-B.1C0G-COM | 1核/768M/20GB | 1Gbps | 1TB | €24/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-B.1C1G-COM | 1核/1G/40GB | 1Gbps | 2TB | €48/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-B.2C2G-COM | 2核/2G/60GB | 1Gbps | 5TB | €120/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| SG.SGP-B.4C4G-COM | 4核/4G/80GB | 1Gbps | 10TB | €240/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |

### 日本东京（TYO）

| 套餐 | 配置 | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| JP.TYO-A.1C1G | 1核/1G/20GB | 2.5Gbps | 2TB | €3.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| JP.TYO-A.1C2G | 1核/2G/25GB | 2.5Gbps | 2.5TB | €4.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| JP.TYO-A.2C2G | 2核/2G/30GB | 2.5Gbps | 3TB | €5.5/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| JP.TYO-A.2C4G | 2核/4G/30GB | 5Gbps | 4TB | €8/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| JP.TYO-A.4C4G | 4核/4G/60GB | 5Gbps | 6TB | €10/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| JP.TYO-A.1C1G-HT | 1核/1G/10GB | 10Gbps | 15TB | €12/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| JP.TYO-A.2C2G-HT | 2核/2G/20GB | 10Gbps | 30TB | €30/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |

### 美国洛杉矶（LAX）

| 套餐 | 配置 | 带宽 | 月流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| US.LAX-A.1C1G | 1核/1G/20GB | 2.5Gbps | 2TB | €20/年 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| US.LAX-A.1C2G | 1核/2G/25GB | 2.5Gbps | 2.5TB | €3/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| US.LAX-A.2C2G | 2核/2G/30GB | 2.5Gbps | 3TB | €4/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| US.LAX-A.2C4G | 2核/4G/30GB | 5Gbps | 4TB | €6/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |
| US.LAX-A.4C4G | 4核/4G/60GB | 5Gbps | 6TB | €8/月 | [ 购买](https://cloud.isif.net/order/vm?affiliation_code=FREE20) |

除上表外，ISIF 还有中国台北 TW.TPE-A 系列（2C4G 档 €16/月，活动期月付 €12.80、年付 €96 折合 €8/月）、2026 年 8 月上线的洛杉矶 LAX-B COM 系列（2C4G-COM 上市价 €8/月、4C8G-COM €16/月，年付还有额外折扣），以及 2026 年 1 月新开的韩国首尔 GMP-B 系列（电信 CN2 双程、移动 CMIN2、联通 10099/CN2 回，IP 由 KRNIC 下发）。具体档位以官网为准：👉 [查看台北、韩国与洛杉矶 COM 系列的当前价格](https://cloud.isif.net/order/vm?affiliation_code=FREE20)

## 四条产品线的线路差异，这张表比价格表更重要

ISIF 同一个地区会有三四条不同线路，差价最大能到 6 倍。买之前先搞清楚自己买的是哪条：

| 产品线 | 回程线路 | 带宽特征 | 适合谁 |
| --- | --- | --- | --- |
| 基础计算 A / HT | 国际优化，无大陆精品回程 | 2.5G–10Gbps 大口子 | 流媒体、AI 出口、跑分，不追求回国质量 |
| COP 中国优化 | 电信 163 + 联通 10099/4837 + 移动 CMIN2 | 偏低，最低 200Mbps | 想要回国质量但预算有限 |
| COM 中国优化 MAX | 电信 CN2 GIA + 联通 9929 + 移动 CMIN2 | 大带宽，价格约为 COP 两倍 | 对回国线路有极致要求 |
| PS 防护 | 电信 CN2 + 联通 9929 + 移动 CMIN2 | 10–200Mbps 固定小带宽，流量不限 | 小水管业务、怕被 DDoS 的站 |
| CM 动态路由 | 动态调度 | 中规中矩 | 测评普遍反馈体验一般，不优先推荐 |

香港 COM 系列在第三方测评里三网表现都好：电信联通能跑到 550Mbps 以上，移动 300Mbps 以上。新加坡 COM 档 €24/月起，电信 450Mbps 以上、移动 200–300Mbps，短板是联通下行卡在 200Mbps。如果只是个人翻墙看剧，COP 的 €12 档够用；COM 更多是给对稳定性有要求的业务准备的。

## 三网实测数据

### 新加坡 SGP-A（2026 年 1 月数据）

- 深圳电信：平均延迟 240.7ms，丢包 3.125%，下行约 81Mbps，上行约 15.5Mbps
- 济南联通：平均延迟 135.0ms，零丢包，下行约 159Mbps，上行约 67Mbps
- IP 质量：Netflix、Disney+、ChatGPT、Claude、Gemini、TikTok、Amazon Prime 全部识别为 SG 区通过，YouTube CDN 命中 SIN；Spotify 注册失败，MetaAI 被封锁
- 硬件：AMD EPYC 7B13，Sysbench 单核 3442 分，Geekbench 5 单核 1115 分，4K 随机读写合计 311MB/s（77.8k IOPS）

新加坡这台的 IP 质量是亮点，跨国平台解锁近乎全绿，IPv6 侧表现接近。缺点是电信方向延迟 240ms 且有丢包样本，回国质量明显不如东京。

### 东京 TYO-A（2026 年 1 月数据）

深圳电信延迟 47–66ms，下行多在 160–509Mbps 区间，个别 IPv4 样本有 3.8%–6% 的丢包。日区解锁正常。对电信用户来说，东京是基础计算系列里回国延迟最低的地区。

### 洛杉矶 LAX-A（2026 年 12 月数据）

- 洛杉矶本地上下行都接近 5Gbps，口子能跑满
- Geekbench 6 单核 1386 / 多核 3842（EPYC 7443）
- IPv4 原生解锁 Netflix、Disney+、ChatGPT、Claude 和美区 TikTok
- 全国 TCPing 中位延迟 170ms
- 晚高峰家宽下行：电信 712Mbps、联通 775Mbps、移动只剩 74Mbps

回程是国际线路：电信联通经樱花网络（AS49304）转联通 4837，移动走 CMNET。所以别按 CN2 GIA 的预期去买它，它卖的是便宜、大口子和美区全解锁。1C1G 年付 €20 是全站最低门槛，4C4G €8/月 也比香港便宜一截。

### 台北 TPE-A（2026 年 12 月数据）

- Geekbench 6 单核 1637 / 多核 2969（EPYC 7R13），4K 读写约 78MB/s、2 万 IOPS
- 全国 TCPing 中位 66ms，移动方向 80ms 上下
- 台区解锁：Netflix、Disney+ 识别为台湾，ChatGPT、Gemini 可用
- 晚高峰家宽下行：电信 31Mbps、联通 145Mbps、移动 1.47Mbps

台北这台买的是“台湾 IP”，看台区流媒体和移动用户低延迟有优势。但要注意移动方向延迟虽低，实测下载速度极差，别只看 ping 决定。

### 首尔（2026 年 1 月数据）

实测机为 2C4G、200Mbps、1TB 流量档，约 $19.2/月。Geekbench 6 单核 1484 / 多核 2674，4K 读写 31–37MB/s。Netflix 和 YouTube Premium 识别为 KR 区，Disney+ 检测失败，B 站看不了。IPv4 走樱花网络经香港入，IPv6 挂在 AS209554 下。深圳电信单线程下行只有 23.5Mbps，国内方向明显偏弱，这台更适合纯海外用途或韩国 IP 落地。

## 退款政策和稳定性：下单前必须知道的

ISIF 的服务条款写的是**有条件退款**，不是无理由退款。2026 年 5 月 NodeSeek 上有一篇公开记录值得参考：一位新加坡用户 3 月底起陆续遇到 SSH 失联、断流、iperf3 低至 1Mbps，官方承认 4 月起持续受攻击影响，5 月 9 日在白天做了约 12 小时的机房迁移，迁移后质量问题仍未解决；最终申请退款时，800 多元人民币的费用只退回 600 多元，且**只能退到账户余额，无法原路退回支付渠道**。

另有两点：

- 官方暂无 Looking Glass，下单前只能靠第三方测评或自己买月付验证
- 商家经常做限时活动，例如 PS 系列曾推出年付只付 10 个月、中秋期间新加坡和日本 COP 月付 8 折，都在 Telegram 官方频道 @isifchannel 发布

这套退款机制意味着年付的钱有“被困在余额里”的风险。我的建议是：第一次买先月付，跑两周确认线路符合预期，再决定要不要转年付吃折扣。👉 [月付开通一台 1C1G 先试试线路](https://cloud.isif.net/order/vm?affiliation_code=FREE20)

## 适合谁买，谁该绕开

**适合：**

- 想要便宜大带宽国际线路，跑流媒体解锁、AI 出口、Docker 测试、跑分折腾
- 需要 SG/JP/美区干净 IP 做落地，预算控制在 €4–8/月
- 对香港回国质量有要求但预算有限的，COP 档 €12–20 是性价比区间
- 业务怕 DDoS、流量大但对带宽要求不高的，香港 PS 系列无限流量是同类里少见的配置

**不适合：**

- 移动用户重度晚高峰使用：洛杉矶晚高峰移动只剩 74Mbps，台北移动实测 1.47Mbps，这两地移动要慎选
- 把年付当硬承诺的生产业务：退款只到余额，出问题时退出成本不低
- 必须要 CN2 GIA 级延迟且预算敏感的电信用户：只有 COM 系列满足，起步 €24/月，比同类 CN2 GIA 商家不一定便宜多少

## 常见问题

**支持支付宝吗？** 支持，下单可直接用支付宝付款。

**有优惠码吗？** 注册有赠送额度的活动，官网不定期在节日做月付折扣或年付 10 个月的促销，具体以官方频道当时公告为准。下单链接里的 affiliation_code 参数会自动带上注册优惠。

**续费会涨价吗？** 目前公开测评中未见续费涨价的案例，但 COM、COP 等系列的活动价与常规价差距大，下单时看清是活动价还是长期价。

**哪台最值得先买？** 预算极低选洛杉矶 1C1G 年付 €20；想要月付灵活选香港或新加坡 1C1G €3.5/月。

## 最后一句话的选购规则

只需要国际线路和大口子：洛杉矶 1C1G（€20/年）或港/新/日 1C1G（€3.5/月），闭眼选，性能和 IP 质量都有实测背书。需要回国质量：香港或新加坡 COP 从 €12 起步，预算翻倍上 COM。移动用户：先看上文晚高峰数据再决定地区。下单前确认两件事，第一单用月付，活动价是否为长期价。👉 [用月付开通 ISIF Cloud，先验证线路再决定年付](https://cloud.isif.net/order/vm?affiliation_code=FREE20)
