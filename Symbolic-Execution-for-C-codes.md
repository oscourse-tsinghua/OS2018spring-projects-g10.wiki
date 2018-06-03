```
>>> from execute import execute
>>> from util import *
>>> x = BitVec('x', 32)
>>> y = BitVec('y', 32)
>>> z = execute("add_0", [x, y], (32, 32))
>>> s = Solver()
>>> s.add(z == x)
>>> s.check()
>>> model = s.model()
>>> model.evaluate(x)
>>> model.evaluate(y)
```

Execute these lines in yggdrasil/yggdrasil.