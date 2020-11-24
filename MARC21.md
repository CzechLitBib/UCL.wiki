MARC21

<pre>from pymarc import MARCWriter`

writer = MARCWriter(open('file.dat','wb'))
writer.write(record)
writer.close()</pre>