# Bug Report

## 1. Timezone Parsing Bug
- **File:** `app/timeutils.py`
- **What it was:** `parse_input_datetime` stripped the UTC offset (`tzinfo`) from input datetimes without converting them to UTC time first, causing offset datetimes to be incorrectly stored as naive local-like times.
- **How it was fixed:** Updated the logic to first convert the datetime to UTC using `.astimezone(timezone.utc)` and then strip the `tzinfo`.

## 2. Token Revocation Check Bug
- **File:** `app/auth.py`
- **What it was:** `get_token_payload` checked if the user ID (`sub`) was in `_revoked_tokens` instead of the token ID (`jti`). Since `revoke_access_token` adds `jti` to the set, the revocation check never matched and revoked tokens could still be used.
- **How it was fixed:** Changed the check to verify if `payload.get("jti")` is in `_revoked_tokens`.

## 3. Duplicate Username Registration Bug
- **File:** `app/routers/auth.py`
- **What it was:** The `/auth/register` endpoint did not enforce unique usernames within an organization. If a duplicate username was provided, it simply returned the existing user details with a 200 OK instead of throwing an error.
- **How it was fixed:** Changed the logic to raise a `409 USERNAME_TAKEN` `AppError` if a user with the given username already exists.

## 4. Refresh Token Invalidating Bug
- **File:** `app/routers/auth.py`
- **What it was:** The `/auth/refresh` endpoint did not revoke the presented refresh token after issuing a new pair of tokens. This violated the business rule stating that refresh tokens are single-use.
- **How it was fixed:** Added a check to ensure the refresh token's `jti` isn't in `_revoked_tokens` and called `revoke_access_token(data)` to add the used refresh token to the revoked tokens list.

## 5. Double Booking Conflict Overlap Logic Bug
- **File:** `app/routers/bookings.py` (in `_has_conflict`)
- **What it was:** The time overlap condition used `<=` (`b.start_time <= end and start <= b.end_time`), which erroneously flagged back-to-back bookings (e.g., 2:00-3:00 and 3:00-4:00) as conflicts. 
- **How it was fixed:** Changed the comparison to `<` (`b.start_time < end and start < b.end_time`) to allow back-to-back bookings as per the business rules.

## 6. Refund Cancellation Percentage Bug
- **File:** `app/routers/bookings.py` (in `cancel_booking`)
- **What it was:** When calculating the refund percent for cancellations with less than 24 hours' notice, the code incorrectly set `refund_percent = 50` instead of `0`.
- **How it was fixed:** Updated the `else` branch in the refund calculation to set `refund_percent = 0`.

## 7. Refund Amount Rounding Bug
- **File:** `app/routers/bookings.py` (in `cancel_booking`)
- **What it was:** The refund amount calculation used Python's built-in `round()` function, which performs "banker's rounding" (round half to even). The business rule explicitly stated to round half-cents up.
- **How it was fixed:** Replaced `round()` with `math.floor(val + 0.5)` to correctly round half-cents up.

## 8. Export Multi-Tenancy Data Leak Bug
- **File:** `app/services/export.py`
- **What it was:** When an admin requested an export with `include_all=True` and a specific `room_id`, `generate_export` called `fetch_bookings_raw`, which fetched all bookings for the room without verifying that the room belonged to the caller's organization.
- **How it was fixed:** Replaced `fetch_bookings_raw(db, room_id)` with `_fetch_scoped(db, org_id, None, room_id)` to enforce the organization constraint correctly.

## 9. Deadlock in Notifications
- **File:** `app/services/notifications.py`
- **What it was:** The `notify_cancelled` function acquired `_audit_lock` and then `_email_lock`, whereas `notify_created` acquired them in the reverse order. If run concurrently, this leads to a deadlock.
- **How it was fixed:** Modified `notify_cancelled` to acquire the locks in the same order as `notify_created` (`_email_lock` first, then `_audit_lock`).

## 10. Concurrency Lost Updates and Race Conditions
- **Files:** `app/services/reference.py`, `app/services/ratelimit.py`, `app/services/stats.py`, `app/routers/bookings.py`
- **What it was:** Multiple services and the core booking endpoints featured deliberate brief pauses (`time.sleep`) during critical operations without thread safety. This led to lost updates (in stats tracking), duplicate reference codes, rate-limit bypassing, double bookings, quota bypasses, and double cancellations under concurrent load.
- **How it was fixed:** Introduced standard `threading.Lock()` usage around the critical state update blocks in:
  - `stats.py` (locking `_stats` modification)
  - `ratelimit.py` (locking `_buckets` modification)
  - `reference.py` (locking `_counter` increment)
  - `bookings.py` (global `_booking_lock` around `create_booking` and `cancel_booking` logic)
