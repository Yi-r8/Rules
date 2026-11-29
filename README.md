# Rules

自用规则仓库：fork 自 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)，规则按使用场景分类，名称即链接（指向本仓库 raw 地址，长按可复制）。

- **来源**：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)（上游每日更新）
- **维护人**：Yi-r8
- **同步方式**：本仓库是上游的 fork，在仓库页面点 **Sync fork** 即可同步上游最新规则；上游即使删库，本仓库也不受影响
- **说明**：只做镜像与索引，规则内容与上游一致；`script/`、`rewrite/` 等目录为上游原样保留，自行取用、风险自担

## 格式索引

| 格式 | 规则数 | 索引 |
| --- | ---: | --- |
| Surge | 667 | 本页下方 |
| Loon | 667 | [docs/Loon.md](docs/Loon.md) |
| QuantumultX | 667 | [docs/QuantumultX.md](docs/QuantumultX.md) |
| Shadowrocket | 666 | [docs/Shadowrocket.md](docs/Shadowrocket.md) |
| Clash | 666 | [docs/Clash.md](docs/Clash.md) |
| AdGuard | 6 | [docs/AdGuard.md](docs/AdGuard.md) |

## Surge 规则

### 🛡️ 广告与隐私

| 名称 | 大小 |
| --- | ---: |
| [AdColony](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdColony/AdColony.list) | 184 B |
| [AdGuardSDNSFilter](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdGuardSDNSFilter/AdGuardSDNSFilter_Domain.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdGuardSDNSFilter/AdGuardSDNSFilter_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdGuardSDNSFilter/AdGuardSDNSFilter_All_No_Resolve.list)</sub> | 2.18 MB |
| [Advertising](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Advertising/Advertising.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Advertising/Advertising_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Advertising/Advertising_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Advertising/Advertising_Domain.list) · [MITM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Advertising/Advertising_MITM.sgmodule) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Advertising/Advertising_Resolve.list)</sub> | 26.3 KB |
| [AdvertisingLite](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingLite/AdvertisingLite.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingLite/AdvertisingLite_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingLite/AdvertisingLite_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingLite/AdvertisingLite_Domain.list) · [MITM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingLite/AdvertisingLite_MITM.sgmodule) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingLite/AdvertisingLite_Resolve.list)</sub> | 12.6 KB |
| [AdvertisingMiTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingMiTV/AdvertisingMiTV.list) | 4.5 KB |
| [AdvertisingTest](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingTest/AdvertisingTest.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingTest/AdvertisingTest_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingTest/AdvertisingTest_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingTest/AdvertisingTest_Domain.list) · [MITM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingTest/AdvertisingTest_MITM.sgmodule) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdvertisingTest/AdvertisingTest_Resolve.list)</sub> | 27.1 KB |
| [BlockHttpDNS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BlockHttpDNS/BlockHttpDNS.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BlockHttpDNS/BlockHttpDNS_Resolve.list)</sub> | 2.3 KB |
| [EasyPrivacy](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EasyPrivacy/EasyPrivacy_Domain.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EasyPrivacy/EasyPrivacy_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EasyPrivacy/EasyPrivacy_All_No_Resolve.list)</sub> | 906.4 KB |
| [MIUIPrivacy](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MIUIPrivacy/MIUIPrivacy.list) | 978 B |
| [Privacy](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Privacy/Privacy.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Privacy/Privacy_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Privacy/Privacy_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Privacy/Privacy_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Privacy/Privacy_Resolve.list)</sub> | 821 B |
| [YouMengChuangXiang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YouMengChuangXiang/YouMengChuangXiang.list) | 718 B |

### 🇨🇳 国内直连

| 名称 | 大小 |
| --- | ---: |
| [AirChina](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AirChina/AirChina.list) | 219 B |
| [AmazonCN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AmazonCN/AmazonCN.list) | 1.6 KB |
| [China](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/China/China.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/China/China_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/China/China_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/China/China_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/China/China_Resolve.list)</sub> | 2.0 KB |
| [ChinaASN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaASN/ChinaASN.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaASN/ChinaASN_Resolve.list)</sub> | 24.4 KB |
| [ChinaDNS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaDNS/ChinaDNS.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaDNS/ChinaDNS_Resolve.list)</sub> | 279 B |
| [ChinaIPs](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaIPs/ChinaIPs.list) <sub>[No_IPv6](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaIPs/ChinaIPs_No_IPv6.list) · [No_IPv6_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaIPs/ChinaIPs_No_IPv6_Resolve.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaIPs/ChinaIPs_Resolve.list)</sub> | 688.4 KB |
| [ChinaIPsBGP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaIPsBGP/ChinaIPsBGP.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaIPsBGP/ChinaIPsBGP_Resolve.list)</sub> | 132.3 KB |
| [ChinaMax](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMax/ChinaMax.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMax/ChinaMax_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMax/ChinaMax_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMax/ChinaMax_Domain.list) · [No_IPv6](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMax/ChinaMax_No_IPv6.list) · [No_IPv6_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMax/ChinaMax_No_IPv6_Resolve.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMax/ChinaMax_Resolve.list)</sub> | 446.6 KB |
| [ChinaMaxNoIP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoIP/ChinaMaxNoIP.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoIP/ChinaMaxNoIP_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoIP/ChinaMaxNoIP_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoIP/ChinaMaxNoIP_Domain.list)</sub> | 3.6 KB |
| [ChinaMaxNoMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoMedia/ChinaMaxNoMedia.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoMedia/ChinaMaxNoMedia_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoMedia/ChinaMaxNoMedia_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoMedia/ChinaMaxNoMedia_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMaxNoMedia/ChinaMaxNoMedia_Resolve.list)</sub> | 446.5 KB |
| [ChinaMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMedia/ChinaMedia.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMedia/ChinaMedia_Resolve.list)</sub> | 14.0 KB |
| [ChinaMobile](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMobile/ChinaMobile.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaMobile/ChinaMobile_Resolve.list)</sub> | 1.2 KB |
| [ChinaNews](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaNews/ChinaNews.list) | 264 B |
| [ChinaNoMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaNoMedia/ChinaNoMedia.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaNoMedia/ChinaNoMedia_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaNoMedia/ChinaNoMedia_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaNoMedia/ChinaNoMedia_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaNoMedia/ChinaNoMedia_Resolve.list)</sub> | 1.8 KB |
| [ChinaTelecom](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaTelecom/ChinaTelecom.list) | 2.3 KB |
| [ChinaTest](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaTest/ChinaTest.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaTest/ChinaTest_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaTest/ChinaTest_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaTest/ChinaTest_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaTest/ChinaTest_Resolve.list)</sub> | 3.0 KB |
| [ChinaUnicom](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaUnicom/ChinaUnicom.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChinaUnicom/ChinaUnicom_Resolve.list)</sub> | 1.1 KB |
| [Cloudflarecn](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Cloudflarecn/Cloudflarecn.list) | 573 B |
| [Cnet](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Cnet/Cnet.list) | 176 B |
| [CNKI](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CNKI/CNKI.list) | 604 B |
| [CNN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CNN/CNN.list) | 296 B |
| [CNNIC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CNNIC/CNNIC.list) | 972 B |
| [Direct](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Direct/Direct.list) | 7.2 KB |
| [GovCN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GovCN/GovCN.list) | 573 B |
| [IPTVMainland](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IPTVMainland/IPTVMainland.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IPTVMainland/IPTVMainland_Resolve.list)</sub> | 72.9 KB |
| [Lan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Lan/Lan.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Lan/Lan_Resolve.list)</sub> | 4.7 KB |
| [LanZouYun](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LanZouYun/LanZouYun.list) | 1.1 KB |
| [SteamCN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SteamCN/SteamCN.list) | 662 B |

