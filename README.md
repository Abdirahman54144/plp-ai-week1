# plp-ai-week1
part A
# AI Use-Case Brief: Livestock Market Price & Demand Forecasting

- The problem: Pastoralists, livestock traders, and local markets in arid and semi-arid regions (such as Garissa and surrounding markets) face sharp price volatility and limited market transparency, which affects both household incomes and fair trading.
- The prediction: Predict the expected market price range (and short-term demand level) of livestock based on species/breed, age, weight, body condition, season, and market location.
- The data: Historical livestock auction records, county/market price bulletins, seasonal rainfall/drought indicators, and transport cost logs (collected from ministry/NGO market monitors, cooperative registries, and anonymized trader logs).
- The paradigm: Supervised learning (**regression** for predicting price, and optionally **classification** for demand tiers like low/medium/high), because we have historical inputs paired with known market outcomes.
- The risks: Data bias or missing records from remote markets could produce unfair or inaccurate price estimates, potentially disadvantaging small-scale sellers if used without human verification.
