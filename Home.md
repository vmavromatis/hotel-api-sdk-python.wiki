## Basic Workflow
***

#### STEP 0: Import python library

```
sudo pip install git+https://github.com/vmavromatis/hotel-api-sdk-python.git --upgrade

```
***
#### STEP 1: Choose ONE of the following operations to search for a hotel.

- [Availability Request using hotels list (RECOMMENDED)](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Availability-RQ-(hotels))
- [Availability Request by geolocation](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Availability-RQ-(geolocation))
- [Availability Request by destination](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Availability-RQ-(destination)-%5BNot-activated-by-default%5D)

Save the `rate_key` of the room that you desire to book in a variable. Note the `rate_type` for Step 2 and `payment_type` for Step 3.
***
#### STEP 2 (OPTIONAL): If the ratekey from step 1 was of rateType _RECHECK_ perform the following operation.
- [Checkrates Request](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Checkrates-RQ)
***
#### STEP 3: Book the hotel with the ratekey you got from above. Depending on the `payment_type` do ONE of the two:
- [Booking Request - AT_WEB](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Booking-RQ-(AT_WEB))*
- [Booking Request - AT_HOTEL](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/Booking-RQ-(AT_HOTEL))**

_* Note that for this operation the API version used is 1.2_  
_** Note that for this operation the host path used is "https://api-secure.test.hotelbeds.com/hotel-api"_
***
## Post-Booking Operations

- [Booking Detail Request](https://github.com/vmavromatis/hotel-api-sdk-python/wiki/BookingDetail-RQ)
- Booking List Request
- Booking Change Request
- Booking Cancellation