### 🌍 全球与基础

| 名称 | 大小 |
| --- | ---: |
| [AppleProxy](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleProxy/AppleProxy.list) | 1.5 KB |
| [Global](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Global/Global.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Global/Global_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Global/Global_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Global/Global_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Global/Global_Resolve.list)</sub> | 6.1 KB |
| [GlobalMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalMedia/GlobalMedia.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalMedia/GlobalMedia_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalMedia/GlobalMedia_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalMedia/GlobalMedia_Domain.list) · [MITM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalMedia/GlobalMedia_MITM.sgmodule) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalMedia/GlobalMedia_Resolve.list)</sub> | 34.9 KB |
| [GlobalScholar](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalScholar/GlobalScholar.list) | 6.5 KB |
| [GlobalSign](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GlobalSign/GlobalSign.list) | 549 B |
| [Proxy](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Proxy/Proxy.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Proxy/Proxy_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Proxy/Proxy_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Proxy/Proxy_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Proxy/Proxy_Resolve.list)</sub> | 4.4 KB |
| [ProxyLite](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ProxyLite/ProxyLite.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ProxyLite/ProxyLite_Resolve.list)</sub> | 26.8 KB |
| [WorldofWarcraft](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WorldofWarcraft/WorldofWarcraft.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WorldofWarcraft/WorldofWarcraft_Resolve.list)</sub> | 449 B |

### 🎬 流媒体与视频

| 名称 | 大小 |
| --- | ---: |
| [Abema](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Abema/Abema.list) | 737 B |
| [AbemaTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AbemaTV/AbemaTV.list) | 943 B |
| [AcFun](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AcFun/AcFun.list) | 284 B |
| [AmazonPrimeVideo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AmazonPrimeVideo/AmazonPrimeVideo.list) | 1.1 KB |
| [AppleTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleTV/AppleTV.list) | 474 B |
| [ATTWatchTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ATTWatchTV/ATTWatchTV.list) | 318 B |
| [Bahamut](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Bahamut/Bahamut.list) | 387 B |
| [BesTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BesTV/BesTV.list) | 336 B |
| [BiliBili](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BiliBili/BiliBili.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BiliBili/BiliBili_Resolve.list)</sub> | 4.6 KB |
| [BiliBiliIntl](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BiliBiliIntl/BiliBiliIntl.list) | 233 B |
| [CableTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CableTV/CableTV.list) | 211 B |
| [CCTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CCTV/CCTV.list) | 1.2 KB |
| [CETV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CETV/CETV.list) | 225 B |
| [Dailymotion](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dailymotion/Dailymotion.list) | 287 B |
| [DAZN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DAZN/DAZN.list) | 825 B |
| [Disney](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Disney/Disney.list) | 5.5 KB |
| [DouYin](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DouYin/DouYin.list) | 533 B |
| [Douyu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Douyu/Douyu.list) | 495 B |
| [Emby](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Emby/Emby.list) | 1.6 KB |
| [EncoreTVB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EncoreTVB/EncoreTVB.list) | 361 B |
| [Espn](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Espn/Espn.list) | 459 B |
| [FuboTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FuboTV/FuboTV.list) | 202 B |
| [HamiVideo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HamiVideo/HamiVideo.list) | 326 B |
| [HBO](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HBO/HBO.list) | 1.7 KB |
| [HBOAsia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HBOAsia/HBOAsia.list) | 877 B |
| [HBOHK](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HBOHK/HBOHK.list) | 885 B |
| [HBOUSA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HBOUSA/HBOUSA.list) | 516 B |
| [HKOpenTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HKOpenTV/HKOpenTV.list) | 207 B |
| [HuaShuTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HuaShuTV/HuaShuTV.list) | 299 B |
| [Hulu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hulu/Hulu.list) | 1.8 KB |
| [HuluJP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HuluJP/HuluJP.list) | 280 B |
| [HuluUSA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HuluUSA/HuluUSA.list) | 1.6 KB |
| [HunanTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HunanTV/HunanTV.list) | 361 B |
| [HuYa](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HuYa/HuYa.list) | 256 B |
| [HWTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HWTV/HWTV.list) | 239 B |
| [IPTVOther](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IPTVOther/IPTVOther.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IPTVOther/IPTVOther_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IPTVOther/IPTVOther_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IPTVOther/IPTVOther_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IPTVOther/IPTVOther_Resolve.list)</sub> | 18.4 KB |
| [iQIYI](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iQIYI/iQIYI.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iQIYI/iQIYI_Resolve.list)</sub> | 2.0 KB |
| [iQIYIIntl](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iQIYIIntl/iQIYIIntl.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iQIYIIntl/iQIYIIntl_Resolve.list)</sub> | 913 B |
| [ITV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ITV/ITV.list) | 288 B |
| [Kantv](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Kantv/Kantv.list) | 177 B |
| [KKTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KKTV/KKTV.list) | 340 B |
| [LeTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LeTV/LeTV.list) | 491 B |
| [LineTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LineTV/LineTV.list) | 520 B |
| [LiTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LiTV/LiTV.list) | 233 B |
| [myTVSUPER](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/myTVSUPER/myTVSUPER.list) | 397 B |
| [NaverTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NaverTV/NaverTV.list) | 251 B |
| [Netflix](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Netflix/Netflix.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Netflix/Netflix_Resolve.list)</sub> | 39.5 KB |
| [Niconico](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Niconico/Niconico.list) | 419 B |
| [NivodTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NivodTV/NivodTV.list) | 365 B |
| [PandoraTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PandoraTV/PandoraTV.list) | 210 B |
| [ParamountPlus](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ParamountPlus/ParamountPlus.list) | 486 B |
| [Peacock](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Peacock/Peacock.list) | 226 B |
| [PPTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PPTV/PPTV.list) | 630 B |
| [PrimeVideo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PrimeVideo/PrimeVideo.list) | 749 B |
| [TencentVideo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TencentVideo/TencentVideo.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TencentVideo/TencentVideo_Resolve.list)</sub> | 2.2 KB |
| [TikTok](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TikTok/TikTok.list) | 1.2 KB |
| [TVB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TVB/TVB.list) | 891 B |
| [TVer](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TVer/TVer.list) | 356 B |
| [Twitch](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Twitch/Twitch.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Twitch/Twitch_Resolve.list)</sub> | 917 B |
| [VidolTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/VidolTV/VidolTV.list) | 179 B |
| [Vimeo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Vimeo/Vimeo.list) | 593 B |
| [ViuTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ViuTV/ViuTV.list) | 594 B |
| [WeTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WeTV/WeTV.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WeTV/WeTV_Resolve.list)</sub> | 505 B |
| [Youku](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Youku/Youku.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Youku/Youku_Resolve.list)</sub> | 1.1 KB |
| [YouTube](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YouTube/YouTube.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YouTube/YouTube_Resolve.list)</sub> | 5.3 KB |
| [YouTubeMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YouTubeMusic/YouTubeMusic.list) | 327 B |
| [ZeeTV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZeeTV/ZeeTV.list) | 366 B |

### 🎵 音乐与播客

