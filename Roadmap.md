Missing bits:

* Plot with & without numba and warmup for both algorithms, to explain the advantages of numba and its limitations
* numba: Python vs LLVM IR code for a simple function
  - Already explained in great detail at http://numba.pydata.org/numba-doc/0.24.0/developer/architecture.html
* BMW-Vallado algotihm Python vs. Fortran: cases / sec
  - Almost done from https://github.com/poliastro/poliastro/blob/master/examples/Quickly%20solving%20Kepler's%20Problem%20in%20Python%20using%20numba.ipynb but need to redo the plots and the data. If the results between the wrapped Fortran version and a standalone program are very different, include them too.
* Izzo algorithm Python vs. Fortran: cases / sec
* f2py example
  - Get inspiration from these course notes http://www.ucs.cam.ac.uk/docs/course-notes/unix-courses/archived/archived-python-courses/pythonfortran and from poliastro 0.2 https://github.com/poliastro/poliastro/tree/0.2.x/poliastro/src
* Complete C/C++ extension examples
* Conclusions
* Finish slides

### Benchmark plotting

```python
import json
import pandas as pd
import glob
import os.path

import matplotlib.pyplot as plt
import seaborn as sns

res = {}
for fname in glob.glob(os.path.join(".benchmarks", "Windows-CPython-3.5-64bit", "*.json")):
    with open(fname, 'r') as fh:
        data = json.load(fh)
        # http://stackoverflow.com/a/19736406/554319
        res[fname] = {b['name']: pd.Series(b['stats']['data']) * 1e6 for b in data['benchmarks']}

sns.set(style="whitegrid", font="Computer Modern Roman")

# This is a plot of all tests, for a given run, yay!
df = pd.DataFrame(res[fname])
sns.boxplot(df, showfliers=False, palette="PuBuGn_d")  # Last filename
sns.despine(offset=10, trim=True)

plt.show()

# Let's try to reproduce the pytest-benchmark plot of the fourth test for all runs
df = pd.DataFrame({fname: run['test_sum2d[sum1]'] for fname, run in res.items()})
df.columns = ["Run %d" % (nn + 1) for nn in range(len(res))]
ax = sns.boxplot(df, showfliers=False, palette="PuBuGn_d")
sns.despine(offset=10, trim=True)

ax.set(xlabel='Runs', ylabel='Time ($\mu s$)')
plt.gcf().autofmt_xdate()
plt.gcf().savefig("benchmark.png")
plt.show()
``` 

![Similar to what pytest-benchmark does](http://i.imgur.com/wzN5is9.png)