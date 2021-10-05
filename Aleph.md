Aleph

URL:

https://aleph22.lib.cas.cz/F/?func=direct&doc_number=SYS&local_base=AV

Specialni pole:
<pre>
CAT = KAT
FMT = 990
LKR = 994
</pre>
Sekvencni Aleph:
<pre>
001379215 LDR   L ^^^^^naa^a22^^^^^4a^4500
001379215 FMT   L AN
001379215 001   L 001379215
001379215 003   L CZ^PrUCL
001379215 005   L 20161030194229.0
001379215 008   L 160406s1979^^^^xr^^^^^^^^^^^^|||^||cze^d
001379215 035   L $$a(ISIS-B70-MFN)334
001379215 035   L $$a(ISIS-B70-ID)790334
001379215 040   L $$aABB060$$bcze
001379215 080   L $$a885.0-93$$2MRF-sel
001379215 1001  L $$aSirovátka, Oldřich,$$d1925-1992$$7jk01111353$$4aut
001379215 24510 L $$aO hanáckých pohádkách /$$cOldřich Sirovátka, Marta Šrámková.
001379215 5202  L $$aDoslov.
</pre>
Python:
<pre>
with open('file.aleph', 'a') as aleph:
   # LEADER
   aleph.write(ident + ' LDR   L ' + record.leader.replace(' ', '^') + '\n')
   for F in record:
      if hasattr(F, 'indicators'):
      # REGULAR FIELD
          SUB=''
          for i in range(0, int(len(F.subfields))/2):
             SUB+='$$' + F.subfields[i*2] + F.subfields[i*2+1]
          aleph.write(ident + ' ' + F.tag + F.indicator1 + F.indicator2 + ' L ' + SUB + '\n')
      else:
      # SYSTEM FIELD
          aleph.write(ident + ' ' + F.tag + '   L ' + F.value().replace(' ','^') + '\n')
</pre>