# 机构级永续合约扫描报告
生成时间(UTC): 2026-12-28T08:45:08.743487+00:00

## 宏观背景
- 最近宏观风险事件: **非农就业数据(NFP)**,距离约 104.5 小时
- CPI 预计发布窗口(粗略): 2026-12-10 ~ 2026-12-15  _(CPI精确日期未在config.CPI_RELEASE_DATES_KNOWN中维护,建议核对BLS官网后补充)_
- BTC现货ETF最近一日净流入: -1113.7M USD(Minimum)
- BTC现货ETF累计净流入: 49145.0M USD
- ETH现货ETF最近一日净流入: -465.1M USD(Minimum)

> 说明:目前只有 BTC/ETH 有现货ETF与足够流动性的期权市场,这是市场现实而非抓取限制;若未来其他币种ETF/期权上市,只需在config.py扩展即可复用同一套逻辑。

- 地缘政治风险信号(来源: GDELT新闻语气时间线): **平稳**(新闻语气变化值: 0.35)

**特朗普相关言论监听(免费近似,来源GDELT全球媒体转述,非直接抓取其社交账号)**:
- [ibtimes.com.au] 10 Stock Markets to Watch in 2027 as AI Jitters , Higher Interest Rates and Oil Shocks Rattle Global Investors (20261228T081500Z)
- [internetua.com] Китай продовжує торговельне перемир  я зі США (20261228T080000Z)
- [livemint.com] SpiceJet to prioritise salary payments , MD Ajay Singh says  willing to leave if necessary : Report (20261228T080000Z)
- [westernadvocate.com.au] Stocks falter on chip worries amid AI stock value doubt (20261228T080000Z)
- [globes.co.il] זו לא הייתה השנה של מניות הבנייה . שני מדדים אחרים קפצו ב - 40 %  (20261228T080000Z)
> 说明:这是新闻媒体对相关言论的转述报道,通常有几分钟到几十分钟延迟,无法做到社交媒体秒级抢跑,但对波段/日内交易时效性足够。

## 交易计划
本轮扫描未发现任何标的满足最低分析门槛。

---
**免责声明**:本报告由自动化脚本生成,所有信号均为规则化近似计算,不构成投资建议。ICT/SMC结构判定、资金费率拥挤度、新闻情绪打分、清算区间模拟等均有其局限性,务必结合自身风险承受能力独立判断。
