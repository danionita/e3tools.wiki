This is useful for analysing more complex fraud scenarios, evaluating the financial impact of mitigation or countermeasures and conducting sensitivity analyses.


## Step 1: Create an e3value model
Fraud assessment requires a value model of the networked business model being assessed. Please refer to [tutorial on constructing value models](https://github.com/danionita/e3tools/wiki/Tutorial:-Conducting-a-fraud-assessment-of-a-value-model) for a brief introduction to the main concepts and basic model editor functionality.

Profitability and net present value analyses can be ran on an e3value model (both available in the Tools menu). After the business model is fully understood, the next step is assess the risk(s) that not all actors behave as expected.

## Step 2: Attach fraud annotations
The following fraud annotations can be optionally added to a value model (thereby transforming it into a fraud model):
* _Value transfers which do not take place_ can be marked by right-clicking and will show as dashed lines.
* Transfers can be marked as _hidden_, via the right-click menu, and will appear as dotted lines.
* Actors can be marked as _colluding_. They will then act as a single actor, pooling their budgets. This is represented using red highlighting. In the top rated fraud scenario of the flat-rate example, User A and User B are colluding. 

These annotations are useful for differentiating between the expected (ideal) case and the fraudulent case.

## Step 3: Analyze the fraud model
By running a _Profitability analysis_ (from the Tools tab), one can visualize the financial effects of the fraud across a given _occurrence range_ of a selected _need_.
