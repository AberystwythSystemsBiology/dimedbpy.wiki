dimedbpy provides a way to interact with the [DIMEdb](http://dimedb.ibers.aber.ac.uk) web service using the Python programming language.

Here's an example of how to search for a metabolite by name:

```python
import dimedbpy
metabolites = dimedbpy.get_metabolites("name", "Caffeine")
for metabolite in metabolites:
    print metabolite.name
```

The query is dealt with entirely through DIMEdb, allowing for full programmitc access to all available data.

## Links
* [DIMEdb](http://dimedb.ibers.aber.ac.uk)
* [DIMEdb Documentation](http://dimedb.ibers.aber.ac.uk/help/)

## License

Copyright 2017 Keiron O'Shea

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.