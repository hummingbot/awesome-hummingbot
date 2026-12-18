<p align="center">
  <br>
  <img width="400" src="./hb_logo.png" alt="logo of Hummingbot repository">
  <br>
  <br>
</p>p>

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
- [Graphene (BitShares and Peerplays)](https://github.com/litepresence/hummingbot/tree/feat/graphene-connector) - Connector for Graphene chains ([PR #70
























































