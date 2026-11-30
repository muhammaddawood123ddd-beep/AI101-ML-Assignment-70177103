# Dataset: Concrete Compressive Strength (Task A2)

- **Source:** UCI Machine Learning Repository (ID 165)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Citation:** I-Cheng Yeh, "Modeling of strength of high-performance concrete using artificial neural networks," *Cement and Concrete Research*, vol. 28, no. 12, pp. 1797–1808, 1998.
- **License:** CC BY 4.0

## How to Download

Using Python (`ucimlrepo`):

```python
from ucimlrepo import fetch_ucirepo

concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```

Or download directly from the UCI repository page above and save into this `data/` directory (ignored by git).
