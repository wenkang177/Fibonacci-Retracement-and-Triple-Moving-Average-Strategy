## Fibonacci Levels indicator and Simple Moving Average(SMA

<u>Research Question:</u>

Discussing the profitability of combined trading strategy: Fibonacci
Levels indicator and Simple Moving Average(SMA)

<u>Methodology:</u>

The methodology in this trading strategy: Fibonacci Levels indicator and
Simple Moving Average(SMA)

**Moving Average (SMA)** is a technical indicator that can be used to
determine whether an asset's price will continue or reverse a bull or
bear trend

$$SMA = \frac{\sum_{i = 0}^{N}P_{i}}{N}$$

• P = The price of an asset at lookback period n

• N = The number of lookback period

**Fibonacci Level** is used to determine the potential supported line or
resistance line, whatever up or down trend. This method utilizes the
Fibonacci ratios to identify key price levels where markets tend to
experience temporary reversals before resuming their original trend

𝐹𝑖𝑏𝑜𝑛𝑎𝑐𝑐𝑖 𝑙𝑒𝑣𝑒𝑙𝑠 = Highest + (Highest − Lowest ) × Fibonacci ratios

• Highest = Highest price in the lookback n days

• Lowest = Lowest price in the lookback n days

• Fibonacci ratios= 0, 0.236, 0.382, 0.5, 0.618, 0.728 and 1 , either
one

\*\*\*\* Note the lookback days depend on user choice

<u>Implementation :</u>

Trading strategy combined TMA strategy and Fibonacci Retracement is
successfully implemented in python and visualization of the entry, exit
, and stop loss exit on the candlestick chart.

**Fibonacci Retracement with TMA Strategy:**

- **Set 1:** Short MA: 7 days, Middle MA: 14 days, Long MA: 35 days, and
  Fibonacci Retracement lookback period: 14 days.

- **Set 2:** Short MA: 15 days, Middle MA: 30 days, Long MA: 45 days,and
  Fibonacci Retracement lookback period: 30 days.

Below is trading strategy flowchart:

<img src="/mnt/data/readme_package/media/media/image1.png"
style="width:6.27014in;height:3.47153in" />

<img src="/mnt/data/readme_package/media/media/image2.png"
style="width:6.27014in;height:3.08333in" />

<u>Result:</u>

<img src="/mnt/data/readme_package/media/media/image3.png"
style="width:6.30516in;height:1.3485in" />

\*\* Monkey profit refer trader simple invest without any planning

From the table, the combination trading strategy is not incurring
losses. However, we cannot determine it was good trading strategy.
Profitability alone doesn't provide the complete picture because we must
consider the initial capital invested ,opportunity costs and period.

Comparatively, the performance of the "XAU_USD" and "GBP-USD"
instruments in set 1 of testing, the strategy may not be advantageous.
This is evident when compared to "monkey profit”. “Monkey profit"
approach where traders buy at the start of the trading duration and sell
at the end. The lower performance in these instruments, particularly the
win rate below 50% in "XAU_USD. A win rate below 50% implies that half
or fewer of the transactions are profitable, leading to additional costs
in terms of brokerage fees and missed opportunities for better trades.
Therefore, while profitability is important, it should be evaluated the
overall effectiveness of a trading strategy

<u>Standard deviation of instruments vs Profit</u>

To gain insights into the relationship between financial instruments, we
have employed statistical measures such as the standard deviation of
instruments and have analysed their correlation with our trading
strategy. From the graph, it apparent ly discernible linear
relationships between profit and fluctuation of the instrument but the
win rate vs. fluctuation of the instrument shows a critical point to
reverse. However, the results may be due to a lack of observable
datasets. It seems that more data may be required to draw conclusive
insights.

<img src="/mnt/data/readme_package/media/media/image4.png"
style="width:6.27014in;height:1.69653in" />

Limitation:

<u>  
Price slippage</u>

Price slippage will have an impact on Entry and Exit Points. Slippage
might result in the execution of the transactions at less favourable
prices than anticipated. This implies that when using the trading
strategy approach, the entry and exit positions can differ from the
levels determined using the indicator. Slippage might result in greater
long-position entrance prices

and lower short-position exit prices. 

To reduce the consequences of slippage, traders frequently use risk
management tactics like as establishing stop-loss and take-profit
levels, placing limit orders, and trading during periods of greater
liquidity. Making wise trading selections by testing the approach with a
realistic slippage model and keeping an eye on slippage in real time is
a way to mitigate the

effects of slippage.

Below table is a comparison of limit order types and market order types
under Fibonacci

Retracement and TMA strategy

<img src="/mnt/data/readme_package/media/media/image5.png"
style="width:5.44526in;height:1.12174in" />
