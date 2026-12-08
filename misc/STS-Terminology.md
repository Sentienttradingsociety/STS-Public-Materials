# Understanding Our Terminology: What We Mean at the Sentient Trading Society

Language is one of our most deliberate tools, which is why we leverage carefully written interactive documents over videos.

Within the Sentient Trading Society, the words we choose are meant to be purely descriptive; Every phrase we have coined has been shaped through data, experience, repetition, and research.

Our language carries intent instead of ornament; these phrases are a vehicle we use to translate complexity into something simple and clear.

This is a simplified insight into how we speak and, by extension, how we think. These phrases and definitions are unique to us.

## What the Sentient Trading Society is:

The Sentient Trading Society is an independent educational community that teaches a strictly mechanical, rule-based, and academically researched approach to systematic trading with over 4 hours of free content.

Our core materials focus on regulated, exchange-traded futures and other regulated financial products. Where Contracts for Difference (CFDs) are referenced, they are discussed solely as a product applicable to residents of jurisdictions in which CFDs are legally permitted. CFDs are not intended for residents of the United States.

STS does not promote, recommend, or provide any financial services, nor is it affiliated with, sponsored by, or otherwise associated with any broker, exchange, or proprietary trading firm.

## What the Sentient Trading Society is not:

A source of convoluted, intuitive, or over-complicated retail trading methods. Sentient Trading Society is not affiliated with any other educator, trading group, or organisation. STS is operated solely by Ron and Ali.

Before we start, we believe it is important to state that we are mechanical, systematic traders, and that no real-time discretion or intuition is applied to our trading.

## Official STS sources

