#### GET Associate API

- Reads associate data from cache, if present returns data from cache
- If not found in cache, reads from database
- Updates the cache with associate data in an asynchronous thread
- Returns associate data

We're using a simple python dictionary based inmemory cache for this implementation. Every cache item will be invalidated at the server midnight. We can assume we have enough storage in cache and storing data is not a challenge.
If associate data is not present in database & cache, it MUST return with 404 response code and no data.

A sample successful response looks like below

```json
{
  "name": "A1",
  "supervisor": "Sup1",
  "slot_start_time": "2025-12-05 09:33:13+00:00",
  "slot_end_time": "2025-12-05 15:33:31+00:00",
  "hourly_pay": "5.00"
}
```

#### Update Supervisor flow

- Request Supervisor Change API: Associate can request supervisor change in this API. An associate cannot raise another request until one request has reached it's terminal status. Terminal status means it's either DECLINED by any of the approvers, or APPROVED by both the approvers. Associate cannot raise another request if the associate has any request which is created or updated today (a FORBIDDEN response should be given).

- Update Supervisor Change Request API: The current supervisor of the associate can approve/decline the request raised by it's associates. This might take upto 1 day to reflect in the get associate API as this API doesn't update the inmemory cache. If a request is already approved/declined by a supervisor, then it cannot be modified again by the same supervisor (a Conflict response should be given)

#### Features

- StoreAssociate can check in and check out in the store. When an associate checks in the store, associate will be marked as checked in (is_checked_in attribute will be updated to True). When checked out, the flag will go false.
- For the first checkin of the day, if the associate is more late than 30 minutes from the slot_start_time, a prorated loss of pay will be incurred for the day based on number of minutes of delay from the slot_start_time.
- For the last checkout of the day, if the associate checks out earlier than 30 minutes of slot_end_time, a prorated loss of pay will be incurred for the day based on number of minutes.
- However, an associate can request a timeoff, and the immediate supervisor can approve the timeoff request which will be valid for a particular day. If an associate has an approved timeoff for a day, loss of pay will not be incurred for that associate. This is a special use case.
- A StoreAssociate can only raise one timeoff request for a particular date. However, there is no restriction on how much request user can raise in a timeframe as long as they are for different days. It can be assumed that a user slot_start_time and slot_end_time falls under the same day with respect to the server timezone.
- Supervisors can approve timeoff requests raised by StoreAssociates which belongs to their approval category. A supervisor cannot approve another supervisor's approval request.
- Once a timeoff request is approved/declined, no modification can be made to that specific request, even by Supervisors.
