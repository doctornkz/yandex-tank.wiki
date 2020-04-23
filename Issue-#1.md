```
Traceback (most recent call last):
   File "build/bdist.linux-x86_64/egg/netort/data_processing.py", line 39, in run
     for item in self.source:
   File "/usr/local/lib/python2.7/dist-packages/yandextank-1.12.8-py2.7.egg/yandextank/aggregator/aggregator.py", line 159, in __iter__
     for ts, chunk, rps in self.source:
   File "/usr/local/lib/python2.7/dist-packages/yandextank-1.12.8-py2.7.egg/yandextank/aggregator/chopper.py", line 22, in __iter__
     for chunk in self.source:
   File "/usr/local/lib/python2.7/dist-packages/yandextank-1.12.8-py2.7.egg/yandextank/aggregator/aggregator.py", line 130, in __iter__
     for chunk in self.source:
   File "/usr/local/lib/python2.7/dist-packages/yandextank-1.12.8-py2.7.egg/yandextank/plugins/JMeter/reader.py", line 200, in __iter__
     yield self._read_jtl_chunk(jtl)
   File "/usr/local/lib/python2.7/dist-packages/yandextank-1.12.8-py2.7.egg/yandextank/plugins/JMeter/reader.py", line 186, in _read_jtl_chunk
     df = string_to_df(ready_chunk)
   File "/usr/local/lib/python2.7/dist-packages/yandextank-1.12.8-py2.7.egg/yandextank/plugins/JMeter/reader.py", line 118, in string_to_df
     keep_default_na=False)
   File "/usr/local/lib/python2.7/dist-packages/pandas-0.24.2-py2.7-linux-x86_64.egg/pandas/io/parsers.py", line 702, in parser_f
     return _read(filepath_or_buffer, kwds)
   File "/usr/local/lib/python2.7/dist-packages/pandas-0.24.2-py2.7-linux-x86_64.egg/pandas/io/parsers.py", line 435, in _read
     data = parser.read(nrows)
   File "/usr/local/lib/python2.7/dist-packages/pandas-0.24.2-py2.7-linux-x86_64.egg/pandas/io/parsers.py", line 1139, in read
     ret = self._engine.read(nrows)
   File "/usr/local/lib/python2.7/dist-packages/pandas-0.24.2-py2.7-linux-x86_64.egg/pandas/io/parsers.py", line 1995, in read
     data = self._reader.read(nrows)
```