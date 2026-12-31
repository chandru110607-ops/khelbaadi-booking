# Task 2: Booking Engine Bug Fixes

## Test results (`npm test`, 39 tests)

| | Passing | Failing |
| --- | --- | --- |
| Before | 22 | 17 |
| After | 28 | 11 |

No test that passed before fails now. The 11 remaining failures are outside the three assigned complaints.

## Bug log

| # | Complaint | What the customer saw | Cause | What I changed | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | No 11 pm slot at Vijay Nagar on Saturday | `src/slots.js`, `openHours`: it always used `closes` (23:00) and ignored `lateClose` (24:00 on Friday and Saturday) | Use `lateClose.closes` on the late days | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | A Thursday 5 pm game was charged Rs 800 | `src/pricing.js`, `priceFor`: `hour > 17` left out 17:00 | Changed it to `hour >= 17` | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | A number with +91 was rejected | `src/phone.js`, `normalisePhone`: it removed only spaces | Remove spaces and hyphens, then a leading +91, 91 or 0 (rules, section 4) | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## Extra fix

| Complaint | What the customer saw | Cause | What I changed |
| --- | --- | --- | --- |
| C9 | A Rs 1,400 slot was shown as ₹140,000 | `public/format.js`, `formatRupees`: it printed paise as rupees | Divide by 100 and use Indian number grouping |

## Screenshots

| Problem | Before | After |
| --- | --- | --- |
| 11 pm slot (Sat 19 Dec) | ![before](docs/screenshots/before-1-saturday-11pm.png) | ![after](docs/screenshots/after-1-saturday-11pm.png) |
| 5 pm price (Thu 24 Dec) | ![before](docs/screenshots/before-2-thursday-5pm-price.png) | ![after](docs/screenshots/after-2-thursday-5pm-price.png) |
| +91 phone number | ![before](docs/screenshots/before-3-phone-plus91.png) | ![after](docs/screenshots/after-3-phone-plus91.png) |
