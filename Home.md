# Basic Workflow
***

#### STEP 0: Import python library

```
sudo pip install git+https://github.com/vmavromatis/hotel-api-sdk-python.git --upgrade

```
***
#### STEP 1: Choose ONE of the following operations to search for a hotel.

- 1 [Availability Request using hotels list (RECOMMENDED)](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Availability-RQ-(hotels))
- 2 [Availability Request by destination](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Availability-RQ-(geolocation))
- 3 [Availability Request by destination](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Availability-RQ-(destination)-%5BNot-activated-by-default%5D)

Save the `rate_key` of the room that you desire to book in a variable. Note the `rate_type` for Step 2 and `payment_type` for Step 3.
***
#### STEP 2 (OPTIONAL): If the ratekey from step 1 was of rateType _RECHECK_ perform the following operation.
[Checkrates Request](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Checkrates-RQ)
***
#### STEP 3: Book the hotel with the ratekey you got from above. Depending on the `payment_type` do ONE of the two:
- 1 [Booking Request - AT_WEB](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Booking-RQ-(AT_WEB))
- 2 Booking Request - AT_HOTEL TODO
***
