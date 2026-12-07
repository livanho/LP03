# Learning Practice: Black-Box Testing, Part 1

**Application under test:** North Vacation Booking (reservation requirements)
**Technique:** Equivalence partitioning (black-box; no application code was viewed)

## Requirements Under Test

- A reservation must be between 1 and 31 nights, inclusive.
- A reservation must include between 1 and 12 guests, inclusive.
- The reservation costs $200 per night.
- Every valid reservation includes a one-time $50 cleaning fee.
- Each guest over five costs an additional $25 per night.
- The check-in date must be before the checkout date.
- Number of nights = `checkout date - check-in date`. The checkout date is not a reserved night.
- Every night in the requested date range must be available.
- Invalid reservation information raises a `ValueError`. An unavailable reservation raises an `UnavailableError`.

**Pricing formula used for expected results:**

```
total = (nights × $200) + (max(0, guests − 5) × $25 × nights) + $50 cleaning fee
```

---

## Step 1: Identify the Equivalence Partitions

### 1. Test classifications

| Classification              | What is tested                                                                   |
| --------------------------- | -------------------------------------------------------------------------------- |
| Number of nights            | Calculated value: `checkout − check-in`; must be 1–31                            |
| Number of guests            | Input: must be 1–12; guests over 5 add $25 per guest, per night                  |
| Check-in and checkout dates | Input: check-in must be before checkout; checkout is not a reserved night        |
| Availability                | Condition: every reserved night (check-in through the night before checkout) must be open |

### 2–4. Ranges, partitions, and representative values

| Classification   | Partition                         | Range or Condition                                   | Representative value                         |
| ---------------- | --------------------------------- | ---------------------------------------------------- | -------------------------------------------- |
| Number of nights | Invalid low                       | Fewer than 1 night (0 or negative)                   | 0 nights                                     |
| Number of nights | Valid                             | 1–31 nights                                          | 5 nights                                     |
| Number of nights | Invalid high                      | More than 31 nights                                  | 40 nights                                    |
| Number of guests | Invalid low                       | Fewer than 1 guest                                   | 0 guests                                     |
| Number of guests | Valid, standard rate              | 1–5 guests                                           | 3 guests                                     |
| Number of guests | Valid, additional fee             | 6–12 guests                                          | 8 guests                                     |
| Number of guests | Invalid high                      | More than 12 guests                                  | 15 guests                                    |
| Dates            | Valid                             | Check-in is before checkout                          | 2027-06-10 → 2027-06-17                      |
| Dates            | Invalid, same day                 | Check-in equals checkout                             | 2027-06-10 → 2027-06-10                      |
| Dates            | Invalid, reversed                 | Check-in is after checkout                           | 2027-06-17 → 2027-06-10                      |
| Availability     | Valid, all nights available       | Every reserved night is open                         | 2027-07-01 → 2027-07-04, nothing booked      |
| Availability     | Valid, only checkout date booked  | All reserved nights open; checkout date is booked    | 2027-07-01 → 2027-07-04, 07-04 booked        |
| Availability     | Invalid, some nights unavailable  | At least one, but not all, reserved nights booked    | 2027-07-01 → 2027-07-04, 07-02 booked        |
| Availability     | Invalid, all nights unavailable   | Every reserved night is booked                       | 2027-07-01 → 2027-07-04, 07-01 to 07-03 booked |

> **Note:** The "Invalid low" nights partition can only be reached through the dates (check-in on or after checkout), so it overlaps with the invalid date partitions. It is kept as its own partition because the 1–31 nights rule is a separate requirement.

---

## Step 2: Equivalence Partition Tables

### Number of nights

| Classification   | Partition    | Range or Condition         | Expected Result                                              |
| ---------------- | ------------ | -------------------------- | ------------------------------------------------------------ |
| Number of nights | Invalid low  | Fewer than 1 night         | `ValueError`                                                 |
| Number of nights | Valid        | 1–31 nights                | Reservation accepted; charged $200 per night + $50 cleaning fee |
| Number of nights | Invalid high | More than 31 nights        | `ValueError`                                                 |

### Number of guests

| Classification   | Partition             | Range or Condition  | Expected Result                                         |
| ---------------- | --------------------- | ------------------- | ------------------------------------------------------- |
| Number of guests | Invalid low           | Fewer than 1 guest  | `ValueError`                                            |
| Number of guests | Valid, standard rate  | 1–5 guests          | Reservation accepted; no additional guest fee           |
| Number of guests | Valid, additional fee | 6–12 guests         | Reservation accepted; additional $25 per guest over 5, per night |
| Number of guests | Invalid high          | More than 12 guests | `ValueError`                                            |