| 名称 | 大小 |
| --- | ---: |
| [AppleMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleMusic/AppleMusic.list) | 528 B |
| [Deezer](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Deezer/Deezer.list) | 239 B |
| [HibyMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HibyMusic/HibyMusic.list) | 231 B |
| [JOOX](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JOOX/JOOX.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JOOX/JOOX_Resolve.list)</sub> | 462 B |
| [KKBOX](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KKBOX/KKBOX.list) | 393 B |
| [KugouKuwo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KugouKuwo/KugouKuwo.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KugouKuwo/KugouKuwo_Resolve.list)</sub> | 3.7 KB |
| [KuKeMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KuKeMusic/KuKeMusic.list) | 231 B |
| [LastFM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LastFM/LastFM.list) | 966 B |
| [Migu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Migu/Migu.list) | 314 B |
| [MOOMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MOOMusic/MOOMusic.list) | 186 B |
| [NetEaseMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NetEaseMusic/NetEaseMusic.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NetEaseMusic/NetEaseMusic_Resolve.list)</sub> | 1.2 KB |
| [Pandora](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Pandora/Pandora.list) | 241 B |
| [SoundCloud](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SoundCloud/SoundCloud.list) | 275 B |
| [Spotify](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Spotify/Spotify.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Spotify/Spotify_Resolve.list)</sub> | 1.2 KB |
| [TaiheMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TaiheMusic/TaiheMusic.list) | 404 B |
| [TIDAL](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TIDAL/TIDAL.list) | 330 B |
| [XiamiMusic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XiamiMusic/XiamiMusic.list) | 284 B |

### 💬 社交与通讯

| 名称 | 大小 |
| --- | ---: |
| [BaiDuTieBa](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BaiDuTieBa/BaiDuTieBa.list) | 998 B |
| [Clubhouse](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Clubhouse/Clubhouse.list) | 327 B |
| [ClubhouseIP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ClubhouseIP/ClubhouseIP.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ClubhouseIP/ClubhouseIP_Resolve.list)</sub> | 3.3 KB |
| [Discord](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Discord/Discord.list) | 1.1 KB |
| [DouBan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DouBan/DouBan.list) | 231 B |
| [Facebook](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Facebook/Facebook.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Facebook/Facebook_Resolve.list)</sub> | 17.0 KB |
| [Instagram](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Instagram/Instagram.list) | 287 B |
| [KakaoTalk](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KakaoTalk/KakaoTalk.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KakaoTalk/KakaoTalk_Resolve.list)</sub> | 617 B |
| [Line](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Line/Line.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Line/Line_Resolve.list)</sub> | 938 B |
| [LinkedIn](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LinkedIn/LinkedIn.list) | 509 B |
| [Patreon](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Patreon/Patreon.list) | 312 B |
| [Pinterest](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Pinterest/Pinterest.list) | 794 B |
| [Reddit](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Reddit/Reddit.list) | 426 B |
| [Slack](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Slack/Slack.list) | 468 B |
| [Teams](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Teams/Teams.list) | 301 B |
| [Telegram](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Telegram/Telegram.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Telegram/Telegram_Resolve.list)</sub> | 1.6 KB |
| [TelegramNL](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TelegramNL/TelegramNL.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TelegramNL/TelegramNL_Resolve.list)</sub> | 346 B |
| [TelegramSG](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TelegramSG/TelegramSG.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TelegramSG/TelegramSG_Resolve.list)</sub> | 274 B |
| [TelegramUS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TelegramUS/TelegramUS.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TelegramUS/TelegramUS_Resolve.list)</sub> | 240 B |
| [Threads](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Threads/Threads.list) | 182 B |
| [Tumblr](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tumblr/Tumblr.list) | 227 B |
| [Twitter](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Twitter/Twitter.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Twitter/Twitter_Resolve.list)</sub> | 1.1 KB |
| [WeChat](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WeChat/WeChat.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WeChat/WeChat_Resolve.list)</sub> | 9.9 KB |
| [Weibo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Weibo/Weibo.list) | 269 B |
| [Whatsapp](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Whatsapp/Whatsapp.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Whatsapp/Whatsapp_Resolve.list)</sub> | 752 B |
| [XiaoHongShu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XiaoHongShu/XiaoHongShu.list) | 272 B |
| [Zhihu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Zhihu/Zhihu.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Zhihu/Zhihu_Resolve.list)</sub> | 438 B |
| [ZhihuAds](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhihuAds/ZhihuAds.list) <sub>[MITM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhihuAds/ZhihuAds_MITM.sgmodule) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhihuAds/ZhihuAds_Resolve.list)</sub> | 1.2 KB |

### 📰 新闻与阅读

| 名称 | 大小 |
| --- | ---: |
| [36kr](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/36kr/36kr.list) | 257 B |
| [9News](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/9News/9News.list) | 572 B |
| [9to5](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/9to5/9to5.list) | 350 B |
| [AFP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AFP/AFP.list) | 201 B |
| [ALJazeera](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ALJazeera/ALJazeera.list) | 368 B |
| [AOL](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AOL/AOL.list) | 245 B |
| [AppleDaily](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleDaily/AppleDaily.list) | 1.1 KB |
| [AppleNews](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleNews/AppleNews.list) | 217 B |
| [BBC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BBC/BBC.list) | 1.1 KB |
| [Bloomberg](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Bloomberg/Bloomberg.list) | 816 B |
| [CSDN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CSDN/CSDN.list) | 756 B |
| [GitBook](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GitBook/GitBook.list) | 241 B |
| [ifanr](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ifanr/ifanr.list) | 1.1 KB |
| [JianShu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JianShu/JianShu.list) | 291 B |
| [JueJin](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JueJin/JueJin.list) | 576 B |
| [NYTimes](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NYTimes/NYTimes.list) | 628 B |
| [RTHK](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/RTHK/RTHK.list) | 625 B |
| [ThomsonReuters](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ThomsonReuters/ThomsonReuters.list) | 1.1 KB |

### 🛒 购物与生活

| 名称 | 大小 |
| --- | ---: |
| [12306](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/12306/12306.list) | 543 B |
| [51Job](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/51Job/51Job.list) | 687 B |
| [58TongCheng](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/58TongCheng/58TongCheng.list) | 1.7 KB |
| [Adidas](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Adidas/Adidas.list) | 632 B |
| [AliPay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AliPay/AliPay.list) | 749 B |
| [Amazon](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Amazon/Amazon.list) <sub>[MITM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Amazon/Amazon_MITM.sgmodule) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Amazon/Amazon_Resolve.list)</sub> | 6.4 KB |
| [AmazonIP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AmazonIP/AmazonIP.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AmazonIP/AmazonIP_Resolve.list)</sub> | 51.0 KB |
| [AmazonTrust](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AmazonTrust/AmazonTrust.list) | 238 B |
| [Bestbuy](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Bestbuy/Bestbuy.list) | 2.7 KB |
| [DiDi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DiDi/DiDi.list) | 863 B |
| [eBay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/eBay/eBay.list) | 1.2 KB |
| [Eleme](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Eleme/Eleme.list) | 500 B |
| [GaoDe](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GaoDe/GaoDe.list) | 373 B |
| [IKEA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IKEA/IKEA.list) | 2.4 KB |
| [McDonalds](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/McDonalds/McDonalds.list) | 935 B |
| [MeiTuan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MeiTuan/MeiTuan.list) | 334 B |
| [Nike](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Nike/Nike.list) | 452 B |
| [PayPal](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PayPal/PayPal.list) | 7.7 KB |
| [Pinduoduo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Pinduoduo/Pinduoduo.list) | 239 B |
| [Shopify](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Shopify/Shopify.list) | 380 B |
| [Starbucks](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Starbucks/Starbucks.list) | 1.1 KB |
| [Stripe](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Stripe/Stripe.list) | 178 B |
| [SuNing](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SuNing/SuNing.list) | 1017 B |
| [VipShop](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/VipShop/VipShop.list) | 261 B |
| [XianYu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XianYu/XianYu.list) | 562 B |
| [XieCheng](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XieCheng/XieCheng.list) | 904 B |
| [ZhuanZhuan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhuanZhuan/ZhuanZhuan.list) | 275 B |

