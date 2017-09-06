As noted previously, both the ```get_metabolites()``` and ```mass_search()``` methods returns a list of ```Metabolite``` objects. If you already know the InChIKey of the metabolite you're interested in - it is possible to instantiate a ```Metabolite``` instantly using the ```from_inchikey``` method.

```python
from dimedbpy import Metabolite

metabolite = Metabolite.from_inchikey("DOUMFZQKYFQNTF-WUTVXBCWSA-N")
```

## Attributes

* **name**: 
* **synonyms**:
* **systematic_name**:
* **smiles**:
* **molecular_formula**:
* **inchi**:
* **clogP**:
* **polar_surface_area**:

## Dictionary interface

For ease of access, ```Metabolite``` contains a  ```_record``` property which represents a Python dictionary that contains all of the data about the Metabolite. Moreover, the ```to_dict()``` class method returns a simplified dictionary representation of the aforementioned data. Through this method it is also possible to list the desired properties to obtain, for example:

```python
from dimedbpy import Metabolite

metabolite = Metabolite.from_inchikey("DOUMFZQKYFQNTF-WUTVXBCWSA-N")
metabolite.to_dict(properties=["Name", "Synonyms", "Molecular Formula"])
```