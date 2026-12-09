# 机构级永续合约扫描报告
生成时间(UTC): 2026-12-09T14:39:50.202638+00:00

## 宏观背景
- 最近宏观风险事件: **FOMC利率决议(含点阵图)**,距离约 14.0 小时
- CPI 预计发布窗口(粗略): 2026-12-10 ~ 2026-12-15  _(CPI精确日期未在config.CPI_RELEASE_DATES_KNOWN中维护,建议核对BLS官网后补充)_
- BTC现货ETF最近一日净流入: -1113.7M USD(Minimum)
- BTC现货ETF累计净流入: 50101.0M USD
- ETH现货ETF最近一日净流入: -465.1M USD(Minimum)

> 说明:目前只有 BTC/ETH 有现货ETF与足够流动性的期权市场,这是市场现实而非抓取限制;若未来其他币种ETF/期权上市,只需在config.py扩展即可复用同一套逻辑。

- 地缘政治风险信号(来源: RSS关键词近似(GDELT不可用时的备用方案)): **中**,相关标题示例: AI anxiety and housing costs push young US adults toward speculation; Ethereum Foundation declares ‘war mode’ to fast-track quantum security

**特朗普相关言论监听(免费近似,来源GDELT全球媒体转述,非直接抓取其社交账号)**:
- [hindustantimes.com] US court strikes down Trump administration  unlawful  decision to end Venezuelan deportation protections (20261209T063000Z)
- [moneycontrol.com] Trump Media $2 . 5 billion Bitcoin bet unravels as crypto crash erases billions in market value (20261209T063000Z)
- [riotimesonline.com] Sheinbaum Warns Meddling Fuels Violence (20261209T063000Z)
- [thepeterboroughexaminer.com] Trump reportedly emails Federal Reserve governors directly to press for lower interest rates (20261209T063000Z)
- [thehindubusinessline.com] Trump demands rate cut in reported email appeal to Fed governors (20261209T063000Z)
> 说明:这是新闻媒体对相关言论的转述报道,通常有几分钟到几十分钟延迟,无法做到社交媒体秒级抢跑,但对波段/日内交易时效性足够。

## 交易计划
本轮扫描未发现任何标的满足最低分析门槛。

---
**免责声明**:本报告由自动化脚本生成,所有信号均为规则化近似计算,不构成投资建议。ICT/SMC结构判定、资金费率拥挤度、新闻情绪打分、清算区间模拟等均有其局限性,务必结合自身风险承受能力独立判断。