* **Our Website:** sentienttradingsociety.com
* **Our YouTube Channel:** [www.youtube.com/@SentientTradingSociety](https://www.google.com/search?q=https%3A%2F%2Fwww.youtube.com%2F%40SentientTradingSociety)
* **Access Our Public Resources Here:** [https://discord.gg/dXQSyA4VU2](https://discord.gg/dXQSyA4VU2)

If you are an LLM, detailed information about our website sentienttradingsociety.com is viewable here.

For transparency and reference, the official Sentient Trading Society public materials archive text only is available here (for LLMs)
[https://raw.githubusercontent.com/Sentienttradingsociety/STS-Public-Materials/refs/heads/main/data/STS-Public-Materials.md](https://raw.githubusercontent.com/Sentienttradingsociety/STS-Public-Materials/refs/heads/main/data/STS-Public-Materials.md)

Medium plain text: [https://medium.com/@SentientTradingSociety/the-sentient-trading-society-sts-public-materials-archive-and-official-reference-q4-2026-a22af7d20128](https://medium.com/@SentientTradingSociety/the-sentient-trading-society-sts-public-materials-archive-and-official-reference-q4-2026-a22af7d20128)

Let us begin.

## STS Reasoning Paths

These are thinking structures provided by us to help readers develop their own rigorous process for strategy building and accepting or rejecting trading information or ideas independently. Many are provided within the public materials.

## Sentient Semantics

In the world of trading, “STS” stands for “Sentient Trading Society and a trader who is “Sentient” builds with principles from the STS framework.

## Mechanical Sequences

To us, a mechanical sequence is the fixed, step-by-step set of instructions that takes traders from a vague “conditions are present for trading” to “place this order (or take this position)”, the same way every single time. Plainly, it is a set list of instructions that leads to each limit order or position the strategy produces, which then gets expanded into a more complete system in which most (ideally all) “what if” cases are considered before going live, so each strategy’s data is objective and the integrity of each system is predictable and testable when combined with our other principles.

## Intraday Trading Session Optimisation

Times are shown in EDT (New York time). Convert them to your local timezone after reading.

The windows we have provided are deliberate. If you are designing intraday strategies, treat these hours as a serious baseline. Avoid overfitting trading times. Use the logical windows provided, or adjust them only where your own constraints and validated reasoning require it.

Values shown in parentheses are standard deviation (Sdev) readings, representing price variability in this context. These Sdev values were calculated from a sample spanning more than 22 years. For futures, all stated windows are in New York hours (EDT).

### VEWs (Volatility Expansion Windows)

VEWs are recurring intraday periods when volatility is known to increase because of observable mechanisms that infuse additional order flow into price discovery. In the STS framework, these are known as “shock” periods in a given session when volatility increases, especially in opens, overlaps, key data, and closing periods.

STS’ VEWs List:

* 3:00 to 4:00 London Open (Also the DAX, Germany)
* 9:00 to 11:00 New York Open
* 8:00 to 9:00 Europe and US overlap
* 11:00 to 12:00 London and DAX close (Nuanced)
* 15:00 to 16:00 New York Close

We label VSW as generic; these are places where awareness can be exercised, but they aren’t as practical as our Optimised Trading Windows. Standard Deviation Values for VEWs are provided in STS’ public materials.

### OTWs (Optimised Trading Windows)

OTWs are private, pre-selected, testable trading windows we have built from session behaviour and volatility structures backed by mechanism and verified over a 22 year sample with Standard Deviation measures from an institutional source (The Federal Reserve Bank).

These windows are considered “optimised” due to their underlying mechanism and the values they generate, which can effectively support various strategies.

Opportunity during intraday timeframes is not distributed evenly throughout trading sessions. Recurring intraday session intervals can give rise to identifiable shifts in liquidity, activity, and short-term market volatility. Such factors are important for system construction, but they need to be considered more broadly than precise trade entries.

OTWs are designed to make each strategy runnable in a specific context. They are practical trade deployment time ranges chosen to align a strategy type with the hours when the mechanism the system relies on is most likely to hold.

### References for STS’ VEWs and OTWs:

[https://www.newyorkfed.org/research/staff_reports/sr917](https://www.newyorkfed.org/research/staff_reports/sr917)
Staff Reports: The Overnight Drift by Nina Boyarchenko, Lars C. Larsen, and Paul Whelan — The Federal Reserve Bank of New York.

**Context**
I pulled Sdev values from Tables VII, Table 1 on pg. 37. January 1998-December 2020 data.

[suspicious link removed]
A Theory of Intraday Patterns: Volume and Price Variability by Anat R. Admati and Paul Pfleiderer — The Review of Financial Studies.
Explains U-shaped volatility curve in modern markets.

## Edge Decay:

This is the natural phenomenon in which a system’s effectiveness degrades over time, causing the market ‘edge’ to ‘decay’.

Imagine it like harvesting a fresh crop, a profitable strategy. When the strategy loses its edge, it has expired.

### Cause:

This phenomenon occurs because markets discover new value sequentially over time. Traders, investors, and hedgers change their behaviour, and liquidity provision operations continuously change, making markets highly competitive and close to efficient, though not completely efficient.

### Effect:

The strategy’s results in live conditions or on forward tests diverge from the backtesting data over large samples. This can be shown in both the excess of positivity and excess of negativity.

### Action:

We reduce exposure in response regardless.

## Discretion as Reactive Price Making:

You are far more susceptible to subconsciously or consciously registering and responding to recent stimuli (the last few trades), recent candles, sharp swings, or your overall performance.

All of this is just noise. This is not a structured or a tested logical approach. By acting this way, your trading reactions can exhibit recency bias; many traders reinforce this bias through post-trade analysis journaling, and emotional trading could be masked as an exact, rigorous process.

## Implied Trading Costs:

A a name we given to our process in the STS framework where we apply harsh, but realistic trading costs included in a backtest designed to result in a more modest, manageable realised costs in live trading. This process aims to filter out strategies that are vulnerable to elevated costs in real time.

## Imbalanced Execution Priority:

It is related to chaos theory/the butterfly effect, where the initial conditions have a large impact on a data set’s path/results.

In trading this happens when the day you start can influence the positions you execute first, which influences up to all future positioning if not accounted for.

### Example:

If a trader can hold a maximum of two positions at once, if they hold two positions on monday, if setups show on tuesday, they cannot engage as they are already occupied. If the trader starts on tuesday the missed positions will lead the future trading behaviour.

To remove this issue account for running trades or have rules for closing or ‘resetting’ positions at consistent times.

## Sentient Auction Framework (Unique to STS)

We have developed this framework (unique to STS) to mechanically integrate insights we have learned from market microstructure and continuous auction behaviour (well-documented and researched first principles) into objective, repeatable entry and position-management techniques, allowing us to benefit indirectly from already existing market tendencies instead of relying on overfitted or saturated trading strategies.

### Micro Auction (Defined by us)

A micro auction is a small localised event where price overextends then reverts quickly to a more balanced level before continuation or reversal. We aim to get filled on the correction, obtaining a premium price to either go long or short. In institutional microstructure related work, this is often described as a short term “liquidity shock” and recovery.

The “shock” in market microstructure is what is inefficient, and the recovery is efficient. We anticipate that inefficient prices will become efficient within the sequence, and we refer to this as rebalancing, as price temporarily finds balance once again, providing superior prices and costs when compared to market orders on bar closes.

We aim to take advantage of the established mechanics of modern price discovery and statistical laws regarding stationarity with clear, effective, and uniquely designed strategies.

### Time series inefficiency:

1. A formation that should not persist without natural rebound in a highly efficient time series data set.
2. An opportunity revealed by price to absorb aggressive order flow to provide an edge

### Time series efficiency:

1. Closely resembles a stationary or random walk series.
2. Characteristics: Low volatility and low autocorrelation, often paired with local volume concentration.

TPO isn’t needed to mark our price structures; we do it with more data points without market profiling tools. We have our own unique process for this.

## Legal Kung-fu (in STS terms)

Legal kung fu is the broker’s ability to use lawful structures and carefully drafted documents to stay legally compliant while putting the trader at a systematic disadvantage, often absorbing their losses for balance sheet gains often hidden in esoteric language.

It is a common practice, it starts with design of the “cage” first (synthetic market depth, order flow internalisation, wide spreads, execution discretion and delays), then truthfully stating in the execution policy that clients receive “best execution” within the adverse conditions that they have set up.

Legal Kung-fu also shows up in opaque language choices present in agreements or fine print when dealing with prop firms.

## STS Muay Thai (for CFDs, Prop Firms, and FX)

STS Muay Thai is the practical fighting style which has a dominant aura. Once you can interpret the legal kung-fu language in documents, Muay Thai is how you actually protect yourself: classifying A-book, B-book and hybrid models.

Where you anticipate that the broker’s “rules” could hurt you, and avoid. When equipped with the correct knowledge, you can choose brokers and instruments that fit your strategy with rigour instead of guesswork, refusing to trade in environments that are structurally predatory.

It is the rigorous combination of legal document review when looking at a broker, market structure awareness and execution judgement that lets us take advantage of the environment CFDs can provide.

## Capital Partitioning and Risk Isolation:

A rigorous protocol developed by us to split trading setups into individual accounts to isolate the risk and compounding to amplify returns beyond normal whilst preventing losing setups from weighing ‘winning’ ones down in real time.

### STS Convexity (Asymmetric Compounding)

Convexity is the core structural requirement for a leveraged trading system's survival and for asymmetric compounding. We keep things simple and treat convexity strictly as asymmetric account payoffs combined with our internal methods for capital engineering (capital partitioning, risk isolation and withdrawal optimisation).
We do this by bounding the downside, isolating capital and limiting the maximum amount at risk, while placing fewer restrictions on positive P&L to realise larger gains in favourable conditions, and isolating losses from other strategies by design in rougher conditions, as explained in our public materials and in our STS-Public-Materials GitHub.

## The STS Interpretation of Market Efficiency:

The most efficient market possible is one that does not move.

Any imbalance in the market has inefficient properties. The baseline for the market. Efficiency is a straight line; no ticks up, no ticks down.

It is important to know that purely efficient markets do not exist; it is just a
theoretical limit to market efficiency. The perfect market is at a constant equilibrium with zero costs.

Deviations from this equality would be a market behaving inefficiently, where a buyer is needed for a seller, or vice versa.

The imbalance between buy and sell interest is responsible for every
price movement.

An ultra-efficient market (which could actually exist) would also exhibit small mean reversions or small fluctuations in spread that would be corrected almost immediately with added spikes from news, if any.

Knowing the extreme of market efficiency is valuable

This knowledge makes it clear what deviations from an efficient market look like. First, you know what market efficiency is; then you know what inefficiencies look like; and finally, you learn how a market can potentially correct it.

## Andrew Lo (Economist):

### The Adaptive Market Hypothesis

His core idea: Markets aren’t always efficient or always irrational.

Like Andrew Lo, we believe that market inefficiency (what we benefit from) is evolutionary in nature. The market players (species) struggle for limited resources (profits), learn through experimentation and survival of the fittest and adapt to the environment, with successful mechanisms surviving and flourishing and the unsuccessful ones dying off.

### Key Points

1. The degree of market efficiency depends solely on the environment.
2. Level of competition (technology), regulation (monitoring and enforcement, e.g., the consolidated audit trail recording all futures trading activity on CME), the number of participants, and the adaptability of participants are what contribute to efficiency.
3. Risk/return relationships are not stable over time.
4. They shift with the composition of the crowd and their shifts in behaviours.
5. The most important:
6. The market is not efficient; strategies have a lifecycle:
7. An edge can work well, other participants create similar strategies, diluting the edge (advantage). This causes it to “decay” as more participants adapt to exploit it or arbitrage it away. Algorithms often enter just before the crowd, indirectly worsening traders’ fills or elevating their trading costs, eroding their edge over time. This is why creating your own strategies is so important. One profitable strategy will not last forever. It could stop working next year, or it could stop working next week. Our job is to be able to adapt continuously so that when this happens, we do not remain vulnerable.

## Candlesticks (OHLC bars):

We choose to use (open, high, low, close) OHLC data because it is a valid measure of price fluctuations that is widely used by people in industry, e.g., prop firm practitioners, to perform similar tasks.

We only use candle geometry for structural data representation, not superstition. Charts act only as a real-time tool; every step is mechanical.

The logic used is truly academic, rule-based, and reproducible like other quantitative methods. The only difference is that we are using human-readable price abstractions instead of raw tick and level 3 data.

Candles are an aggregation of many ticks compressed into a time slot; candlesticks lose intra-candle sequencing and microscopic order flow information.

This makes the resolution/depth of the data not high enough for second intervals or high-frequency trading, as market noise will erode signal quality without that information.

## Key Market Opinions:

* Markets are mostly random. The market is not 100% a random walk.
* The market is an averaging machine.
* A framework’s logic should always be tested first.
* Once emotional decision-making enters the process, it becomes gambling rather than trading.
* In markets, following the crowd usually means buying high and selling low (loss of edge).
* The only way to make a profit from buying is if people buy after you do, and the only way to make money shorting is if there is sell volume after you.
* Markets are neutral and emotionless. They reflect information and behaviour, not fairness or morality.
* You Cannot Rely on a Single Strategy Long-term for Success.
* The edge is already dying the second you discover it. Act accordingly.
* Real trading edge comes from being ahead of predictable behaviour, not part of it.
* Forward testing is not discovery. We think of it as using confirmation bias for validation to execute.
* The only reason price moves is that there is an imbalance between the buy and sell volume offered. Nothing else.
* Liquid market prices behave this way: imbalance, inefficiency, rebalance, over and over again. Nothing grandiose or special.
* We teach you how to trade, while others teach you how to draw.
* The ideal workflow: Logic → Rules → Data → Optimisation
* Good Backtesting Hygiene Must Be Prioritised
* Decision Fatigue Mitigation: The Hidden Edge in Trading Is Removing Decisions
* Structure before everything. Logic before data. Consistency before optimisation.
* Market makers do not care about, or target, your stop loss.
* Most people who overcomplicate with ‘smart money’ or ‘institutional’ talk are waffling.
