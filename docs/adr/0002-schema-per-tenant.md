# Eén PostgreSQL-schema per tenant

Status: voorgesteld

Een tenant is een gemeente, geïdentificeerd door het OIN. Elke tenant krijgt een eigen PostgreSQL-schema voor volledige scheiding van data en instellingen. Schema's kunnen in dezelfde database samen staan en bij grote datasets naar een eigen database verhuizen, zonder wijziging in het datamodel. De tenant volgt altijd uit het OIN in het token, nooit uit de request-body.
