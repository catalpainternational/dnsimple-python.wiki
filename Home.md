This repo created to work around issues encountered with dnsimple v2 API

## Un-paginate records
The source repo does not account for the pagination introduced in v2, which by default limits records returned to 30 (we have 180+). Avoids a case where ansible would try to create a new record and get an error because that same record already exists.

## Field changes
The API has a couple of different fields
result_type -> type
prio -> priority
