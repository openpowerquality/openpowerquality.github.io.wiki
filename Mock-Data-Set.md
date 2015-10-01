### 0.1 - initial mock data set (time period, two months 07/30/15 01:00:00 to 09/30/15 01:00:00)

* [Download](https://drive.google.com/file/d/0B61YqR4iGpb2dXR4blBTOTdZZ1U/view?usp=sharing)
* [Source](https://github.com/openpowerquality/opqhub2/tree/master/mongo/mock)

1. Create 30 `box` documents
  * With `device_id` = 0 <= `device_id` < 30
  * With `secret_key` = "secret[device_id]" 
  * With random valid `access_modifier`s (see [here](https://github.com/openpowerquality/openpowerquality.github.io/wiki/OPQ-Data-Architecture#access-modifiers)) 

2. Create 10 `opq_user` documents
  * With `email` = "[a..j]@a.com"

3. For each `box`, choose a random owner

4. For each `opq_user`, choose randomly other boxes to subscribe to that that user doesn't already own
  * Check `access_modifier`s of said box, if it's `PUBLIC`, then subscribe
  * If it's `SUBSCRIBE`, send a `subscription_request`
  * Provide a random status for `subscription_request`. One of `PENDING`, `APPROVED`, or `DENIED`
  * If the `subscription_request` is approved, go ahead and subscribe
  * If the `subscription_request` is pending or denied, do not subscribe

5. For each device, generate 50-150 events over time period
  * Each event for that device will take place after device was created
  * Events will be sorted by timestamp for each device when inserted into device document


