
Obecne testovaci pole:
<pre>
from pymarc import Field
from pymarc.record Record

record = Record()
</pre>
Leader:
<pre>
record.leader = '     nam a22     4i 4500'
</pre>
Controlni pole:
<pre>
field = Field(tag = '001', data='002524717')
record.add_ordered_field(field)
</pre>
Pole:
<pre>
field = Field(tag = '015', indicators = [' ',' '], subfields = ['a', 'cnb000000000'])
record.add_ordered_field(field)
</pre> 

