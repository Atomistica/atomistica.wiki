Atomistica's ASE interface exposes a simplified interface to the tight-binding module that can be used for calculations that do not require charge self-consistency. The parameter `width` determines the electronic temperature.

```python
from atomistica import TightBinding
...
c = TightBinding(width=0.01)
a.set_calculator(c)
...
```


