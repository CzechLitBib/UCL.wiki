MARC21

READ
<pre>from pymarc import MARCReader`

reader = MARCReader(file('file.mrc','rb'))

for record in reader:
   ...
reader.close()</pre>

WRITE
<pre>from pymarc import MARCWriter`

writer = MARCWriter(open('file.mrc','wb'))
writer.write(record)
writer.close()</pre>