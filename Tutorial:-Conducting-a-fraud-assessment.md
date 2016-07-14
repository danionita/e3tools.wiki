The tool contains several examples of e3value models. In this tutorial,  we will use the flat-rate service provision as a running example. A flat rate, also referred to as a flat fee or a linear rate, is a pricing structure that charges a single fixed fee for a service, regardless of usage (https://en.wikipedia.org/wiki/Flat_rate).

A simple value model of a flat-rate telephony contract can be found under the "Examples" menu.

## Step 1: Create an e3value model
An e3value model represents how actors exchange commercial services in an ideal world during a period of time called the contract period. For example, the "flat-rate" example model may represent the way actors exchange services during a period of one month. 
An e3value model assumes that all actors trust each other and all transactions occur as specified. It consists of several basic elements: 
* **Actors** are profit-loss responsible entities, such as organizations, customers and intermediaries. In the "flat-rate" example, “Provider A”, “Provider B”, “User A” and “User B” are actors.
* **Value objects** are things of economic value, such as money, services, products, knowledge or experiences. In the flat-rate example, “Subscription for one month”, “Subscription fee”, ‘’IMSI”3, “Call”, “Interconnection fee”, “Interconnection”‘ are all value objects. 
* **Value transfers** are transfers of value objects, such as a payment or the delivery of a service. In the flaat-rate example, all the lines between two actors are value transfers. 
* **Economic transactions** are transactional groups of two or more (reciprocal) value transfers. In the flat-rate example, there are several such groups. E.g. “Subsscription fee” in exchange for “Subscription for one month” and “IMSI” in exchange for “Call”. Transactionality here means atomicity: if one transfer in a transaction occurs, all of them occur. In the subsequent e3fraud assessment  (Step 2), transactionality may be broken, because one actor may not deliver the value that is expected of it. In e3value , however, transactionality is maintained 
* **Dependency paths** are chains of economic transactions. In the flat rate example, there are two dependency paths: one for the subscription and one for the calling. Dependency paths do not represent processes. They merely indicate that in the contract period, a consumer need triggers a certain combination of economic transactions, without saying when or how these transactions are performed. This is sufficient for doing profitability computations. 
* **Consumer needs** trigger a chain of economic transactions. In the flat-rate example, “purchase” and “Call” are such needs. 
I addition, the user may attach a monetary value  to each value object and an associated occurrence rate (per contractual period) to consumer needs. Together, these numbers can be used to estimate the financial result of each actor per contractual period.

e3value models can be used to estimate whether a business model can be profitable under ideal circumstances of trusted actors. Profitability and net present value analyses can be ran on an e3vakue model (both available in the Tools menu).
After the business model is fully understood, the next step is assess the risk(s) that not all actors behave as expected.


** Step 2: Generate and compare fraud scenarios
Clicking the "Fraud Generation" button in the Tools menu will open up a new window and automatically load the current model as a basis for fraud assessment. The fraud assessment module is able to generate potential fraud scenarios based on this model and some fraud generation settings:
* The main actor represents the actor in the model whose point of view we are taking (I. E. The only trusted actor), also called the Target of Assessment or ToA. Selecting the main actor is needed to define the concept of hidden transactions, introduced below, and to assist with ranking the possible fraud models according to the potential loss for the ToA (further described in Section 2.3). In Figure 2, “Provider A” is the ToA.
* A need to be parameterized.  This is the need whose occurence range will be used on the x-axis of the profitability charts. Furthermore, the average gain or loss across this range is used as the basis for sorting on gain or loss.
* A occurence rate interval for the selected need. 

For this tutorial, launch the fraud generation module while having the "flat-rate" example open. Select "Provider A" as the main actor and the "Call" as the need to be parameterized. In the occurence range fields enter the estimated number of calls per month, e.g. 1-500. Finally, press the Generate button. 

A list of sub-ideal scenarios appear in the center of the window. These scenarios are combinations of potentially fraudulent deviations: hidden transactions, non-occurring transactions and collusions. A sub-ideal model may contain any number of hidden transactions and non-occurring transactions but only one collusion. The number of actors colluding is configurable. For more details on how scenarios are generated refer to the [in-depth description of the e3fraud module](https://github.com/danionita/e3tools/wiki/e3fraud-in-depth).

The list is sorted based on the settings in the right 
