The goal of the analytics engine is:
* Provide as much computational offloading from the trading bots as possible, by sharing first stage analysis that's common to all the bots. 
* Optimize the analytics in such a way that's beneficial to the bots strategies, depending on their unique market situations.
* The analytics don't necessarily need to be human readable, they are an interface between bots, for example an embedding vector
* Compress the raw data so it's less to process for the trading bots, honing in on useful data

Approach #1, fixed size analytics to embedding

[exchange] --..L2,OHLCV..--> [analytics_server] --..L2, OHLCV,TA,FDC,MD..--> ML model (marketmaker) --..embedding vector..--> [mmaker bot]
                                                                       |-->ML model (markettaker) --..embedding vector..--> [mtaker bot]
L2: level 2 market data
OHLCV: Open High, Low Close Volume
TA: Technical analysis indicators
FDC: Fxied depth chart
MD: Market data. things like marketcap, total volume, etc. Proides frame of reference, especially needed since we are using z-score differences rather than absolute values, you need frame of reference variables defined as ratios.

The analytics server will produce analytics that would be common to all the agents, in order to reduce computational complexity.
Also reducing complexity is using a fixed size window output for the analytics

This I see is the most computationally simple system, but it also has a lot of drawbacks. For example: if orders are outside the fixed depth chart window, then they simply won't be seen and counted with the agent, so we won't konw if that information was useful or not, it's just lost. This means we are simply ignoring all orders that are vastle outside the range of the current market 

Approach #2, variable size analytics to embedding

[exchange] --..L2,OHLCV..--> [analytics_server] --..L2, OHLCV,TA,FDC,MD..-->