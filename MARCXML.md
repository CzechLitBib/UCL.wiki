Zpracovani MARCXML.

<pre>
from pymarc import marcxml

def validate(record):
	IDENT = record['001'].value()
	....

marcxml.map_xml(validate, 'data.xml')
</pre>
