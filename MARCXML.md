Zpracovani MARCXML.

Zobrazeni kodovaneho zaznamu:
<pre>
print(metadata.__str__().encode('utf-8'))
</pre>
IO
<pre>
from pymarc import marcxml

def validate(record):
	IDENT = record['001'].value()
	....

marcxml.map_xml(validate, 'data.xml')
</pre>
