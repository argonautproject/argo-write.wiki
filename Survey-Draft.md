### Survey Questions:

Many systems support a "review queue" vs "system of record" for clinical data.

1. Does the Client know if the data they wrote to a "review queue" vs "system of record"?
2. If answer to 1 is "yes", how does the the Client know if they wrote to a "review queue" or in the "system of record"?
  - [ ] different endpoints
  - [ ] other
3.  Does the Client know the status of the data they wrote to the "review queue" (ie, is it notified if the data is moved from the "holding tank" to the "system of record" or if it is rejected)?
4.  Who can access the data after writing it to the "review queue" vs "system of record"?

Data Consumer|Queued data|Source of Truth data
---|---|---
client|yes/no|yes/no
provider|yes/no|yes/no
other services such as decision support|yes/no|yes/no

5. Do you have any client app vendors we could invite to demonstrate this on a future call? (proprietary or FHIR API)
