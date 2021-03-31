
URL:

https://aleph.lib.cas.cz/OAI?verb=GetRecord&identifier=oai:aleph22.lib.cas.cz:KNA01-123456789&metadataPrefix=marcxml

Server:

https://aleph.lib.cas.cz/OAI

Identifikator zaznamu:

oai:aleph22.lib.cas.cz:KNA01-123456789

Zakladni kod:

<pre>
from oaipmh.client import Client
from oaipmh.metadata import MetadataRegistry
from pymarc import marcxml
from lxml.etree import tostring

def MarcXML(xml):
	handler = marcxml.XmlHandler()
	marcxml.parse_xml(StringIO.StringIO(tostring(xml, encoding='utf-8')), handler)
	return handler.records[0]

registry = MetadataRegistry()
registry.registerReader('marc21', MarcXML)

header, record, about = oai.getRecord(metadataPrefix='marc21', identifier=args.ident)

records = oai.listRecords(metadataPrefix='marc21', set=args.set, from_=args.from_date, until=args.until_date)

records = oai.listIdentifiers(metadataPrefix='marc21', set=args.set, from_=args.from_date, until=args.until_date)

records = oai.listSets()

records = oai.listMetadataFormats()
</pre>