### Check-in and checkout dates

| Classification | Partition         | Range or Condition          | Expected Result                                                                 |
| -------------- | ----------------- | --------------------------- | ------------------------------------------------------------------------------- |
| Dates          | Valid             | Check-in is before checkout | Reservation accepted; nights = checkout − check-in; checkout date is not reserved |
| Dates          | Invalid, same day | Check-in equals checkout    | `ValueError`                                                                    |
| Dates          | Invalid, reversed | Check-in is after checkout  | `ValueError`                                                                    |

### Availability

| Classification | Partition                        | Range or Condition                                  | Expected Result                                         |
| -------------- | -------------------------------- | --------------------------------------------------- | ------------------------------------------------------- |
| Availability   | Valid, all nights available      | Every reserved night is open                        | Reservation accepted                                    |
| Availability   | Valid, only checkout date booked | Reserved nights open; checkout date already booked  | Reservation accepted (checkout date is not a reserved night) |
| Availability   | Invalid, some nights unavailable | At least one, but not all, reserved nights booked   | `UnavailableError`                                      |
| Availability   | Invalid, all nights unavailable  | Every reserved night is booked                      | `UnavailableError`                                      |

---

## Step 3: Test Cases

Each test case changes only one classification. All other inputs are valid, and all requested nights are available unless stated otherwise.

### Number of nights

#### TC01: Invalid Low Number of Nights

- **Classification:** Number of nights
- **Partition:** Invalid low
- **Input:** Check-in `2027-03-10`, checkout `2027-03-10` (0 nights), `3` guests, dates available
- **Expected Result:** `ValueError` is raised; no reservation is created.

#### TC02: Valid Number of Nights

- **Classification:** Number of nights
- **Partition:** Valid
- **Input:** Check-in `2027-03-01`, checkout `2027-03-06` (5 nights), `3` guests, dates available
- **Expected Result:** Reservation accepted. Total = 5 × $200 + $50 = **$1,050**.

#### TC03: Invalid High Number of Nights

- **Classification:** Number of nights
- **Partition:** Invalid high
- **Input:** Check-in `2027-03-01`, checkout `2027-04-10` (40 nights), `3` guests, dates available
- **Expected Result:** `ValueError` is raised; no reservation is created.

### Number of guests

#### TC04: Invalid Low Number of Guests

- **Classification:** Number of guests
- **Partition:** Invalid low
- **Input:** `0` guests, check-in `2027-03-01`, checkout `2027-03-05` (4 nights), dates available
- **Expected Result:** `ValueError` is raised; no reservation is created.

#### TC05: Valid Standard Number of Guests

- **Classification:** Number of guests
- **Partition:** Valid, standard rate
- **Input:** `3` guests, check-in `2027-03-01`, checkout `2027-03-05` (4 nights), dates available
- **Expected Result:** Reservation accepted with no additional guest fee. Total = 4 × $200 + $50 = **$850**.

#### TC06: Valid Number of Guests with Additional Fee

- **Classification:** Number of guests
- **Partition:** Valid, additional fee
- **Input:** `8` guests, check-in `2027-03-01`, checkout `2027-03-05` (4 nights), dates available
- **Expected Result:** Reservation accepted. 3 guests over five × $25 × 4 nights = $300 extra. Total = $800 + $300 + $50 = **$1,150**.

#### TC07: Invalid High Number of Guests

- **Classification:** Number of guests
- **Partition:** Invalid high
- **Input:** `15` guests, check-in `2027-03-01`, checkout `2027-03-05` (4 nights), dates available
- **Expected Result:** `ValueError` is raised; no reservation is created.

### Check-in and checkout dates

#### TC08: Valid Date Range

- **Classification:** Check-in and checkout dates
- **Partition:** Valid
- **Input:** Check-in `2027-06-10`, checkout `2027-06-17`, `2` guests, dates available
- **Expected Result:** Reservation accepted for 7 nights (June 10–16); June 17 is not reserved. Total = 7 × $200 + $50 = **$1,450**.

#### TC09: Check-in Equals Checkout

- **Classification:** Check-in and checkout dates
- **Partition:** Invalid, same day
- **Input:** Check-in `2027-06-10`, checkout `2027-06-10`, `2` guests
- **Expected Result:** `ValueError` is raised; no reservation is created.

#### TC10: Check-in After Checkout

