### install pyspark
firstly install `python3`, `anaconda`, then open a jupyter notebook, 
```python
import sys
print(sys.executable) #/Users/kaiwei.wang/anaconda3/bin/python
``` 
Then in the terminal run:
```
/Users/kaiwei.wang/anaconda3/bin/python -m pip install pyspark
```
Then back in the notebook, input `import pyspark`, it should work.`pyspark.__version__` return the version

---