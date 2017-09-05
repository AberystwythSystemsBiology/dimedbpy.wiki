dimedbpy provides a way to interact with the [DIMEdb](http://dimedb.ibers.aber.ac.uk) web service using the Python programming language.

Here's an example of how to search for a metabolite by name:

```python
import dimedbpy
metabolites = dimedbpy.get_metabolites("name", "Caffeine")
for metabolite in metabolites:
    print metabolite.name
```

The query is dealt with entirely through DIMEdb, allowing for full programmitc access to all available data.

## Features

## Links

## User guide

## API Documentation