As noted previously, both the ```get_metabolites()``` and ```mass_search()``` methods returns a list of ```Metabolite``` objects. If you already know the InChIKey of the metabolite you're interested in it is possible to instantiate a ```Metabolite``` instantly.

```python
from dimedbpy import Metabolite

metabolite = Metabolite.from_inchikey("DOUMFZQKYFQNTF-WUTVXBCWSA-N")
```