### 🎮 游戏

| 名称 | 大小 |
| --- | ---: |
| [2KGames](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/2KGames/2KGames.list) | 264 B |
| [3dm](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/3dm/3dm.list) | 178 B |
| [4399](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/4399/4399.list) | 479 B |
| [Accuweather](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Accuweather/Accuweather.list) | 190 B |
| [AdobeActivation](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdobeActivation/AdobeActivation.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AdobeActivation/AdobeActivation_Resolve.list)</sub> | 3.8 KB |
| [Battle](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Battle/Battle.list) | 415 B |
| [Beats](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Beats/Beats.list) | 24.7 KB |
| [Blizzard](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Blizzard/Blizzard.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Blizzard/Blizzard_Resolve.list)</sub> | 2.2 KB |
| [DigitalOcean](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DigitalOcean/DigitalOcean.list) | 278 B |
| [EA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EA/EA.list) | 5.2 KB |
| [EastMoney](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EastMoney/EastMoney.list) | 1.0 KB |
| [Epic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Epic/Epic.list) | 588 B |
| [Game](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Game/Game.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Game/Game_Resolve.list)</sub> | 19.3 KB |
| [Garena](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Garena/Garena.list) | 592 B |
| [Gog](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Gog/Gog.list) | 272 B |
| [GoogleEarth](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GoogleEarth/GoogleEarth.list) | 677 B |
| [GoogleSearch](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GoogleSearch/GoogleSearch.list) | 189 B |
| [Hearthstone](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hearthstone/Hearthstone.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hearthstone/Hearthstone_Resolve.list)</sub> | 300 B |
| [Hijacking](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hijacking/Hijacking.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hijacking/Hijacking_Resolve.list)</sub> | 6.6 KB |
| [HoYoverse](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HoYoverse/HoYoverse.list) | 478 B |
| [KingSmith](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KingSmith/KingSmith.list) | 273 B |
| [Kingsoft](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Kingsoft/Kingsoft.list) | 6.7 KB |
| [LondonReal](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LondonReal/LondonReal.list) | 220 B |
| [NetEase](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NetEase/NetEase.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NetEase/NetEase_Resolve.list)</sub> | 4.2 KB |
| [Nintendo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Nintendo/Nintendo.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Nintendo/Nintendo_Resolve.list)</sub> | 4.0 KB |
| [Origin](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Origin/Origin.list) | 370 B |
| [PlayStation](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PlayStation/PlayStation.list) | 300 B |
| [Reabble](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Reabble/Reabble.list) | 207 B |
| [Riot](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Riot/Riot.list) | 1.8 KB |
| [Rockstar](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Rockstar/Rockstar.list) | 375 B |
| [Steam](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Steam/Steam.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Steam/Steam_Resolve.list)</sub> | 2.5 KB |
| [Supercell](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Supercell/Supercell.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Supercell/Supercell_Resolve.list)</sub> | 1015 B |
| [Teambition](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Teambition/Teambition.list) | 424 B |
| [TeamViewer](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TeamViewer/TeamViewer.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TeamViewer/TeamViewer_Resolve.list)</sub> | 466 B |
| [Ubisoft](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Ubisoft/Ubisoft.list) | 186 B |
| [Wteam](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Wteam/Wteam.list) | 182 B |
| [Xbox](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Xbox/Xbox.list) | 1.3 KB |
| [zhanqi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/zhanqi/zhanqi.list) | 179 B |

### 🧰 工具与系统

| 名称 | 大小 |
| --- | ---: |
| [360](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/360/360.list) | 6.6 KB |
| [Acer](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Acer/Acer.list) | 286 B |
| [Adobe](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Adobe/Adobe.list) | 4.1 KB |
| [Alibaba](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Alibaba/Alibaba.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Alibaba/Alibaba_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Alibaba/Alibaba_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Alibaba/Alibaba_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Alibaba/Alibaba_Resolve.list)</sub> | 2.1 KB |
| [AMD](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AMD/AMD.list) | 254 B |
| [Anthropic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Anthropic/Anthropic.list) | 263 B |
| [Apple](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Apple/Apple.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Apple/Apple_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Apple/Apple_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Apple/Apple_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Apple/Apple_Resolve.list)</sub> | 1.8 KB |
| [AppleDev](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleDev/AppleDev.list) | 1.5 KB |
| [AppleFirmware](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleFirmware/AppleFirmware.list) | 5.3 KB |
| [AppleHardware](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleHardware/AppleHardware.list) | 6.4 KB |
| [AppleID](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleID/AppleID.list) | 247 B |
| [AppleMail](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleMail/AppleMail.list) | 217 B |
| [AppleMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppleMedia/AppleMedia.list) | 1.7 KB |
| [Baidu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Baidu/Baidu.list) | 6.8 KB |
| [Bing](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Bing/Bing.list) | 415 B |
| [ByteDance](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ByteDance/ByteDance.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ByteDance/ByteDance_Resolve.list)</sub> | 10.6 KB |
| [Camera360](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Camera360/Camera360.list) | 367 B |
| [Chromecast](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Chromecast/Chromecast.list) | 185 B |
| [Claude](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Claude/Claude.list) | 244 B |
| [Cloudflare](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Cloudflare/Cloudflare.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Cloudflare/Cloudflare_Resolve.list)</sub> | 2.2 KB |
| [Dell](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dell/Dell.list) | 3.5 KB |
| [Docker](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Docker/Docker.list) | 385 B |
| [Dropbox](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dropbox/Dropbox.list) | 699 B |
| [Duckduckgo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Duckduckgo/Duckduckgo.list) | 1.3 KB |
| [GitHub](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GitHub/GitHub.list) | 1.1 KB |
| [GitLab](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GitLab/GitLab.list) | 350 B |
| [Google](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Google/Google.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Google/Google_Resolve.list)</sub> | 19.5 KB |
| [GoogleDrive](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GoogleDrive/GoogleDrive.list) | 490 B |
| [GoogleFCM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GoogleFCM/GoogleFCM.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GoogleFCM/GoogleFCM_Resolve.list)</sub> | 1.6 KB |
| [GoogleVoice](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GoogleVoice/GoogleVoice.list) | 178 B |
| [HP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HP/HP.list) | 272 B |
| [Hpplay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hpplay/Hpplay.list) | 295 B |
| [Huawei](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Huawei/Huawei.list) | 4.5 KB |
| [iCloud](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iCloud/iCloud.list) | 1.8 KB |
| [iCloudPrivateRelay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iCloudPrivateRelay/iCloudPrivateRelay.list) | 356 B |
| [Intel](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Intel/Intel.list) | 7.0 KB |
| [Jetbrains](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Jetbrains/Jetbrains.list) | 546 B |
| [KuaiShou](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KuaiShou/KuaiShou.list) | 18.9 KB |
| [LastPass](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LastPass/LastPass.list) | 261 B |
| [Lenovo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Lenovo/Lenovo.list) | 1003 B |
| [LG](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LG/LG.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LG/LG_Resolve.list)</sub> | 1.3 KB |
| [Logitech](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Logitech/Logitech.list) | 409 B |
| [Microsoft](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Microsoft/Microsoft.list) | 20.1 KB |
| [MicrosoftEdge](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MicrosoftEdge/MicrosoftEdge.list) | 280 B |
| [Mozilla](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Mozilla/Mozilla.list) | 792 B |
| [Notion](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Notion/Notion.list) | 341 B |
| [Npmjs](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Npmjs/Npmjs.list) | 230 B |
| [Nvidia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Nvidia/Nvidia.list) | 1.8 KB |
| [OneDrive](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OneDrive/OneDrive.list) | 735 B |
| [OpenAI](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OpenAI/OpenAI.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OpenAI/OpenAI_Resolve.list)</sub> | 1.3 KB |
| [Opera](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Opera/Opera.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Opera/Opera_Resolve.list)</sub> | 860 B |
| [Oracle](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Oracle/Oracle.list) | 902 B |
| [Samsung](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Samsung/Samsung.list) | 554 B |
| [Sina](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Sina/Sina.list) | 2.9 KB |
| [Sohu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Sohu/Sohu.list) | 1.4 KB |
| [Sony](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Sony/Sony.list) | 3.2 KB |
| [Speedtest](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Speedtest/Speedtest.list) | 446 B |
| [Synology](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Synology/Synology.list) | 698 B |
| [Tencent](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tencent/Tencent.list) <sub>[All](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tencent/Tencent_All.list) · [All_No_Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tencent/Tencent_All_No_Resolve.list) · [Domain](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tencent/Tencent_Domain.list) · [Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tencent/Tencent_Resolve.list)</sub> | 1.0 KB |
| [TestFlight](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TestFlight/TestFlight.list) | 248 B |
| [Wikipedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Wikipedia/Wikipedia.list) | 499 B |
| [XiaoMi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XiaoMi/XiaoMi.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XiaoMi/XiaoMi_Resolve.list)</sub> | 4.6 KB |

