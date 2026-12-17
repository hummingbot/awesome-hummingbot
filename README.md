<p align="center">
  <br>
  <img width="400" src="./hb_logo.png" alt="logo of Hummingbot repository">
  <br>
  <br>
</p>

# Awesome Hummingbot

Awesome Hummingbot is a list of community contributions to [Hummingbot](https://hummingbot.org/), the open source framework for building crypto trading bots and agents: connectors, strategies, tools, videos and articles made by people outside the core team. This repository is maintained by Hummingbot Foundation, and everyone is invited to contribute.

### A Word of Caution

We strongly recommend for users to perform due diligence before trusting third-party services included below. As much as we all want to provide reliable resources all the time, this may not be possible as scammers nowadays are rampant in the cryptocurrency world.

Please bring to the community’s attention whenever you detect some fishy resources.

## Table of Contents

### Official

- [Website and documentation](https://hummingbot.org/)
- [GitHub](https://github.com/hummingbot)
- [Discord](https://discord.gg/hummingbot)
- [YouTube](https://www.youtube.com/@Hummingbot)
- [X](https://x.com/_hummingbot)
- [Newsletter](https://hummingbot.substack.com/)
- [Botcamp](https://www.botcamp.xyz/) - Cohorts, courses and strategies from the community
- [Reporting](https://reporting.hummingbot.org/) - Aggregated trade volume reported by Hummingbot instances
- [Bounties](https://hummingbot.org/bounties/)
- [Snapshot - Hummingbot governance proposals](https://snapshot.org/#/hbot.eth)

### Documentation

- [Installation](https://hummingbot.org/installation/)
- [Strategies](https://hummingbot.org/strategies/)
- [Exchange Connectors](https://hummingbot.org/exchanges/)
- [Gateway](https://hummingbot.org/gateway/)
- [Hummingbot API](https://hummingbot.org/hummingbot-api/)
- [Condor](https://hummingbot.org/condor/)

> [!WARNING]
> **Unreviewed code.** The connectors, strategies and tools listed below are community work that was proposed to Hummingbot but not merged. Hummingbot Foundation has not reviewed, audited or tested this code, does not maintain it, and does not endorse it. A listing here only means the fork existed when the list was last updated.
>
> - Read the code before you run it. A connector handles your API keys, wallet keys and orders.
> - Expect it to be out of date. Most forks are behind the current Hummingbot and Gateway releases and may not run without changes.
> - Test on a testnet, in paper trading, or with funds you can afford to lose.
> - You use this code at your own risk.

### Community Connectors (Hummingbot)

Connectors that contributors built and proposed to the [Hummingbot](https://github.com/hummingbot/hummingbot) repository but that are not part of the official codebase. Each one lives in its author's fork. **None of them has been reviewed, audited or tested by Hummingbot Foundation**, and they may need updating to run on the latest release.

**Centralized exchanges**

- [BingX Perpetual](https://github.com/Generic-Issuse/hummingbot/tree/feat/bing-x-perpetual-connector) - Perpetual connector for BingX ([PR #8044](https://github.com/hummingbot/hummingbot/pull/8044))
- [Bithumb](https://github.com/NolanKiwi/hummingbot/tree/feat/add-bithumb-exchange-connector) - Spot connector for the Korean exchange Bithumb ([PR #8134](https://github.com/hummingbot/hummingbot/pull/8134))
- [Coinmate](https://github.com/bidlako/hummingbot/tree/feat/add-coinmate-support) - Spot connector for the Czech exchange Coinmate ([PR #7800](https://github.com/hummingbot/hummingbot/pull/7800))
- [Coins.xyz](https://github.com/sfalsin/hummingbot/tree/feat/coinsxyz) - Spot connector for Coins.xyz ([PR #7811](https://github.com/hummingbot/hummingbot/pull/7811))
- [Crypto.com](https://github.com/quantatrading/hummingbot/tree/codex/add-cryptocom-connector) - Spot connector for the Crypto.com Exchange ([PR #8015](https://github.com/hummingbot/hummingbot/pull/8015))
- [Deepcoin](https://github.com/deepcoinapi/hummingbot/tree/feat/deepcoin_connector) - Spot and perpetual connectors, from the Deepcoin team ([PR #7868](https://github.com/hummingbot/hummingbot/pull/7868))
- [LMEX](https://github.com/LMEXofficial/hummingbot/tree/feat/lmex-connector) - Spot and perpetual connectors, from the LMEX team ([PR #8257](https://github.com/hummingbot/hummingbot/pull/8257))
- [Nobitex](https://github.com/thevahidal/hummingbot/tree/add-nobitex-connector) - Draft spot connector for the Iranian exchange Nobitex ([PR #7201](https://github.com/hummingbot/hummingbot/pull/7201))
- [Rubin Perpetual](https://github.com/rprudnikov-itrf/hummingbot/tree/add-rubin-perpetual-connector) - Perpetual connector for Rubin ([PR #8320](https://github.com/hummingbot/hummingbot/pull/8320))
- [2Finance](https://github.com/2Finance-Labs/hummingbot/tree/development) - Spot connector, from the 2Finance team ([PR #8333](https://github.com/hummingbot/hummingbot/pull/8333))
- [WEEX](https://github.com/jkovacs6001/hummingbot/tree/feature/weex-connector) - Spot connector for WEEX ([PR #8000](https://github.com/hummingbot/hummingbot/pull/8000))
- [ZTDX Perpetual](https://github.com/jetlee12/hummingbot/tree/feature/ztdx-perpetual-connector) - Perpetual connector for ZTDX ([PR #8456](https://github.com/hummingbot/hummingbot/pull/8456))
- [Coinbase paper trading](https://github.com/pkamanuru/hummingbot/tree/coinbase-paper-trading-connector) - A paper trading connector that follows Coinbase Advanced Trade market data ([PR #8295](https://github.com/hummingbot/hummingbot/pull/8295))

**Decentralized exchanges and other venues**

- [bloXroute Solana Trader API](https://github.com/bloXroute-Labs/hummingbot/tree/atsrivastava/update-bloxroute-fork) - Connector for the bloXroute Solana Trader API, from bloXroute Labs ([PR #6152](https://github.com/hummingbot/hummingbot/pull/6152))
- [DeltaDeFi](https://github.com/deltadefi-protocol/hummingbot/tree/master) - Connector for the Cardano order book DEX DeltaDeFi, from the DeltaDeFi team ([PR #8001](https://github.com/hummingbot/hummingbot/pull/8001))
- [Deluthium](https://github.com/de1-intern/hummingbot/tree/feat/deluthium-dex-connector) - Connector for the Deluthium DEX ([PR #7992](https://github.com/hummingbot/hummingbot/pull/7992))
- [Graphene (BitShares and Peerplays)](https://github.com/litepresence/hummingbot/tree/feat/graphene-connector) - Connector for Graphene chains ([PR #7079](https://github.com/hummingbot/hummingbot/pull/7079))
- [KalqiX](https://github.com/kalqix/hummingbot/tree/feat/kalqix_connector) - Spot connector, from the KalqiX team ([PR #8263](https://github.com/hummingbot/hummingbot/pull/8263))
- [OraiDEX](https://github.com/oraidex/hummingbot/tree/feat/add_oraidex_to_hummingbot) - Client side of the OraiDEX order book connector, from the Oraichain team ([PR #7054](https://github.com/hummingbot/hummingbot/pull/7054))

### Community Connectors (Gateway)

Chains and DEX connectors proposed to [Gateway](https://github.com/hummingbot/gateway) that live in their authors' forks. **None of them has been reviewed, audited or tested by Hummingbot Foundation**, and they may be behind the current Gateway version.

- [Cardano (Minswap, SundaeSwap)](https://github.com/AIQUANT-Tech/gateway/tree/feat/cardano) - Cardano chain and DEX connectors for Gateway, with a matching [client branch](https://github.com/AIQUANT-Tech/hummingbot/tree/dev) ([PR #484](https://github.com/hummingbot/gateway/pull/484))
- [ChewySwap](https://github.com/enfluxtech/hummingbot-gateway/tree/feat/chewyswap-integration) - ChewySwap on Shibarium ([PR #359](https://github.com/hummingbot/gateway/pull/359))
- [Shibarium and ShibaSwap](https://github.com/enfluxtech/hummingbot-gateway/tree/feat/shibarium-shibaswap-integration) - Shibarium chain and ShibaSwap connector ([PR #357](https://github.com/hummingbot/gateway/pull/357))
- [GooseFX Gamma](https://github.com/GooseFX1/gateway/tree/development) - Oracle-based swaps on GooseFX Gamma (Solana) ([PR #453](https://github.com/hummingbot/gateway/pull/453))
- [Hydration and Polkadot](https://github.com/robotter-ai/gateway/tree/fix/pr/feat/hydration-2.6) - Hydration AMM connector and Polkadot chain, with a matching [client branch](https://github.com/robotter-ai/hummingbot/tree/feat/hydration) ([PR #445](https://github.com/hummingbot/gateway/pull/445))
- [Kodiak on Berachain](https://github.com/bhanusanghi/gateway/tree/feature/kodiak-amm) - Berachain config and the Kodiak smart order router ([PR #464](https://github.com/hummingbot/gateway/pull/464))
- [NFTPerp](https://github.com/cuddle-dev/gateway/tree/nftperp) - Perpetual connector for NFTPerp ([PR #263](https://github.com/hummingbot/gateway/pull/263))
- [OraiDEX and Oraichain](https://github.com/oraidex/hummingbot-gateway/tree/feat/add_oraidex_to_gateway) - Oraichain mainnet and the OraiDEX order book ([PR #324](https://github.com/hummingbot/gateway/pull/324))
- [Osmosis and Cosmos](https://github.com/pecuniafinance/gateway/tree/development) - Osmosis connector refactor with Cosmos chain support, from Pecunia Finance ([PR #559](https://github.com/hummingbot/gateway/pull/559))
- [PancakeSwap V3 CLMM on BSC](https://github.com/High-Falootin/hummingbot-gateway/tree/feat-pancakeswap-lp-bsc) - LP management, MasterChef staking and CLMM fixes ([PR #646](https://github.com/hummingbot/gateway/pull/646))
- [PumpSwap AMM](https://github.com/kyoshoku/gateway/tree/feat/pumpamm) - Connector for the Pump.fun AMM on Solana ([PR #575](https://github.com/hummingbot/gateway/pull/575))
- [Rubicon](https://github.com/RubiconDeFi/gateway/tree/feat/rubicon) - Connector for the Rubicon order book, from the Rubicon team ([PR #356](https://github.com/hummingbot/gateway/pull/356))
- [Spectrum and Ergo](https://github.com/pattern-tech/gateway/tree/feat/add-spectrum-and-ergo) - Ergo chain and Spectrum DEX ([PR #454](https://github.com/hummingbot/gateway/pull/454))
- [STON.fi and TON](https://github.com/robotter-ai/gateway/tree/feat/pr/stonfi) - STON.fi connector and TON chain ([PR #395](https://github.com/hummingbot/gateway/pull/395))
- [SynFutures](https://github.com/SynFutures/gateway/tree/main) - Perpetual connector, from the SynFutures team ([PR #321](https://github.com/hummingbot/gateway/pull/321))
- [Uniswap on Celo](https://github.com/elijahsnoz/gateway/tree/feat/celo_chain/network) - Adds the Celo network to the Uniswap connector ([PR #313](https://github.com/hummingbot/gateway/pull/313))

### Community Strategies

Strategies from unmerged pull requests, in their authors' forks. **Unreviewed and untested by Hummingbot Foundation**; nothing here is trading advice, and past results in a pull request say nothing about future performance.

- [Delta-neutral Raydium LP hedging](https://github.com/papapana/hummingbot/tree/feat/lp_cex_hedging) - Hedges a Raydium LP position with a short on a centralized exchange ([PR #7575](https://github.com/hummingbot/hummingbot/pull/7575))
- [PALM bootstrap](https://github.com/Coiling-Dragon/hummingbot/tree/feat/palm-lp) - Strategy for bootstrapping liquidity on CLMM pools ([PR #7582](https://github.com/hummingbot/hummingbot/pull/7582))
- [Spread Capture](https://github.com/Haveli-Makers/hummingbot/tree/spread_capture) - Spread capture strategy ([PR #7848](https://github.com/hummingbot/hummingbot/pull/7848))
- [Funding rate monitor](https://github.com/GunnlaugurCalvi/hummingbot/tree/zoid-ACNC) - Draft script that watches funding rates and acts on the best premium ([PR #6921](https://github.com/hummingbot/hummingbot/pull/6921))
- [WuXing dynamic spread](https://github.com/sjhddh/hummingbot/tree/feat/wuxing-market-making-strategy) - Market making script with a five-phase dynamic spread ([PR #7976](https://github.com/hummingbot/hummingbot/pull/7976))
- [Grid Strike backtesting](https://github.com/phyer/hummingbot/tree/fix/grid-strike-backtest) - A GridExecutor simulator for backtesting the Grid Strike strategy ([PR #8158](https://github.com/hummingbot/hummingbot/pull/8158))
- [Botcamp strategies](https://www.botcamp.xyz/strategies) - Strategies and trading agents certified in Botcamp cohorts, each with a video walkthrough

### Community Tools

Tools from unmerged pull requests and community repositories. **Unreviewed by Hummingbot Foundation**; the older repositories are no longer maintained.

- [Record and Play test framework](https://github.com/WuonParticle/gateway/tree/feat/record_and_play) - Snapshot-based "record and play" testing for Gateway: record real API responses once, then replay them as deterministic unit tests ([PR #490](https://github.com/hummingbot/gateway/pull/490))
- [Telegram integration](https://github.com/evseevnn/hummingbot/tree/feat/telegram-integration) - Control and monitor a bot from Telegram ([PR #7550](https://github.com/hummingbot/hummingbot/pull/7550))
- [New order types](https://github.com/MementoRC/hummingbot/tree/feat/add-new-order-types) - Adds stop, take-profit and other order types to the connector framework ([PR #7254](https://github.com/hummingbot/hummingbot/pull/7254))
- [Docker s6-overlay](https://github.com/lgrawet/hummingbot/tree/s6-overlay) - Runs the Hummingbot container under s6-overlay ([PR #7805](https://github.com/hummingbot/hummingbot/pull/7805))
- [Manage Bot Cycles](https://github.com/mlguys/manage-bot-cycles) - This repository contains the sample folder structure to organize bot configurations and scripts to run all your bots at once
- [Hummingbot Kubernetes](https://github.com/stalkopat/hummingbot-kubernetes) - Running hummingbot on kubernetes
- [Hummingbot Postprocess](https://github.com/hummingbot/community-tools/tree/main/Hummingbot-Postprocess) - Script to visualise and analyse performance of high-frequency crypto trading bots using Hummingbot
- [RogerThat](https://github.com/TheHolyRoger/RogerThat) - RogerThat is a standalone webserver designed for use with tradingview webhooks and forwarding them to hummingbot
- [RogerThat Example - Volume Weighted Moving Average](https://www.tradingview.com/script/t2I0Yz5z-RogerThat-VWMA/)
- [Flint Connector](https://github.com/Bharath-K-Shetty/flint-hummingbot-connector) - Community spot connector for Flint, the Solana DEX. Run an existing Hummingbot strategy on Flint by changing `exchange` and `market` in its config; includes a terminal demo of stock market making and cross-exchange hedging on Flint's live order book (live trading requires a Flint maker account)

### Useful Guides

- [RogerThat - LightSail Installation Guide](https://www.notion.so/9f84be1db8e24150918577bf5f4b8870)
- [How To Create SSH Alias In Linux](https://ostechnix.com/how-to-create-ssh-alias-in-linux/)

### Community YouTube Videos

- [AUG 2026 | Agent Builders Cup: How Condor, Bitget, & Hermes Agent Run My Trades on Autopilot](https://www.youtube.com/watch?v=z4_glUxQlWg)
- [NOV 2026 | Hummingbot: What It Offers, What It Lacks, and What Its AI Agents Can Do (RCB Team)](https://www.youtube.com/watch?v=4tHNp0b0NIw)
- [NOV 2026 | Claude Code audits the Hummingbot codebase (Coding CLAUDE Code)](https://www.youtube.com/watch?v=Ye-ePTOhb7M)
- [SEP 2026 | The Hummingbot Strategy V2 Deployment Guide (Alex Hitt)](https://www.youtube.com/watch?v=l4q3YE_OXOk)
- [SEP 2026 | Condor: a free AI trading workspace on your own computer (Hummingbot_ru)](https://www.youtube.com/watch?v=mQrGTjRe6lA) (Russian)
- [MAY 2026 | Botcamp Cohort 13: Hat Strategy (Jacob Shiohira)](https://www.youtube.com/watch?v=YOUdTMoI1nA)
- [MAY 2026 | Botcamp Cohort 13: Hyperliquid Pullback Strategy (Sol Bergren)](https://www.youtube.com/watch?v=dbbGo2_3FE4)
- [MAY 2026 | Botcamp Cohort 13: Flow Edge Strategy (Isreal Lee)](https://www.youtube.com/watch?v=uwwq0hz-vD4)
- [MAY 2026 | Botcamp Cohort 13: Perp XEMM (Ho Wei Hong)](https://www.youtube.com/watch?v=z72SQjwZpaE)
- [MAR 2026 | Hummingbot: adding Dashboard to the latest version with Docker Compose (shousake)](https://www.youtube.com/watch?v=xOuIMm7QU7w) (Chinese)
- [MAR 2026 | Stellar Hummingbot guide (Rahim Klaber)](https://www.youtube.com/watch?v=bkYXOJ8H6YU)
- [MAR 2026 | Grid Strike: an "artillery" strategy for Hummingbot (Hummingbot_ru)](https://www.youtube.com/watch?v=BRA5XmNhZWM) (Russian)
- [MAR 2026 | Hummingbot Condor: setup and automation manual (Hummingbot_ru)](https://www.youtube.com/watch?v=xn1CVkv-C6Q) (Russian)
- [FEB 2026 | DeFi on autopilot: Hummingbot Skills for Meteora, Orca and Solana (Hummingbot_ru)](https://www.youtube.com/watch?v=a7gadVke3qY) (Russian)
- [FEB 2026 | How to Automate Crypto Trading with Hummingbot Open Source Framework (Eddy Says Hi)](https://www.youtube.com/watch?v=nOHv8B0ruyI)
- [JAN 2026 | Hummingbot API in practice: controlling your bot with Python and Codex (shousake)](https://www.youtube.com/watch?v=yS57Zgdddlg) (Chinese)
- [JAN 2026 | How to earn with Hummingbot: calculation, strategy, result (Hummingbot_ru)](https://www.youtube.com/watch?v=i7Xxux6Ju9E) (Russian)
- [DEC 2025 | Installing Hummingbot from scratch and running an arbitrage strategy (frank liu)](https://www.youtube.com/watch?v=zW1zU0a8eRs) (Chinese)
- [NOV 2025 | Hummingbot API full setup: Docker, web panel and exchange API keys (shousake)](https://www.youtube.com/watch?v=eXzVGubZw8Q) (Chinese)
- [JUL 2025 | Hummingbot arbitrage strategy (随机漫步的傻瓜)](https://www.youtube.com/watch?v=bAkpBzmRJws) (Chinese)
- [SEP 2022 | Hummingbot Demystified Part 1](https://www.youtube.com/watch?v=Xau4MeN6foM)
- [AUG 2022 | Community Videos Advanced Hummingbot Docker Image by Peter](https://www.youtube.com/watch?v=f9hXgi_2P0c&t=2s)
- [AUG 2022 | Liquidity - The Lifeblood of Digital Assets at Paris Blockchain Summit III](https://www.youtube.com/watch?v=EqUInFqZUgA)
- [JUL 2022 | Open Sourcing the Maker and the Taker - Michael Feng, Founder of Hummingbot](https://www.youtube.com/watch?v=bxEKDloCMi0)
- [JUL 2022 | Michael Feng : Bots + Exchanges: A Perfect Storm](https://www.youtube.com/watch?v=FgJ1D43yZkg)
- [JUL 2022 | Algotrading Frameworks: Overview](https://www.youtube.com/watch?v=Jb8l989IzTE)
- [JUN 2022 | How to setup a bot on HummingBot](https://www.youtube.com/watch?v=RnM4QBimvsA)
- [JUN 2022 | Hummingbot AWS Graviton2 from Source](https://www.youtube.com/watch?v=Lakh8jRAys4)
- [JUN 2022 | Review Hummingbot](https://www.youtube.com/watch?v=c1hkp8Z7Bjw) (Indonesian)
- [APR 2022 | Bots + Exchanges: A Perfect Storm with Michael Feng (Hummingbot) | Avalanche Summit 2022](https://www.youtube.com/watch?v=x0DaRvc3QlM)
- [APR 2022 | Create a profitable cryptocurrency trading bot - market making part 2](https://www.youtube.com/watch?v=_CGq4yJXipw)
- [APR 2022 | Create a profitable cryptocurrency trading bot - market making part 1](https://www.youtube.com/watch?v=U9uXBXZXkJY)
- [FEB 2022 | Hummingbot (Blockchain Service) - By Promote & Advertise Videos](https://www.youtube.com/watch?v=VLbLWZut1xY)
- [FEB 2022 | Firefly to Partner with Hummingbot to Enable Automated Trading Strategies on DEX](https://www.youtube.com/watch?v=8mO13y6YqEM)
- [FEB 2022 | HUMMINGBOT UPDATE LIQUIDITY MINING, ERRORES, TIPS, CONCLUSIONES DE 3 MESES DE FUNCIONAMIENTO](https://www.youtube.com/watch?v=LUxvZ1gKymI) (Spanish)
- [FEB 2022 | HUMMINGBOT TE OBLIGA A PAGAR IMPUESTOS EN E.U AUN SI NO VIVES ALLA. EL COLMO, NO SIGO!!!](https://www.youtube.com/watch?v=DbQY-UsaXjU) (Spanish)
- [DEC 2021 | Software código abierto para tareas de arbitraje - hummingbot.io](https://www.youtube.com/watch?v=gSndWte1Fnw) (Spanish)
- [OCT 2021 | Michael Feng, CEO of HummingBotWorkshop: How To Build A Trading Bot For Your Mining Operation](https://www.youtube.com/watch?v=YNllUby8qb0)
- [OCT 2021 | Hummingbot Workshop: How A Quant Trading Firm Uses Hummingbot](https://www.youtube.com/watch?v=owaZnrf8HMg)
- [OCT 2021 | Hummingbot: [Workshop] How To Earn Liquidity Mining Rewards With Hummingbot](https://www.youtube.com/watch?v=wGaZARFKCik)
- [OCT 2021 | Quants: Quant Panel](https://www.youtube.com/watch?v=R3A6EpKZ08Y)
- [SEP 2021 | Hummingbot: Workshop: How To Measure And Incentivize Liquidity](https://www.youtube.com/watch?v=2sP5UpfcXUU)
- [SEP 2021 | What is Market Making - Hummingbot Crypto Trading Basics](https://www.youtube.com/watch?v=WDmTd8iqyg8)
- [SEP 2021 | HOW TO BECOME A CRYPTO MARKET MAKER IN LESS THAN 30 MINUTES - on dYdX using hummingbot](https://www.youtube.com/watch?v=T1rsNcFD5Cw)
- [MAY 2021 | Hummingbot Co-Founder Discusses How Blockchain Speed Defines Success In High Frequency Trading](https://www.youtube.com/watch?v=L4To2WL-Lgg)
- [APR 2021 | 3-Hummingbot: Bots + Exchanges: A Perfect Storm](https://www.youtube.com/watch?v=KSaudj_6PlQ)
- [MAR 2021 | Crypto Exchange Deployment Tutorial #8 - Hummingbot Trading Bot Set-up | Peatio | OpenDAX | MobiDAX](https://www.youtube.com/watch?v=RYfgOYII3vI)
- [FEB 2021 | HUMMINGBOT Liquidity Mining P&L Update for FEB 21](https://www.youtube.com/watch?v=Wq8RfSCWauo)
- [FEB 2021 | Blocktane's connector launch on Hummingbot](https://www.youtube.com/watch?v=8Q9PaSM51wo)
- [JAN 2021 | Harmony & Hummingbot AMA](https://www.youtube.com/watch?v=2KCwji4h8JU)
- [DEC 2020 | #1 HummingBOT Review DEC 20 by 'Crypto G'](https://www.youtube.com/watch?v=rZU5Pg_ea6I)
- [NOV 2020 | The NEM Show | Hummingbot and NEM make it possible for anyone participate in algorithmic trading](https://www.youtube.com/watch?v=CVKy0KPLHUI)
- [NOV 2020 | Become a successful liquidity miner with Hummingbot](https://www.youtube.com/watch?v=7Hc1IciDM7w)
- [OCT 2020 | Create Dash Trading and Liquidity Mining Bots with Hummingbot to Earn Rewards](https://www.youtube.com/watch?v=DXVU58eobds)
- [OCT 2020 | NEM presents Hummingbot and Liquidity Mining Tutorial for the NEM Community](https://www.youtube.com/watch?v=dYH69sn3QGU)
- [AUG 2020 | Hummingbot Website Hypersprint - Research Part 2](https://www.youtube.com/watch?v=TMBZR_JWxxM)
- [AUG 2020 | Hummingbot Website Hypersprint - Research Part 1](https://www.youtube.com/watch?v=FwH_7fVPKNU)
- [DEC 2019 | #KCN #Zilliqa and #Hummingbot a liquidity mining partnership](https://www.youtube.com/watch?v=gbPWx5zLWX8)
- [NOV 2019 | Decentralized Approach to Market Making](https://www.youtube.com/watch?v=YlXplLe72Qs)
- [NOV 2019 | Hummingbot Sprint - Session 3 - User Testing](https://www.youtube.com/watch?v=OmS8BkKSQMo)
- [NOV 2019 | Hummingbot Sprint - Session 2 - User Story Map](https://www.youtube.com/watch?v=d64aQHvmPYY)
- [NOV 2019 | Hummingbot Sprint - Session 1 - Research](https://www.youtube.com/watch?v=N46nOYcdKEw)
- [FEB 2019 | Daxia Podcast Episode 4 with guest Michael Feng](https://www.youtube.com/watch?v=3a4w5H1IZVA)

### Podcasts

- [OCT 2022 | Dexalot - In The CLOB Ep. 27 (w/ Michael Feng)](https://www.twitch.tv/videos/1609276258)
- [JUL 2022 | Open Sourcing the Maker and the Taker. Michael Feng, Founder of Hummingbot - E86](https://podcasts.apple.com/us/podcast/open-sourcing-the-maker-and-the-taker-michael/id1541074732?i=1000570417722)
- [JUN 2022 | Crypto Breakfast - EVE & Guest Jason Tomlinson from Hummingbot](https://anchor.fm/eveexchange/episodes/Crypto-Breakfast---EVE--Guest-Jason-Tomlinson-from-Hummingbot-June--21--2022-e1k838k)
- [JUN 2019 | Ep 40, Hummingbot - Community Driven Market Making with Michael Feng, Co-Founder, and CEO](https://wyre-talks.simplecast.com/episodes/ep-40-hummingbot-community-driven-market-making-RFB_JJ_H)

### News

- [JUN 2022 | Humming Human - a collaboration with Hummingbot](https://www.humanprotocol.org/blog/humming-human-a-collaboration-with-hummingbot)
- [MAY 2022 | CoinFLEX Integrates With Hummingbot.io](https://smartliquidity.info/2022/05/04/coinflex-integrates-with-hummingbot-io/)
- [APR 2022 | Harmony April Connectors Bounty](https://www.notion.so/Harmony-April-Connectors-Bounty-ca5ac6bc34d848c9a9b20fd5b67d392c)
- [APR 2022 | Hummingbot Trading Bots now on LATOKEN Exchange](https://latoken.com/blog/hummingbot-trading-bots-now-on-latoken-exchange/)
- [MAR 2022 | Pecunia.Finance Funded By SifDAO To Build A Connector Between Sifchain DEX & Hummingbot!](https://medium.com/@pecuniafinancedao/pecunia-finance-funded-by-sifdao-to-build-a-connector-between-sifchain-dex-hummingbot-b2845f843682)
- [DEC 2021 | MEXC Global Brings Automated Trading Tools to the Platform](https://www.einnews.com/pr_news/557500394/mexc-global-brings-automated-trading-tools-to-the-platform)
- [NOV 2021 | Hummingbot and Zcoin Announce Liquidity Mining Partnership](https://www.asiablockchainreview.com/hummingbot-and-zcoin-announce-liquidity-mining-partnership/)
- [OCT 2021 | Team Behind Hummingbot Gives Away Its Code Via Foundation](https://finance.yahoo.com/news/team-behind-amm-hummingbot-gives-144127878.html)
- [OCT 2021 | Kava Labs Partners With Hummingbot Foundation to Drive Liquidity to the Kava Ecosystem](https://financialpost.com/pmn/press-releases-pmn/business-wire-news-releases-pmn/kava-labs-partners-with-hummingbot-foundation-to-drive-liquidity-to-the-kava-ecosystem)
- [AUG 2021 | NDAX x Hummingbot: Partnership announcement for advanced market makers](https://ndax.io/blog/article/hummingbot-partnership-announcement-for-advanced-market-makers)
- [AUG 2021 | Firefly to Partner with Hummingbot to Enable Automated Trading Strategies on DEX](https://firefly.exchange/blog/firefly-to-partner-with-hummingbot-to-enable-automated-trading-strategies-on-dex)
- [JUL 2021 | Hummingbot Bounty Hunt (Dydx)](https://dydx.exchange/blog/hummingbird-bounty-hunt)
- [JUL 2021 | AscendEX Launches Hummingbot Rebate Campaign](https://bitcoinist.com/ascendex-launches-hummingbot-rebate-campaign/)
- [JUN 2021 | Hummingbot Is Building The Native Liquidity Platform For Crypto](https://blog.initialized.com/2021/06/hummingbot-is-building-the-native-liquidity-platform-for-crypto/)
- [JUN 2021 | Former JP Morgan VP Gets $8m in Funding for Crypto Trading Firm](https://www.thestreet.com/crypto/news/hummingbot-raises-)
- [JUN 2021 | Cryptocurrency Trading Bot Platform Hummingbot Buzzes With $8M Series A](https://news.crunchbase.com/fintech-ecommerce/cryptocurrency-trading-bot-platform-hummingbot-buzzes-with-8m-series-a/)
- [JUN 2021 | PIVX Hummingbot Liquidity Mining Campaign](https://pivx.org/news/pivx-hummingbot-liquidity-mining-campaign)
- [MAR 2021 | Beaxy Accelerates Automated Trading Through Hummingbot Partnership](https://news.bitcoin.com/beaxy-accelerates-automated-trading-through-hummingbot-partnership/)
- [APR 2020 | Liquid Integrates Hummingbot’s Algo Trading Solution](https://www.financemagnates.com/cryptocurrency/news/liquid-integrates-hummingbots-algo-trading-solution/)
- [MAR 2020 | Binance strengthens partnership with algo trading app Hummingbot to grow liquidity mining](https://www.cryptoninjas.net/2020/03/25/binance-strengthens-partnership-with-algo-trading-app-hummingbot-to-grow-liquidity-mining/)
- [JAN 2020 | Hummingbot X Liquid.com Tokyo Trader Meetup](https://blockcast.cc/events/hummingbot-x-liquid-com-tokyo-trader-meetup/)
- [JAN 2020 | Hummingbot: Decentralized Market Making, Automating Trading Strategies, Liquidity Mining and High-Frequency Trading (Open source with support for a wide range of centralized and decentralized exchanges)](https://www.publish0x.com/rhyzom/hummingbot-decentralized-market-making-automating-trading-st-xqdrdl)

### Reviews

- [Hummingbot Review: Is This Crypto Bot Safe and Legit?](https://fxtechlab.com/hummingbot-review/)
- [What is HummingBot? A Comprehensive Review](https://medium.com/xord/what-is-hummingbot-a-comprehensive-review-9693d3139b28)
- [Hummingbot Review – An Open Source Approach to Trading Bots](https://bitcourier.co.uk/blog/hummingbot)
- [HummingBot Crypto Trading Bot Platform Review: Build your own automated](https://coinworldstory.com/hummingbot-crypto-trading-bot/)
- [Hummingbot Review And Best Alternatives](https://cryptolisty.com/automated-trading/hummingbot-review-and-best-alternatives/)
- [Hummingbot Review – Is Hummingbot legit & safe to use?](https://captainaltcoin.com/hummingbot-review/)
- [Hummingbot Review](https://tradingbot.info/hummingbot-review/)
- [Research Sprint: Hummingbot](https://gdafund.medium.com/research-sprint-hummingbot-a155df82cf75)

### Contribution

This list is initiated by Hummingbot Foundation team for easier references by community users. Please do not use this list as advertisement board or to shill projects or products. Do not hesitate to suggest cleaning PRs for outdated or broken links and articles along with new contributions. Your contributions and suggestions are highly appreciated and welcome.  

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
