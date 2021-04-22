### Survey Questions:

We are assuming your system has a "holding tank/queue" vs "source of truth" buckets for clinical data

1. Does the Client know if the data they wrote to is in a queue or in the "source of truth"?
2. If answer to 1 is "yes" so how does the the Client know if the data they wrote to is in a queue or in the "source of truth"?
  - [ ] different endpoints
  - [ ] other
3.  Does the Client know the status of the data they wrote to the queue (ie, is it notified if the data is moved from the "holding tank" to the "source of truth" or if it is rejected)?
4.  Who can access the data after writing it to the queue vs the source of truth?

Data Consumer|Queued data|Source of Truth data
---|---|---
client|yes/no|yes/no
provider|yes/no|yes/no
other services such as decision support|yes/no|yes/no

5. Can you share client app or invite client to demonstrate this on a future call?
