The tool contains several examples of e3value models. In this tutorial,  we will use the flat-rate service provision as a running example. A flat rate, also referred to as a flat fee or a linear rate, is a pricing structure that charges a single fixed fee for a service, regardless of usage (https://en.wikipedia.org/wiki/Flat_rate).

A simple value model of a flat-rate telephony contract can be found under the "Examples" menu.

## Step 1: Construct a value model
An _e3value_ model represents how actors exchange value  (in terms of services, products, money, etc.) in an ideal world during a period of time called the contract period. For example, the "flat-rate" example model may represent the way actors exchange services during a period of one month. An _e3value_ model assumes that all actors trust each other and all transactions occur as specified. It consists of several basic elements: 
* **Actors** are profit-loss responsible entities, such as organizations, customers and intermediaries. In the "flat-rate" example, “Provider A”, “Provider B”, “User A” and “User B” are actors.
* **Value objects** are things of economic value, such as money, services, products, knowledge or experiences. In the flat-rate example, “Subscription for one month”, “Subscription fee”, ‘’IMSI”3, “Call”, “Interconnection fee”, “Interconnection”‘ are all value objects. 
* **Value transfers** are transfers of value objects, such as a payment or the delivery of a service. In the flaat-rate example, all the lines between two actors are value transfers. 
* **Economic transactions** are transactional groups of two or more (reciprocal) value transfers. In the flat-rate example, there are several such groups. E.g. “Subsscription fee” in exchange for “Subscription for one month” and “IMSI” in exchange for “Call”. Transactionality here means atomicity: if one transfer in a transaction occurs, all of them occur. In the subsequent e3fraud assessment  (Step 2), transactionality may be broken, because one actor may not deliver the value that is expected of it. In e3value , however, transactionality is maintained 
* **Dependency paths** are chains of economic transactions. In the flat rate example, there are two dependency paths: one for the subscription and one for the calling. Dependency paths do not represent processes. They merely indicate that in the contract period, a consumer need triggers a certain combination of economic transactions, without saying when or how these transactions are performed. This is sufficient for doing profitability computations. 
* **Consumer needs** trigger a chain of economic transactions. In the flat-rate example, “purchase” and “Call” are such needs. 

Monetary values should also be attached to relevant value object and an occurrence rate (per contractual period) should be attached to consumer needs, by right-clicking and editing the respective property. Together, these numbers will be used to estimate the financial result of each actor per contractual period.

Profitability and net present value analyses can be ran on an _e3value_ model (both available in the Tools menu).
After the business model is fully understood, the next step is assess the risk(s) that not all actors behave as expected.

## Step 2: Run a profitability analysis
By running a Profitability analysis (from the Tools tab), one can visualize profitability of model across a given occurrence range of a selected need for each actor.