- **Classification:** Check-in and checkout dates
- **Partition:** Invalid, reversed
- **Input:** Check-in `2027-06-17`, checkout `2027-06-10`, `2` guests
- **Expected Result:** `ValueError` is raised; no reservation is created.

### Availability

#### TC11: All Nights Available

- **Classification:** Availability
- **Partition:** Valid, all nights available
- **Input:** Check-in `2027-07-01`, checkout `2027-07-04` (3 nights), `6` guests; no existing bookings from July 1–4
- **Expected Result:** Reservation accepted for July 1–3. 1 guest over five × $25 × 3 nights = $75 extra. Total = $600 + $75 + $50 = **$725**.

#### TC12: Only the Checkout Date Is Booked

- **Classification:** Availability
- **Partition:** Valid, only checkout date booked
- **Input:** Check-in `2027-07-01`, checkout `2027-07-04` (3 nights), `2` guests; another reservation already starts on `2027-07-04`
- **Expected Result:** Reservation accepted, because July 4 is not a reserved night. Total = 3 × $200 + $50 = **$650**.

#### TC13: Some Nights Unavailable

- **Classification:** Availability
- **Partition:** Invalid, some nights unavailable
- **Input:** Check-in `2027-07-01`, checkout `2027-07-04`, `2` guests; the night of `2027-07-02` is already booked
- **Expected Result:** `UnavailableError` is raised; no reservation is created.

#### TC14: All Nights Unavailable

- **Classification:** Availability
- **Partition:** Invalid, all nights unavailable
- **Input:** Check-in `2027-07-01`, checkout `2027-07-04`, `2` guests; the nights of `2027-07-01` through `2027-07-03` are already booked
- **Expected Result:** `UnavailableError` is raised; no reservation is created.

---

## Test-Case Summary

| ID   | Classification | Partition                        | Input (summary)                              | Expected Result      |
| ---- | -------------- | -------------------------------- | -------------------------------------------- | -------------------- |
| TC01 | Nights         | Invalid low                      | 03-10 → 03-10 (0 nights), 3 guests           | `ValueError`         |
| TC02 | Nights         | Valid                            | 03-01 → 03-06 (5 nights), 3 guests           | Accepted, $1,050     |
| TC03 | Nights         | Invalid high                     | 03-01 → 04-10 (40 nights), 3 guests          | `ValueError`         |
| TC04 | Guests         | Invalid low                      | 0 guests, 4 nights                           | `ValueError`         |
| TC05 | Guests         | Valid, standard rate             | 3 guests, 4 nights                           | Accepted, $850       |
| TC06 | Guests         | Valid, additional fee            | 8 guests, 4 nights                           | Accepted, $1,150     |
| TC07 | Guests         | Invalid high                     | 15 guests, 4 nights                          | `ValueError`         |
| TC08 | Dates          | Valid                            | 06-10 → 06-17, 2 guests                      | Accepted, $1,450     |
| TC09 | Dates          | Invalid, same day                | 06-10 → 06-10                                | `ValueError`         |
| TC10 | Dates          | Invalid, reversed                | 06-17 → 06-10                                | `ValueError`         |
| TC11 | Availability   | Valid, all nights available      | 07-01 → 07-04, 6 guests, nothing booked      | Accepted, $725       |
| TC12 | Availability   | Valid, only checkout date booked | 07-01 → 07-04, 2 guests, 07-04 booked        | Accepted, $650       |
| TC13 | Availability   | Invalid, some nights unavailable | 07-01 → 07-04, 07-02 booked                  | `UnavailableError`   |
| TC14 | Availability   | Invalid, all nights unavailable  | 07-01 → 07-04, 07-01 to 07-03 booked         | `UnavailableError`   |

---

## How Equivalence Partitioning Reduces the Number of Tests

Testing every possible input is not practical: there are 31 valid night counts, 12 valid guest counts, and an unlimited number of date combinations and booking patterns. Equivalence partitioning groups inputs that the application should handle the same way. For example, 2 guests and 4 guests both get the standard rate, so if one passes, the other is expected to pass too. Testing one representative value per partition gives 14 test cases that cover every rule in the requirements, including each error type and each pricing rule, instead of hundreds of near-duplicate tests.

## Citation

GeeksforGeeks. (2026, July 3). _Equivalence partitioning method_. https://www.geeksforgeeks.org/software-engineering/equivalence-partitioning-method/

## AI Transparency

AI (Claude) was used to help draft the partition tables and test cases. I reviewed the work against the requirements.
