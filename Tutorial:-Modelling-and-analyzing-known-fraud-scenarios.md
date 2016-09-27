This is useful for analysing more complex fraud scenarios, evaluating the financial impact of mitigation or countermeasures and conducting sensitivity analyses.

## Step 1: Create a new value model
An value model represents how actors exchange commercial services during a period of time called the contract period. 

An value model consists of several basic elements: 
* **Actors** are profit-loss responsible entities, such as organizations, customers and intermediaries. In the "flat-rate" example, “Provider A”, “Provider B”, “User A” and “User B” are actors.
* **Value objects** are things of economic value, such as money, services, products, knowledge or experiences. In the flat-rate example, “Subscription for one month”, “Subscription fee”, ‘’IMSI”3, “Call”, “Interconnection fee”, “Interconnection”‘ are all value objects. 
* **Value transfers** are transfers of value objects, such as a payment or the delivery of a service. In the flaat-rate example, all the lines between two actors are value transfers. 
* **Economic transactions** are transactional groups of two or more (reciprocal) value transfers. In the flat-rate example, there are several such groups. E.g. “Subsscription fee” in exchange for “Subscription for one month” and “IMSI” in exchange for “Call”. Transactionality here means atomicity: if one transfer in a transaction occurs, all of them occur. In the subsequent e3fraud assessment  (Step 2), transactionality may be broken, because one actor may not deliver the value that is expected of it. In e3value , however, transactionality is maintained 
* **Dependency paths** are chains of economic transactions. In the flat rate example, there are two dependency paths: one for the subscription and one for the calling. Dependency paths do not represent processes. They merely indicate that in the contract period, a consumer need triggers a certain combination of economic transactions, without saying when or how these transactions are performed. This is sufficient for doing profitability computations. 
* **Consumer needs** trigger a chain of economic transactions. In the flat-rate example, “purchase” and “Call” are such needs. 

Monetary values should also be attached to relevant value object and an occurrence rate (per contractual period) should be attached to consumer needs, by right-clicking and editing the respective property. Together, these numbers will be used to estimate the financial result of each actor per contractual period.

## Step 2: Attach fraud annotations
The following fraud annotations can be optionally added to a value model (thereby transforming it into a fraud model):
* _Value transfers which do not take place_ can be marked by right-clicking and will show as dashed lines.
* Transfers can be marked as _hidden_, via the right-click menu, and will appear as dotted lines.
* Actors can be marked as _colluding_. They will then act as a single actor, pooling their budgets. This is represented using red highlighting. In the top rated fraud scenario of the flat-rate example, User A and User B are colluding. 

These annotations are useful for differentiating between the expected (ideal) case and the fraudulent case.

## Step 3: Analyze the fraud model
By running a _Profitability analysis_ (from the Tools tab), one can visualize the financial effects of the fraud across a given _occurrence range_ of a selected _need_.