### 📦 其他

| 名称 | 大小 |
| --- | ---: |
| [115](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/115/115.list) | 421 B |
| [1337x](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/1337x/1337x.list) | 392 B |
| [17173](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/17173/17173.list) | 1.6 KB |
| [178](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/178/178.list) | 689 B |
| [17zuoye](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/17zuoye/17zuoye.list) | 1.0 KB |
| [3Type](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/3Type/3Type.list) | 177 B |
| [4chan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/4chan/4chan.list) | 228 B |
| [4Paradigm](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/4Paradigm/4Paradigm.list) | 186 B |
| [51nod](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/51nod/51nod.list) | 178 B |
| [56](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/56/56.list) | 402 B |
| [6JianFang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/6JianFang/6JianFang.list) | 643 B |
| [6park](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/6park/6park.list) | 258 B |
| [8btc](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/8btc/8btc.list) | 282 B |
| [ABC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ABC/ABC.list) | 311 B |
| [Acplay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Acplay/Acplay.list) | 209 B |
| [Actalis](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Actalis/Actalis.list) | 207 B |
| [Addthis](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Addthis/Addthis.list) | 241 B |
| [AddToAny](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AddToAny/AddToAny.list) | 184 B |
| [Aerogard](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Aerogard/Aerogard.list) | 246 B |
| [Afdian](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Afdian/Afdian.list) | 208 B |
| [Agora](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Agora/Agora.list) | 228 B |
| [AiQiCha](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AiQiCha/AiQiCha.list) | 188 B |
| [AirWick](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AirWick/AirWick.list) | 1.2 KB |
| [aiXcoder](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/aiXcoder/aiXcoder.list) | 210 B |
| [Akamai](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Akamai/Akamai.list) | 320 B |
| [Ali213](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Ali213/Ali213.list) | 180 B |
| [All4](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/All4/All4.list) | 240 B |
| [Americasvoice](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Americasvoice/Americasvoice.list) | 195 B |
| [AMP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AMP/AMP.list) | 298 B |
| [Anaconda](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Anaconda/Anaconda.list) | 263 B |
| [AnandTech](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AnandTech/AnandTech.list) | 186 B |
| [Android](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Android/Android.list) | 176 B |
| [Anime](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Anime/Anime.list) | 497 B |
| [Anjuke](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Anjuke/Anjuke.list) | 339 B |
| [Anonv](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Anonv/Anonv.list) | 204 B |
| [AnTianKeJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AnTianKeJi/AnTianKeJi.list) | 451 B |
| [Antutu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Antutu/Antutu.list) | 180 B |
| [Apifox](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Apifox/Apifox.list) | 204 B |
| [APKCombo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/APKCombo/APKCombo.list) | 184 B |
| [Apkpure](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Apkpure/Apkpure.list) | 259 B |
| [AppLovin](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppLovin/AppLovin.list) | 209 B |
| [AppStore](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AppStore/AppStore.list) | 196 B |
| [Arphic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Arphic/Arphic.list) | 265 B |
| [Asahi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Asahi/Asahi.list) | 361 B |
| [AsianMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AsianMedia/AsianMedia.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/AsianMedia/AsianMedia_Resolve.list)</sub> | 1.1 KB |
| [Atlassian](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Atlassian/Atlassian.list) | 295 B |
| [Atomdata](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Atomdata/Atomdata.list) | 243 B |
| [BaiFenDian](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BaiFenDian/BaiFenDian.list) | 434 B |
| [BaiShanYunKeJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BaiShanYunKeJi/BaiShanYunKeJi.list) | 1.7 KB |
| [BaoFengYingYin](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BaoFengYingYin/BaoFengYingYin.list) | 371 B |
| [BardAI](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BardAI/BardAI.list) | 508 B |
| [BeStore](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BeStore/BeStore.list) | 231 B |
| [BianFeng](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BianFeng/BianFeng.list) | 2.9 KB |
| [Binance](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Binance/Binance.list) | 482 B |
| [Blued](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Blued/Blued.list) | 1.0 KB |
| [BMW](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BMW/BMW.list) | 20.9 KB |
| [BOC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BOC/BOC.list) | 766 B |
| [BOCOM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BOCOM/BOCOM.list) | 324 B |
| [Bootcss](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Bootcss/Bootcss.list) | 237 B |
| [BoXun](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BoXun/BoXun.list) | 207 B |
| [BrightCove](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BrightCove/BrightCove.list) | 582 B |
| [BritboxUK](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/BritboxUK/BritboxUK.list) | 397 B |
| [Buypass](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Buypass/Buypass.list) | 285 B |
| [CaiNiao](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CaiNiao/CaiNiao.list) | 409 B |
| [CaiXinChuanMei](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CaiXinChuanMei/CaiXinChuanMei.list) | 843 B |
| [Cake](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Cake/Cake.list) | 378 B |
| [Canon](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Canon/Canon.list) | 1.9 KB |
| [CAS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CAS/CAS.list) | 1.3 KB |
| [CBS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CBS/CBS.list) | 1.2 KB |
| [CCB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CCB/CCB.list) | 638 B |
| [CEB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CEB/CEB.list) | 558 B |
| [CGB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CGB/CGB.list) | 257 B |
| [ChengTongWangPan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChengTongWangPan/ChengTongWangPan.list) | 262 B |
| [CHT](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CHT/CHT.list) | 329 B |
| [ChuangKeTie](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChuangKeTie/ChuangKeTie.list) | 285 B |
| [ChunYou](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ChunYou/ChunYou.list) | 1.2 KB |
| [CIBN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CIBN/CIBN.list) | 2.1 KB |
| [Cisco](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Cisco/Cisco.list) | 3.5 KB |
| [Civitai](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Civitai/Civitai.list) | 182 B |
| [CKJR](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CKJR/CKJR.list) | 488 B |
| [Classic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Classic/Classic.list) | 247 B |
| [CMB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CMB/CMB.list) | 1.1 KB |
| [Collabora](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Collabora/Collabora.list) | 278 B |
| [Comodo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Comodo/Comodo.list) | 291 B |
| [Contentful](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Contentful/Contentful.list) | 216 B |
| [Coolapk](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Coolapk/Coolapk.list) | 246 B |
| [Copilot](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Copilot/Copilot.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Copilot/Copilot_Resolve.list)</sub> | 1.8 KB |
| [Crypto](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Crypto/Crypto.list) | 5.5 KB |
| [Cryptocurrency](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Cryptocurrency/Cryptocurrency.list) | 1.2 KB |
| [CWSeed](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CWSeed/CWSeed.list) | 414 B |
| [CyberTrust](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/CyberTrust/CyberTrust.list) | 221 B |
| [Dailymail](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dailymail/Dailymail.list) | 650 B |
| [DaMai](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DaMai/DaMai.list) | 436 B |
| [Dandanplay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dandanplay/Dandanplay.list) | 244 B |
| [DanDanZan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DanDanZan/DanDanZan.list) | 346 B |
| [DangDang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DangDang/DangDang.list) | 207 B |
| [Dedao](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dedao/Dedao.list) | 351 B |
| [Deepin](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Deepin/Deepin.list) | 335 B |
| [Developer](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Developer/Developer.list) | 2.3 KB |
| [DiabloIII](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DiabloIII/DiabloIII.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DiabloIII/DiabloIII_Resolve.list)</sub> | 405 B |
| [DianCeWangKe](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DianCeWangKe/DianCeWangKe.list) | 352 B |
| [DigiCert](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DigiCert/DigiCert.list) | 561 B |
| [DiLianWangLuo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DiLianWangLuo/DiLianWangLuo.list) | 513 B |
| [DingTalk](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DingTalk/DingTalk.list) | 450 B |
| [DingXiangYuan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DingXiangYuan/DingXiangYuan.list) | 549 B |
| [DiscoveryPlus](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DiscoveryPlus/DiscoveryPlus.list) | 757 B |
| [DiSiFanShi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DiSiFanShi/DiSiFanShi.list) | 274 B |
| [Disqus](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Disqus/Disqus.list) | 240 B |
| [DMM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DMM/DMM.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DMM/DMM_Resolve.list)</sub> | 734 B |
| [DNS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DNS/DNS.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DNS/DNS_Resolve.list)</sub> | 3.3 KB |
| [Domob](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Domob/Domob.list) | 813 B |
| [Dood](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dood/Dood.list) | 226 B |
| [Download](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Download/Download.list) | 771 B |
| [DtDNS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DtDNS/DtDNS.list) | 582 B |
| [Dubox](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dubox/Dubox.list) | 205 B |
| [Duolingo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Duolingo/Duolingo.list) | 210 B |
| [DuoWan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DuoWan/DuoWan.list) | 880 B |
| [DynDNS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/DynDNS/DynDNS.list) | 368 B |
| [Dynu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Dynu/Dynu.list) | 226 B |
| [EHGallery](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EHGallery/EHGallery.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/EHGallery/EHGallery_Resolve.list)</sub> | 366 B |
| [Electron](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Electron/Electron.list) | 186 B |
| [Embl](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Embl/Embl.list) | 325 B |
| [Emojipedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Emojipedia/Emojipedia.list) | 255 B |
| [Entrust](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Entrust/Entrust.list) | 353 B |
| [FanFou](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FanFou/FanFou.list) | 250 B |
| [FangZhengDianZi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FangZhengDianZi/FangZhengDianZi.list) | 701 B |
| [Faronics](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Faronics/Faronics.list) | 692 B |
| [FeiZhu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FeiZhu/FeiZhu.list) | 655 B |
| [FengHuangWang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FengHuangWang/FengHuangWang.list) | 415 B |
| [FengXiaWangLuo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FengXiaWangLuo/FengXiaWangLuo.list) | 358 B |
| [Figma](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Figma/Figma.list) | 178 B |
| [Fiio](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Fiio/Fiio.list) | 247 B |
| [FindMy](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FindMy/FindMy.list) | 231 B |
| [FitnessPlus](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FitnessPlus/FitnessPlus.list) | 219 B |
| [FlipBoard](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FlipBoard/FlipBoard.list) | 213 B |
| [Flurry](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Flurry/Flurry.list) | 185 B |
| [Fox](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Fox/Fox.list) | 7.7 KB |
| [FOXNOW](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FOXNOW/FOXNOW.list) | 265 B |
| [FOXPlus](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FOXPlus/FOXPlus.list) | 418 B |
| [FreeCodeCamp](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/FreeCodeCamp/FreeCodeCamp.list) | 192 B |
| [friDay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/friDay/friDay.list) | 204 B |
| [Funshion](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Funshion/Funshion.list) | 421 B |
| [Geely](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Geely/Geely.list) | 1.6 KB |
| [Gemini](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Gemini/Gemini.list) | 605 B |
| [Gettyimages](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Gettyimages/Gettyimages.list) | 909 B |
| [Gigabyte](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Gigabyte/Gigabyte.list) | 385 B |
| [Gitee](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Gitee/Gitee.list) | 201 B |
| [Gucci](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Gucci/Gucci.list) | 324 B |
| [GuiGuDongLi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/GuiGuDongLi/GuiGuDongLi.list) | 445 B |
| [HaiNanHangKong](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HaiNanHangKong/HaiNanHangKong.list) | 338 B |
| [HanYi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HanYi/HanYi.list) | 456 B |
| [HashiCorp](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HashiCorp/HashiCorp.list) | 380 B |
| [Haveibeenpwned](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Haveibeenpwned/Haveibeenpwned.list) | 229 B |
| [HeMa](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HeMa/HeMa.list) | 468 B |
| [HeroesoftheStorm](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HeroesoftheStorm/HeroesoftheStorm.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HeroesoftheStorm/HeroesoftheStorm_Resolve.list)</sub> | 483 B |
| [Heroku](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Heroku/Heroku.list) | 479 B |
| [Himalaya](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Himalaya/Himalaya.list) | 653 B |
| [HKBN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HKBN/HKBN.list) | 306 B |
| [HKedcity](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HKedcity/HKedcity.list) | 240 B |
| [Hkgolden](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hkgolden/Hkgolden.list) | 213 B |
| [HuanJu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/HuanJu/HuanJu.list) | 701 B |
| [Huffpost](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Huffpost/Huffpost.list) | 748 B |
| [Hupu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Hupu/Hupu.list) | 468 B |
| [IBM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IBM/IBM.list) | 446 B |
| [ICBC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ICBC/ICBC.list) | 1.7 KB |
| [Identrust](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Identrust/Identrust.list) | 244 B |
| [iFlytek](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iFlytek/iFlytek.list) | 4.2 KB |
| [IMDB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/IMDB/IMDB.list) | 259 B |
| [Imgur](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Imgur/Imgur.list) | 205 B |
| [Intercom](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Intercom/Intercom.list) | 273 B |
| [iTalkBB](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/iTalkBB/iTalkBB.list) | 292 B |
| [Japonx](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Japonx/Japonx.list) | 423 B |
| [Jfrog](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Jfrog/Jfrog.list) | 228 B |
| [JianGuoYun](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JianGuoYun/JianGuoYun.list) | 299 B |
| [JiGuangTuiSong](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JiGuangTuiSong/JiGuangTuiSong.list) | 595 B |
| [JingDong](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JingDong/JingDong.list) | 7.1 KB |
| [JinJiangWenXue](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/JinJiangWenXue/JinJiangWenXue.list) | 382 B |
| [Jquery](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Jquery/Jquery.list) | 238 B |
| [Jsdelivr](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Jsdelivr/Jsdelivr.list) | 233 B |
| [Jwplayer](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Jwplayer/Jwplayer.list) | 288 B |
| [Keep](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Keep/Keep.list) | 285 B |
| [KouDaiShiShang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KouDaiShiShang/KouDaiShiShang.list) | 734 B |
| [Ku6](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Ku6/Ku6.list) | 424 B |
| [KuaiDi100](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KuaiDi100/KuaiDi100.list) | 313 B |
| [KuangShi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KuangShi/KuangShi.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/KuangShi/KuangShi_Resolve.list)</sub> | 911 B |
| [LeJu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LeJu/LeJu.list) | 662 B |
| [LianMeng](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LianMeng/LianMeng.list) | 498 B |
| [Limelight](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Limelight/Limelight.list) | 366 B |
| [Linguee](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Linguee/Linguee.list) | 206 B |
| [Linux](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Linux/Linux.list) | 178 B |
| [LivePerson](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LivePerson/LivePerson.list) | 245 B |
| [LuDaShi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LuDaShi/LuDaShi.list) | 629 B |
| [LvMiLianChuang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/LvMiLianChuang/LvMiLianChuang.list) | 326 B |
| [Mail](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Mail/Mail.list) | 498 B |
| [Mailru](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Mailru/Mailru.list) | 226 B |
| [Majsoul](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Majsoul/Majsoul.list) | 578 B |
| [Manorama](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Manorama/Manorama.list) | 512 B |
| [Maocloud](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Maocloud/Maocloud.list) | 241 B |
| [Marketing](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Marketing/Marketing.list) | 1.8 KB |
| [MEGA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MEGA/MEGA.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MEGA/MEGA_Resolve.list)</sub> | 661 B |
| [MeiTu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MeiTu/MeiTu.list) | 259 B |
| [MeiZu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MeiZu/MeiZu.list) | 528 B |
| [MeWatch](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MeWatch/MeWatch.list) | 181 B |
| [MingLueZhaoHui](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MingLueZhaoHui/MingLueZhaoHui.list) | 632 B |
| [MiWu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MiWu/MiWu.list) | 224 B |
| [Mogujie](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Mogujie/Mogujie.list) | 421 B |
| [Mojitianqi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Mojitianqi/Mojitianqi.list) | 339 B |
| [MOMOShop](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MOMOShop/MOMOShop.list) | 266 B |
| [MOOV](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/MOOV/MOOV.list) | 201 B |
| [Movefree](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Movefree/Movefree.list) | 380 B |
| [My5](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/My5/My5.list) | 281 B |
| [NaSDDNS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NaSDDNS/NaSDDNS.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NaSDDNS/NaSDDNS_Resolve.list)</sub> | 1.5 KB |
| [Naver](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Naver/Naver.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Naver/Naver_Resolve.list)</sub> | 2.1 KB |
| [NBC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NBC/NBC.list) | 773 B |
| [NGA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NGA/NGA.list) | 236 B |
| [NGAA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NGAA/NGAA.list) | 913 B |
| [Nikkei](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Nikkei/Nikkei.list) | 231 B |
| [NowE](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NowE/NowE.list) | 205 B |
| [NTPService](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NTPService/NTPService.list) | 2.7 KB |
| [NYPost](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/NYPost/NYPost.list) | 239 B |
| [OKX](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OKX/OKX.list) | 222 B |
| [Olevod](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Olevod/Olevod.list) | 297 B |
| [OnePlus](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OnePlus/OnePlus.list) | 345 B |
| [OP](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OP/OP.list) | 211 B |
| [OPPO](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OPPO/OPPO.list) | 1.6 KB |
| [Oreilly](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Oreilly/Oreilly.list) | 316 B |
| [OuPeng](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/OuPeng/OuPeng.list) | 389 B |
| [Overcast](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Overcast/Overcast.list) | 220 B |
| [Overwatch](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Overwatch/Overwatch.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Overwatch/Overwatch_Resolve.list)</sub> | 405 B |
| [PBS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PBS/PBS.list) | 206 B |
| [PCCW](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PCCW/PCCW.list) | 845 B |
| [PChome](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PChome/PChome.list) | 302 B |
| [PChomeTW](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PChomeTW/PChomeTW.list) | 304 B |
| [Picacg](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Picacg/Picacg.list) | 420 B |
| [Picsee](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Picsee/Picsee.list) | 291 B |
| [PikPak](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PikPak/PikPak.list) | 418 B |
| [PingAn](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PingAn/PingAn.list) | 894 B |
| [Pixiv](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Pixiv/Pixiv.list) | 346 B |
| [Pixnet](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Pixnet/Pixnet.list) | 387 B |
| [PotatoChat](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PotatoChat/PotatoChat.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PotatoChat/PotatoChat_Resolve.list)</sub> | 256 B |
| [PrivateTracker](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PrivateTracker/PrivateTracker.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PrivateTracker/PrivateTracker_Resolve.list)</sub> | 6.7 KB |
| [Protonmail](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Protonmail/Protonmail.list) | 291 B |
| [PSBC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/PSBC/PSBC.list) | 228 B |
| [Pubmatic](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Pubmatic/Pubmatic.list) | 188 B |
| [Purikonejp](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Purikonejp/Purikonejp.list) | 288 B |
| [Python](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Python/Python.list) | 302 B |
| [QingCloud](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/QingCloud/QingCloud.list) | 500 B |
| [QiNiuYun](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/QiNiuYun/QiNiuYun.list) | 1.5 KB |
| [Qobuz](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Qobuz/Qobuz.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Qobuz/Qobuz_Resolve.list)</sub> | 973 B |
| [Qualcomm](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Qualcomm/Qualcomm.list) | 1.5 KB |
| [QuickConnect](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/QuickConnect/QuickConnect.list) | 352 B |
| [Qyyjt](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Qyyjt/Qyyjt.list) | 177 B |
| [Rakuten](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Rakuten/Rakuten.list) | 621 B |
| [Rarbg](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Rarbg/Rarbg.list) | 770 B |
| [Razer](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Razer/Razer.list) | 206 B |
| [RuanMei](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/RuanMei/RuanMei.list) | 729 B |
| [Salesforce](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Salesforce/Salesforce.list) | 531 B |
| [Scaleflex](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Scaleflex/Scaleflex.list) | 240 B |
| [Scholar](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Scholar/Scholar.list) | 6.5 KB |
| [Sectigo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Sectigo/Sectigo.list) | 363 B |
| [SFExpress](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SFExpress/SFExpress.list) | 686 B |
| [ShangHaiJuXiao](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ShangHaiJuXiao/ShangHaiJuXiao.list) | 291 B |
| [Shanling](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Shanling/Shanling.list) | 212 B |
| [Sharethis](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Sharethis/Sharethis.list) | 186 B |
| [ShenMa](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ShenMa/ShenMa.list) | 506 B |
| [ShiJiChaoXing](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ShiJiChaoXing/ShiJiChaoXing.list) | 1.0 KB |
| [ShiNongZhiKe](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ShiNongZhiKe/ShiNongZhiKe.list) | 247 B |
| [Shopee](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Shopee/Shopee.list) | 691 B |
| [Siri](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Siri/Siri.list) | 171 B |
| [SkyGO](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SkyGO/SkyGO.list) | 665 B |
| [SlideShare](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SlideShare/SlideShare.list) | 249 B |
| [Sling](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Sling/Sling.list) | 299 B |
| [SmarTone](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SmarTone/SmarTone.list) | 640 B |
| [SMG](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SMG/SMG.list) | 244 B |
| [SMZDM](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SMZDM/SMZDM.list) | 395 B |
| [Snap](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Snap/Snap.list) | 306 B |
| [SouFang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SouFang/SouFang.list) | 425 B |
| [SourceForge](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SourceForge/SourceForge.list) | 264 B |
| [Spark](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Spark/Spark.list) | 298 B |
| [Stackexchange](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Stackexchange/Stackexchange.list) | 783 B |
| [StarCraftII](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/StarCraftII/StarCraftII.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/StarCraftII/StarCraftII_Resolve.list)</sub> | 443 B |
| [STUN](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/STUN/STUN.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/STUN/STUN_Resolve.list)</sub> | 9.3 KB |
| [SublimeText](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SublimeText/SublimeText.list) | 281 B |
| [SuiShiChuanMei](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SuiShiChuanMei/SuiShiChuanMei.list) | 534 B |
| [SystemOTA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/SystemOTA/SystemOTA.list) | 2.9 KB |
| [TaiKang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TaiKang/TaiKang.list) | 1.2 KB |
| [TaiWanGood](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TaiWanGood/TaiWanGood.list) | 265 B |
| [TapTap](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TapTap/TapTap.list) | 200 B |
| [TCL](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TCL/TCL.list) | 341 B |
| [TeraBox](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TeraBox/TeraBox.list) | 211 B |
| [Tesla](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tesla/Tesla.list) | 505 B |
| [TianTianKanKan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TianTianKanKan/TianTianKanKan.list) | 271 B |
| [TianWeiChengXin](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TianWeiChengXin/TianWeiChengXin.list) | 766 B |
| [TianYaForum](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TianYaForum/TianYaForum.list) | 507 B |
| [TigerFintech](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TigerFintech/TigerFintech.list) | 691 B |
| [Tmdb](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Tmdb/Tmdb.list) | 205 B |
| [TongCheng](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TongCheng/TongCheng.list) | 351 B |
| [TrustWave](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TrustWave/TrustWave.list) | 186 B |
| [TruthSocial](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/TruthSocial/TruthSocial.list) | 218 B |
| [U17](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/U17/U17.list) | 220 B |
| [UBI](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/UBI/UBI.list) | 334 B |
| [Ubuntu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Ubuntu/Ubuntu.list) | 1.6 KB |
| [UC](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/UC/UC.list) | 1.1 KB |
| [UCloud](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/UCloud/UCloud.list) | 1.1 KB |
| [Udacity](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Udacity/Udacity.list) | 182 B |
| [UKMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/UKMedia/UKMedia.list) | 1.1 KB |
| [UnionPay](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/UnionPay/UnionPay.list) | 616 B |
| [Unity](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Unity/Unity.list) | 402 B |
| [UPYun](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/UPYun/UPYun.list) | 563 B |
| [USMedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/USMedia/USMedia.list) | 3.0 KB |
| [Vancl](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Vancl/Vancl.list) | 229 B |
| [Vercel](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Vercel/Vercel.list) | 875 B |
| [Verisign](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Verisign/Verisign.list) | 1.0 KB |
| [Verizon](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Verizon/Verizon.list) | 4.7 KB |
| [VikACG](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/VikACG/VikACG.list) | 204 B |
| [Viki](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Viki/Viki.list) | 401 B |
| [VISA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/VISA/VISA.list) | 2.6 KB |
| [Vivo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Vivo/Vivo.list) | 506 B |
| [VK](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/VK/VK.list) | 317 B |
| [VOA](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/VOA/VOA.list) | 1.6 KB |
| [Voxmedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Voxmedia/Voxmedia.list) | 582 B |
| [W3schools](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/W3schools/W3schools.list) | 186 B |
| [Wanfang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Wanfang/Wanfang.list) | 210 B |
| [WangSuKeJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WangSuKeJi/WangSuKeJi.list) | 5.0 KB |
| [WangXinKeJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WangXinKeJi/WangXinKeJi.list) | 875 B |
| [WanKaHuanJu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WanKaHuanJu/WanKaHuanJu.list) | 960 B |
| [WanMeiShiJie](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WanMeiShiJie/WanMeiShiJie.list) | 470 B |
| [WeiZhiYunDong](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WeiZhiYunDong/WeiZhiYunDong.list) | 274 B |
| [WenJuanXing](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WenJuanXing/WenJuanXing.list) | 250 B |
| [Westerndigital](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Westerndigital/Westerndigital.list) | 773 B |
| [WeType](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WeType/WeType.list) | 176 B |
| [WiFiMaster](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WiFiMaster/WiFiMaster.list) | 1.8 KB |
| [Wikimedia](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Wikimedia/Wikimedia.list) | 732 B |
| [WildRift](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WildRift/WildRift.list) | 233 B |
| [WIX](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WIX/WIX.list) | 390 B |
| [WoLai](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/WoLai/WoLai.list) | 274 B |
| [Wordpress](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Wordpress/Wordpress.list) | 363 B |
| [XiaoGouKeJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XiaoGouKeJi/XiaoGouKeJi.list) | 641 B |
| [XiaoYuanKeJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XiaoYuanKeJi/XiaoYuanKeJi.list) | 295 B |
| [XingKongWuXian](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XingKongWuXian/XingKongWuXian.list) | 662 B |
| [XueErSi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XueErSi/XueErSi.list) | 233 B |
| [XueQiu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/XueQiu/XueQiu.list) | 467 B |
| [Xunlei](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Xunlei/Xunlei.list) | 994 B |
| [Yandex](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Yandex/Yandex.list) <sub>[Resolve](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Yandex/Yandex_Resolve.list)</sub> | 1.6 KB |
| [YiChe](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YiChe/YiChe.list) | 284 B |
| [YiXiaKeJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YiXiaKeJi/YiXiaKeJi.list) | 526 B |
| [YiZhiBo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YiZhiBo/YiZhiBo.list) | 284 B |
| [YouZan](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YouZan/YouZan.list) | 231 B |
| [YuanFuDao](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YuanFuDao/YuanFuDao.list) | 2.5 KB |
| [YunFanJiaSu](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YunFanJiaSu/YunFanJiaSu.list) | 997 B |
| [YYeTs](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/YYeTs/YYeTs.list) | 685 B |
| [Zalo](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Zalo/Zalo.list) | 201 B |
| [ZDNS](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZDNS/ZDNS.list) | 489 B |
| [Zee](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Zee/Zee.list) | 767 B |
| [Zendesk](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Zendesk/Zendesk.list) | 315 B |
| [ZhangYue](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhangYue/ZhangYue.list) | 866 B |
| [ZhiYinManKe](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhiYinManKe/ZhiYinManKe.list) | 641 B |
| [ZhiYunZhong](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhiYunZhong/ZhiYunZhong.list) | 365 B |
| [ZhongGuoShiHua](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhongGuoShiHua/ZhongGuoShiHua.list) | 314 B |
| [ZhongWeiShiJi](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhongWeiShiJi/ZhongWeiShiJi.list) | 622 B |
| [ZhongXingTongXun](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhongXingTongXun/ZhongXingTongXun.list) | 694 B |
| [ZhongYuanYiShang](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/ZhongYuanYiShang/ZhongYuanYiShang.list) | 407 B |
| [Zoho](https://raw.githubusercontent.com/Yi-r8/Rules/master/rule/Surge/Zoho/Zoho.list) | 519 B |
