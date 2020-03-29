# Introduction 
Purpose of this document is to outline how federated masjid ids are are going to work across multiple distributed systems that offer salah and Iqamah time. 

The team has discussed and decided to use Plus Code as a way to identify masjids. 

# Plus Code:

A plus code is like a street address for people or places that don't have one.

Plus codes give addresses to everyone, everywhere, allowing them to receive deliveries, access emergency services, register to vote, and are already improving peoples' lives.

A plus code address looks like a regular address, but with a short code where the street name and number would be. These addresses exist for any location, even for places where there are no roads.

For more information : https://plus.codes

# API Surface

All APIs should at minimum include Plus code in search result. In ideal case, the only externally way to identify a masjid is the Plus Code. Internally different systems may decide to have ids but they the API surface should only expose plus code

Example Plus codes:

5G5CV225%2BG
849WG2JR%2BG3