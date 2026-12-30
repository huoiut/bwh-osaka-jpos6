# 搬瓦工大阪 JPOS_6 深度评测：AMD EPYC Genoa 硬件 + 三网 CN2GIA 回程，值得入手吗？

搬瓦工在日本大阪的 JPOS_6 机房是其自有机房，定位为三网 CN2GIA 精品线路节点。本文从硬件性能、三网测速、延迟表现、去回程路由、流媒体解锁等维度，对该机房当前在售的套餐做一次完整实测，供选购前参考。

## 在售套餐一览

| 内存 | CPU | SSD | 流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 2G | 2核 | 40G | 500G/月 | $49/月 | [立即选购](https://lihi2.me/vUseg) |
| 4G | 4核 | 80G | 1T/月 | $86/月 | [立即选购](https://lihi2.me/vUseg) |
| 8G | 6核 | 160G | 2T/月 | $165/月 | [立即选购](https://lihi2.me/vUseg) |
| 16G | 8核 | 320G | 4T/月 | $329/月 | [立即选购](https://lihi2.me/vUseg) |
| 32G | 10核 | 640G | 6T/月 | $549/月 | [立即选购](https://lihi2.me/vUseg) |
| 64G | 12核 | 1T | 8T/月 | $1059/月 | [立即选购](https://lihi2.me/vUseg) |

---

## 硬件配置与跑分表现

处理器采用 AMD EPYC Genoa（9 系），Geekbench 6 单核 1664、多核 7069，成绩相当亮眼；磁盘 IO 同样不拖后腿，4K 混合读写 525.79 MB/s，64k 块 4.65 GB/s，512k 与 1m 块分别跑到 11.33 GB/s 和 10.81 GB/s。放在同价位产品里，这套硬件基本属于顶配水准，挑不出明显短板。

```
Fri Jun 5 01:16:15 CST 2026

Basic System Information:
---------------------------------
Uptime         : 0 days, 2 hours, 34 minutes
Processor      : AMD EPYC-Genoa Processor
CPU cores      : 6 @ 2944.468 MHz
AES-NI         : ✔ Enabled
VM-x/AMD-V     : ❌ Disabled
RAM            : 7.8 GiB
Swap           : 1024.0 MiB
Disk           : 157.4 GiB
Distro         : Debian GNU/Linux 13 (trixie)
Kernel         : 6.12.90+deb13.1-amd64
VM Type        : KVM
IPv4/IPv6      : ✔ Online / ❌ Offline

IPv4 Network Information:
---------------------------------
ISP        : IT7 Networks Inc
ASN        : AS25820 IT7 Networks Inc
Location   : Osaka, Osaka (27)
Country    : Japan

fio Disk Speed Tests (Mixed R/W 50/50) (Partition /dev/sda2):
---------------------------------
Block Size | 4k (IOPS)         | 64k (IOPS)
------     | --- ----           | ---- ----
Read       | 262.55 MB/s (65.6k) | 2.31 GB/s (36.2k)
Write      | 263.24 MB/s (65.8k) | 2.33 GB/s (36.4k)
Total      | 525.79 MB/s (131.4k) | 4.65 GB/s (72.6k)
           |                    |
Block Size | 512k (IOPS)       | 1m (IOPS)
------     | --- ----           | ---- ----
Read       | 5.52 GB/s (10.7k)  | 5.23 GB/s (5.1k)
Write      | 5.81 GB/s (11.3k)  | 5.57 GB/s (5.4k)
Total      | 11.33 GB/s (22.1k) | 10.81 GB/s (10.5k)

Geekbench 6 Benchmark Test:
---------------------------------
Test            | Value
Single Core     | 1664
Multi Core      | 7069
Full Test       | https://browser.geekbench.com/v6/cpu/18237237
```

---

## 三网测速与延迟

单线程测速结果很漂亮，在亚太节点里能跑出这样的速率已经相当难得。

![](./assets/img-3a81230633.png)

延迟方面，电信与联通都处于正常区间；移动因为绕行香港，延迟明显偏高。

![](./assets/img-23ec68bb68.png)

---

## 三网路由拆解

测试 IP：212.50.234.\*

**去程路径**

- 电信：上海 CN2 → 东京 CTG → 大阪
- 联通：上海 4837 → 东京 4837 → 大阪
- 移动：北京移动 → 香港 9808 → 东京软银 → 大阪

**回程路径**：三网统一走 CN2GIA，质量很好。

路由小结：电信与联通的路径非常笔直，表现漂亮；移动需绕经香港，延迟吃亏。综合排序为 电信 > 联通 > 移动。

### 三网回程 Trace

```
北京电信
1  172.22.31.200      * RFC1918                    25.24 ms / 21.14 ms / 11.76 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   1.21 ms / 0.74 ms / 0.67 ms
3  69.194.166.241     *                            日本 东京都 东京 电信/CTGNet                 7.33 ms / 7.32 ms / 7.31 ms
4  203.22.182.174     * [CTG-CN]                  日本 东京都 东京                          35.96 ms / 35.96 ms / 36.01 ms
5  *
6  59.43.159.17       * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        40.38 ms / 37.76 ms / 43.31 ms
7  59.43.46.81        * [CN2-BackBone]            中国 北京 chinatelecom.cn 电信            58.26 ms / 58.59 ms / * ms
8  *
9  106.37.254.177     AS4847 [CHINANET-HN]        中国 北京市 bj.189.cn 电信                58.69 ms / * ms / * ms
10 106.120.254.2      AS4847 [CHINANET-GD]        中国 北京 bj.189.cn                      59.67 ms / 59.18 ms / 59.35 ms
11 219.141.147.210    AS4847 [CHINATELECOM-BJ]    中国 北京 bj.189.cn                      59.19 ms / 59.70 ms / 59.17 ms

上海电信
1  172.22.31.200      * RFC1918                    8.83 ms / 16.22 ms / 17.93 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   1.31 ms / 0.61 ms / 0.64 ms
3  203.22.177.193     * [CTG-CN]                  中国 香港 电信                          7.06 ms / 7.80 ms / 7.11 ms
4  *
5  59.43.247.233      * [CN2-Global]              中国 上海 X-I chinatelecom.cn 电信        34.46 ms / * ms / * ms
6  59.43.130.213      * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        42.05 ms / 39.75 ms / 37.63 ms
7  61.152.24.194      AS4812 [CHINANET-SH]        中国 上海 chinatelecom.cn 电信            34.63 ms / 34.66 ms / 34.66 ms
8  124.74.229.238     AS4812 [CHINANET-SH]        中国 上海 chinatelecom.cn 电信            36.14 ms / 35.14 ms / 91.45 ms
9  202.96.209.133     AS4812 [CHINANET-SH]        中国 上海 chinatelecom.cn 电信            34.74 ms / 34.71 ms / 34.73 ms

深圳电信
1  172.22.31.200      * RFC1918                    16.58 ms / 1.65 ms / 6.40 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   1.50 ms / 0.70 ms / 0.74 ms
3  69.194.166.241     *                            日本 东京都 东京 电信/CTGNet JP.TYO.CTGNet 17.11 ms / 7.27 ms / 7.64 ms
4  203.22.182.174     * [CTG-CN]                  日本 东京都 东京                          36.12 ms / 36.01 ms / * ms
5  59.43.39.117       * [CN2-BackBone]            中国 上海 X-I chinatelecom.cn 电信        34.03 ms / * ms / * ms
6  59.43.159.17       * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        36.81 ms / 42.22 ms / 39.53 ms
7  59.43.80.141       * [CN2-BackBone]            中国 上海 chinatelecom.cn 电信            37.17 ms / 35.57 ms / * ms
8  202.97.19.54       AS4134 [CHINANET-BB]        中国 广东 广州 chinatelecom.com.cn 电信      56.79 ms / 56.79 ms / 56.76 ms
9  202.105.158.37     AS4134 [CHINANET-GD]        中国 广东 深圳 chinatelecom.com.cn 电信      62.63 ms / 61.14 ms / 61.07 ms
10~30 *

北京联通
1  172.22.31.200      * RFC1918                    15.19 ms / 17.71 ms / 17.08 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   0.69 ms / 0.64 ms / 0.70 ms
3  203.22.177.193     * [CTG-CN]                  中国 香港 电信                          7.10 ms / 7.13 ms / 7.15 ms
4  203.22.182.98      * [CTG-CN]                  日本 东京都 东京 163-CTG CTGNet          31.88 ms / 31.84 ms / * ms
5  59.43.39.81        * [CN2-BackBone]            中国 上海 X-I chinatelecom.cn 电信        33.89 ms / 33.91 ms / * ms
6  59.43.22.5         * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        37.79 ms / 39.54 ms / 41.27 ms
7  59.43.80.141       * [CN2-BackBone]            中国 上海 chinatelecom.cn 电信            34.24 ms / 37.49 ms / * ms
8  202.97.124.229     AS4134 [CHINANET-BB]        中国 北京 chinatelecom.com.cn 电信          52.40 ms / * ms / * ms
9  *
10 *
11 219.158.13.77     AS4837 [CU169-BACKBONE]     中国 北京 chinaunicom.cn 联通            57.29 ms / 61.21 ms / 56.91 ms
12 202.96.12.186      AS4808 [UNICOM-BJ]          中国 北京 4808-Core www.bbn.com.cn 联通  54.72 ms / 54.71 ms / 55.05 ms
13 202.106.50.1       AS4808 [UNICOM-BJ]          中国 北京 丰台区 www.bbn.com.cn 联通    51.68 ms / 51.67 ms / 51.66 ms

上海联通
1  172.22.31.200      * RFC1918                    14.38 ms / 13.71 ms / 16.05 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   0.70 ms / 0.86 ms / 0.51 ms
3  203.22.177.193     * [CTG-CN]                  中国 香港 电信                          7.05 ms / 7.09 ms / 7.05 ms
4  203.22.182.98      * [CTG-CN]                  日本 东京都 东京 163-CTG CTGNet          31.88 ms / 31.79 ms / * ms
5  *
6  *
7  219.158.38.241     AS4837 [CU169-BACKBONE]     中国 上海 chinaunicom.cn 联通            34.33 ms / 34.29 ms / 34.29 ms
8  *
9  139.226.210.86     AS17621 [UNICOM-SH]         中国 上海 chinaunicom.cn 联通            40.75 ms / * ms / * ms
10 *
11 210.22.97.1        AS17621 [CNCNET-SH]          中国 上海 闵行区 chinaunicom.cn 联通      41.97 ms / 41.99 ms / 41.96 ms

深圳联通
1  172.22.31.200      * RFC1918                    15.76 ms / 21.66 ms / 17.63 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   0.65 ms / 0.69 ms / 4.60 ms
3  69.194.166.241     *                            日本 东京都 东京 电信/CTGNet JP.TYO.CTGNet 7.35 ms / 7.32 ms / 7.37 ms
4  203.22.182.174     * [CTG-CN]                  日本 东京都 东京 CT163.JP.TYO.CTGNet    36.00 ms / 36.55 ms / * ms
5  59.43.38.161       * [CN2-BackBone]            中国 上海 X-I chinatelecom.cn 电信        36.51 ms / 36.50 ms / 36.57 ms
6  59.43.138.49       * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        40.68 ms / 37.64 ms / 35.12 ms
7  59.43.141.145      * [CN2-BackBone]            中国 广东 广州 chinatelecom.cn 电信        57.49 ms / 57.42 ms / 57.48 ms
8  219.158.38.245     AS4837 [CU169-BACKBONE]     中国 广东 广州 chinaunicom.cn 联通        61.07 ms / 60.76 ms / 60.86 ms
9  *
10 221.4.0.130       AS17816 [UNICOM-GD]         中国 广东 深圳 中国联通 联通            66.09 ms / * ms / * ms
11 120.80.147.254    AS17623 [APNIC-AP]          中国 广东 深圳 chinaunicom.cn 联通            71.76 ms / 70.07 ms / 85.79 ms
12 210.21.196.6      AS17623                      中国 广东 深圳 宝安区 chinaunicom.cn 联通 dns2-ftcg.gdsz.cncnet.net 70.19 ms / 70.13 ms / 70.15 ms

北京移动
1  172.22.31.200      * RFC1918                    20.02 ms / 13.06 ms / 19.58 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   0.70 ms / 0.70 ms / 0.67 ms
3  203.22.177.193     * [CTG-CN]                  中国 香港 电信                          7.06 ms / 7.10 ms / 7.05 ms
4  203.22.182.98      * [CTG-CN]                  日本 东京都 东京 163-CTG CTGNet CT163.JP.TYO.CTGNet 31.86 ms / 31.88 ms / * ms
5  59.43.39.97        * [CN2-BackBone]            中国 上海 X-I chinatelecom.cn 电信        33.95 ms / 33.93 ms / * ms
6  59.43.22.5         * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        37.36 ms / 35.08 ms / 40.98 ms
7  59.43.80.141       * [CN2-BackBone]            中国 上海 chinatelecom.cn 电信            34.17 ms / 34.28 ms / 34.12 ms
8  *
9  202.97.117.218     AS4134 [CHINANET-BB]        中国 北京 北京 chinatelecom.com.cn 电信      52.87 ms / 56.91 ms / * ms
10 *
11 221.183.94.25      AS9808 [CMNET]              中国 北京 chinamobileltd.com 移动         76.24 ms / * ms / * ms
12 221.183.46.178     AS9808 [CMNET]              中国 北京 chinamobileltd.com 移动         70.59 ms / 70.53 ms / 70.56 ms
13 221.183.130.142    AS9808 [CMNET]              中国 北京 chinamobileltd.com 移动         73.53 ms / * ms / * ms
14 221.179.155.161    AS56048 [CMNET]             中国 北京 bj.10086.cn 移动               75.50 ms / 75.53 ms / 75.50 ms

上海移动
1  172.22.31.200      * RFC1918                    22.37 ms / 12.15 ms / 18.05 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   6.20 ms / 0.54 ms / 0.73 ms
3  203.22.177.193     * [CTG-CN]                  中国 香港 电信                          7.12 ms / 7.10 ms / 7.22 ms
4  203.22.182.98      * [CTG-CN]                  日本 东京都 东京 163-CTG CTGNet CT163.JP.TYO.CTGNet 31.80 ms / * ms / * ms
5  59.43.39.189       * [CN2-BackBone]            中国 上海 X-I chinatelecom.cn 电信        31.96 ms / * ms / * ms
6  59.43.159.97       * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        34.41 ms / * ms / * ms
7  59.43.80.145       * [CN2-BackBone]            中国 上海 chinatelecom.cn 电信            44.80 ms / 40.75 ms / 38.54 ms
8  202.97.62.106      AS4134 [CHINANET-BB]        中国 上海 chinatelecom.com.cn 电信          62.39 ms / * ms / * ms
9  221.183.123.57     AS9808 [CMNET]              中国 上海 chinamobileltd.com 移动         71.89 ms / * ms / * ms
10 221.183.90.241     AS9808 [CMNET]              中国 上海 chinamobileltd.com 移动         75.17 ms / 75.18 ms / * ms
11 221.183.144.78     AS9808 [CMNET]              中国 上海 chinamobileltd.com 移动         76.17 ms / * ms / * ms
12 *
13 211.136.112.252    AS24400 [CMNET]             中国 上海 sh.10086.cn 移动               75.98 ms / 75.66 ms / 75.65 ms
14 211.136.112.200    AS24400 [CMNET]             中国 上海 浦东新区 sh.10086.cn 移动         77.72 ms / 77.87 ms / 77.40 ms

深圳移动
1  172.22.31.200      * RFC1918                    14.17 ms / 5.59 ms / 21.83 ms
2  121.59.140.81      AS23764 [CN2-BACKBONE]       日本 东京都 东京 chinatelecomglobal.com 电信   0.69 ms / 0.83 ms / 0.68 ms
3  69.194.166.241     *                            日本 东京都 东京 电信/CTGNet JP.TYO.CTGNet 7.23 ms / 7.33 ms / 7.27 ms
4  203.22.182.174     * [CTG-CN]                  日本 东京都 东京 CT163.JP.TYO.CTGNet    35.98 ms / 36.00 ms / * ms
5  59.43.39.209       * [CN2-BackBone]            中国 上海 X-I chinatelecom.cn 电信        33.88 ms / 35.16 ms / 34.09 ms
6  59.43.22.17        * [CN2-BackBone]            中国 上海 I-C chinatelecom.cn 电信        34.61 ms / 34.59 ms / * ms
7  59.43.80.145       * [CN2-BackBone]            中国 上海 chinatelecom.cn 电信            37.75 ms / 37.83 ms / * ms
8~11 *
12 221.183.71.78     AS9808 [CMNET]              中国 广东 广州 chinamobileltd.com 移动         98.08 ms / 98.02 ms / 97.88 ms
13 221.183.110.166    AS9808 [CMNET]              中国 广东 广州 chinamobileltd.com 移动        102.75 ms / 102.55 ms / 102.50 ms
14 120.196.165.24    AS56040 [APNIC-AP]          中国 广东 深圳 gd.10086.cn 移动 ns6.gd.cnmobile.net 98.92 ms / 98.88 ms / 98.88 ms
```

---

## 流媒体解锁情况

解锁能力表现平平，没有特别突出的项目，若以流媒体为主要用途需自行评估。

![](./assets/img-fa42c8d2c1.png)

---

## 总结与选购建议

整体来看，这台机器的硬件底子很扎实；线路方面电信与联通达到顶级水准，移动因绕港略显逊色；IP 的流媒体解锁能力一般。综合判断，它很适合用来建站、部署项目或作为代理节点，属于一台综合素质不错的产品。

另外值得注意的一点是，该套餐支持在新加坡 CN2、香港 CMI、美西 CN2 之间自由切换机房，灵活性相当高，截图如下：

![](./assets/img-4b2c2d8fd1.png)

如果你的访客以电信、联通用户为主，这条大阪 CN2GIA 线路会是很稳妥的选择；想直接查看最新套餐与库存，可前往[搬瓦工官方选购页面](https://lihi2.me/vUseg)了解详情，入手前建议结合自身流量需求挑选对应配置。

 