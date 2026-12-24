# Backend - Customer Login and Signup

> Follows the core idea and core rules in [00-overview.md](../00-overview.md).
> Frontend side: [frontend/01-customer-auth.md](../frontend/01-customer-auth.md).

## Requirements (confirmed)

1. A customer can start with **Google** or with a **phone number and OTP**.
2. A **phone number verified by OTP is mandatory** for every customer, including Google users.
3. We ask for **email, and the customer can skip it**.
4. Guests can **browse and add to cart** without logging in; login is required at checkout.
5. This covers normal customers only. Reseller and staff login is a separate design.

There are no passwords. Every number, limit and library choice below is **Proposed** until approved.

## Main design decisions

| Decision | Reason |
|---|---|
| Create the user **only after** the phone OTP succeeds | No half-finished accounts without a phone |
| Keep unfinished signups in `auth_flows` | A Google user who has not verified a phone is not logged in |
| Identify a Google account by its `sub` value, not by email | Email can change; `sub` does not |
| Never link accounts because emails match | Prevents account takeover |
| Use random session tokens stored as hashes, not JWTs | Logout and blocking work immediately |
| Generate OTPs ourselves; the provider only delivers the SMS | Easy to change provider |

## Flow

```mermaid
flowchart TB
    start{How does the customer start?}
    start -->|Phone| phone[Enter phone]
    start -->|Google| google[Verify Google ID token]
    google --> known{Google account known?}
    known -->|Yes| session[Create session]
    known -->|No| pending[Save pending flow, no login yet]
    pending --> phone
    phone --> otp[Send and verify OTP]
    otp --> exists{Phone has an account?}
    exists -->|No| create[Create user, link Google if used]
    create --> session
    exists -->|Yes, phone flow| session
    exists -->|Yes, Google flow| other{Account has another Google linked?}
    other -->|Yes| notice[Do not link, tell customer]
    notice --> session
    other -->|No| confirm[Ask to link Google]
    confirm -->|Yes| link[Link Google]
    confirm -->|No| session
    link --> session
    session --> email{Email missing and not skipped?}
    email -->|Yes| ask[Ask for email, can skip]
    email -->|No| done[Done]
    ask --> done
```

A Google user's email comes from Google, so they are not asked again. If that verified email already belongs to another customer, leave the email empty and continue.

## Database tables

```mermaid
erDiagram
    USERS ||--o{ AUTH_IDENTITIES : "signs in with"
    USERS ||--o{ USER_SESSIONS : has
    USERS ||--o{ EMAIL_VERIFICATIONS : verifies
    USERS |o--o{ AUTH_FLOWS : "matched in"
    AUTH_FLOWS ||--o{ OTP_CHALLENGES : sends
    USERS |o--o{ AUTH_EVENTS : records
```

| Table | Purpose |
|---|---|
| `users` | The customer |
| `auth_identities` | Linked Google account |
| `auth_flows` | Login or signup in progress |
| `otp_challenges` | Each OTP sent |
| `user_sessions` | Logged-in devices |
| `email_verifications` | Email confirmation links |
| `auth_events` | Security history |

```sql
CREATE TABLE users (
    id                      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    phone_e164              varchar(16) UNIQUE,
    phone_verified_at       timestamptz,
    email                   varchar(254),
    email_verified_at       timestamptz,
    email_prompt_skipped_at timestamptz,
    full_name               varchar(120),
    status                  varchar(16) NOT NULL DEFAULT 'active'
                            CHECK (status IN ('active', 'blocked', 'deleted')),
    created_at              timestamptz NOT NULL DEFAULT now(),
    updated_at              timestamptz NOT NULL DEFAULT now(),
    -- Verified phone is mandatory. Only a deleted, anonymised user may have none.
    CONSTRAINT users_verified_phone_required CHECK (
        status = 'deleted'
        OR (phone_e164 IS NOT NULL AND phone_verified_at IS NOT NULL)
    )
);
-- An unverified email must not stop its real owner from using it.
CREATE UNIQUE INDEX users_verified_email_unique
    ON users (lower(email)) WHERE email_verified_at IS NOT NULL;

CREATE TABLE auth_identities (
    id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id          uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    provider         varchar(20) NOT NULL CHECK (provider IN ('google')),
    provider_subject varchar(255) NOT NULL,
    created_at       timestamptz NOT NULL DEFAULT now(),
    last_used_at     timestamptz,
    UNIQUE (provider, provider_subject),
    UNIQUE (user_id, provider)
);

CREATE TABLE auth_flows (
    id                    uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    token_hash            bytea NOT NULL UNIQUE,
    method                varchar(10) NOT NULL CHECK (method IN ('phone', 'google')),
    step                  varchar(20) NOT NULL CHECK (step IN (
                              'google_pending', 'phone_required', 'otp_sent',
                              'confirm_link', 'completed', 'cancelled')),
    google_nonce_hash     bytea,
    google_subject        varchar(255),
    google_email          varchar(254),
    google_email_verified boolean NOT NULL DEFAULT false,
    google_name           varchar(120),
    matched_user_id       uuid REFERENCES users(id) ON DELETE CASCADE,
    expires_at            timestamptz NOT NULL,
    created_at            timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX auth_flows_expires_idx ON auth_flows (expires_at);

CREATE TABLE otp_challenges (
    id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    flow_id             uuid NOT NULL REFERENCES auth_flows(id) ON DELETE CASCADE,
    phone_e164          varchar(16) NOT NULL,
    code_hash           bytea NOT NULL,
    attempt_count       smallint NOT NULL DEFAULT 0
                        CHECK (attempt_count BETWEEN 0 AND 5),
    provider_message_id varchar(100),
    expires_at          timestamptz NOT NULL,
    verified_at         timestamptz,
    invalidated_at      timestamptz,
    created_at          timestamptz NOT NULL DEFAULT now()
);
-- Only one usable OTP per flow.
CREATE UNIQUE INDEX otp_one_active_per_flow
    ON otp_challenges (flow_id)
    WHERE verified_at IS NULL AND invalidated_at IS NULL;
CREATE INDEX otp_phone_created_idx ON otp_challenges (phone_e164, created_at);

CREATE TABLE user_sessions (
    id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id      uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash   bytea NOT NULL UNIQUE,
    user_agent   varchar(300),
    ip_address   inet,
    created_at   timestamptz NOT NULL DEFAULT now(),
    last_seen_at timestamptz NOT NULL DEFAULT now(),
    expires_at   timestamptz NOT NULL,
    revoked_at   timestamptz
);
CREATE INDEX user_sessions_user_idx ON user_sessions (user_id);

CREATE TABLE email_verifications (
    id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id    uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    email      varchar(254) NOT NULL,
    token_hash bytea NOT NULL UNIQUE,
    expires_at timestamptz NOT NULL,
    used_at    timestamptz,
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE auth_events (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id    uuid REFERENCES users(id) ON DELETE SET NULL,
    event_type varchar(40) NOT NULL,
    ip_address inet,
    details    jsonb NOT NULL DEFAULT '{}',
    created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX auth_events_user_idx ON auth_events (user_id, created_at);
```

`auth_events.details` must never contain an OTP, token or full phone number. A scheduled job deletes old flows, OTP records and expired sessions.

## API

All paths start with `/api/v1`.

| Method and path | Request | Result |
|---|---|---|
| `POST /auth/google/start` | None | `{nonce}`; sets flow cookie |
| `POST /auth/google` | `{credential}` | `AuthStep` |
| `POST /auth/otp/send` | `{phone}` | `AuthStep`; starts a phone flow if none exists |
| `POST /auth/otp/verify` | `{code}` | `AuthStep` |
| `POST /auth/google/link` | `{confirm: true or false}` | `AuthStep` |
| `GET /auth/flow` | None | Current `AuthStep`, for page refresh; `404` if none |
| `DELETE /auth/flow` | None | Cancel and start again |
| `GET /auth/me` | None | Current user, or `401` |
| `POST /auth/logout` | None | Ends this session |
| `POST /auth/logout-all` | None | Ends all sessions |
| `PUT /me/email` | `{email}` | Saves email and sends confirmation link |
| `POST /me/email/skip` | None | Records the skip |
| `POST /auth/email/verify` | `{token}` | Confirms email |

`AuthStep` tells the frontend what to show next:

```json
{
  "next": "otp_sent",
  "masked_phone": "+91 ******3210",
  "resend_after_seconds": 30,
  "ask_email": false,
  "notice": null
}
```

- `next`: `phone_required`, `otp_sent`, `confirm_link` or `signed_in`.
- `ask_email`: true only when signed in, email is missing and it was not skipped.
- `notice`: `google_not_linked` when the account already has a different Google account.

### Errors

Format: `{"error": {"code": "...", "retry_after_seconds": 30}}`. Unused fields are omitted.

| Code | HTTP | Meaning |
|---|---|---|
| `invalid_phone` | 422 | Not a valid Indian mobile number |
| `invalid_otp` | 400 | Wrong code; includes `attempts_left` |
| `otp_expired` | 410 | Request a new code |
| `otp_locked` | 429 | Too many wrong attempts |
| `rate_limited` | 429 | Wait before trying again |
| `captcha_required` | 403 | Complete a CAPTCHA first |
| `flow_expired` | 410 | Start again |
| `google_invalid` | 401 | Google token failed checks |
| `account_blocked` | 403 | Shown only after identity is proven |
| `sms_unavailable` | 503 | SMS could not be sent |

## Google verification

1. `google/start` creates a flow and a random nonce, and stores only the nonce hash.
2. The browser gets an ID token from Google Identity Services using that nonce.
3. The backend uses the `google-auth` library to check signature, issuer, audience (our client ID) and expiry. It then checks that the nonce matches the flow.
4. We request only `openid email profile`, and store no Google access or refresh token.

## OTP rules

| Rule | Value |
|---|---|
| Code | 6 random digits from a secure generator |
| Valid for | 5 minutes |
| Wrong attempts | 5 per code, then a new code is required |
| Resend wait | 30 seconds |
| Sends per phone | 5 per hour, 10 per day |
| Wrong attempts per phone | 15 per day across all codes |
| Sends per IP | CAPTCHA after 10 per hour |
| Flow valid for | 15 minutes |

- Store `HMAC-SHA256(server secret, challenge id + code)`. A plain hash of six digits is easy to reverse.
- Bind each OTP to the browser's flow cookie. A stranger requesting a code for the same phone cannot cancel the customer's code.
- A resend replaces the previous code **in the same flow** only.
- Many Indian mobile users share one IP address, so use a CAPTCHA before blocking an IP.
- If Redis is unavailable and limits cannot be checked, do not send SMS.
- Alert on unusual SMS volume and set a daily spending cap. Fake OTP requests can cost real money.
- Send the SMS directly from the API with a short timeout, not through the queue, so the code is never saved in plain text.
- Accept only Indian mobile numbers, stored as `+91XXXXXXXXXX`.

**India SMS requirement:** the business, sender name and OTP message template must be registered under the telecom DLT rules. Start this early, because production SMS depends on it.

## Verify OTP: transaction

1. Lock the flow and its active OTP row.
2. Check expiry and attempt count, then compare hashes in constant time.
3. If wrong, increase `attempt_count` and **commit**, then return the error. A rollback would allow unlimited guesses.
4. If correct, mark the OTP verified and find the user by phone.
5. Create the user, or move to `confirm_link`, or continue with the existing user.
6. On sign-in, create the session, complete the flow and write the audit event, all in the same transaction.

The unique constraints on phone and Google `sub` protect against two requests creating the same user.

## Sessions and cookies

| Cookie | Contents | Life |
|---|---|---|
| `__Host-session` | Random 256-bit token | 30 days |
| `__Host-auth-flow` | Random 256-bit token | 15 minutes |

- Both are `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`. The database stores only SHA-256 hashes of these tokens.
- Always create a new session token on login.
- Changing requests must have our own `Origin`, plus a CSRF token when logged in.
- Blocking or deleting a user ends all of their sessions.
- After login, merge the guest cart into the customer's cart, rechecking price and stock.

## Privacy

- The "send OTP" response is the same whether or not the phone has an account.
- Mask phone numbers in logs. Never log OTPs or tokens.
- On account deletion, remove phone, email, name and linked Google account. Keep only order records required by law.

## Code structure

```text
backend/app/modules/auth/
  routes.py        HTTP endpoints
  schemas.py       Request and response models
  service.py       Flow decisions
  otp.py           Create, hash and verify codes
  google.py        Verify Google ID tokens
  sessions.py      Create, read and revoke sessions
  sms/base.py      SMS provider interface
  sms/fake.py      Local development and tests only
  models.py        Database tables
```

The app must refuse to start in production with the fake SMS provider.

## Required tests

- New phone, returning phone, new Google and returning Google.
- Google user who stops before the OTP has no account and no session.
- Existing phone with new Google: link accepted, declined, and different Google already linked.
- Wrong, expired, reused and locked OTP; two verify requests at the same time.
- OTP cannot be used from another browser's flow.
- Google token with wrong audience, wrong nonce or expired.
- Email saved, skipped, and already verified by another user.
- Logout and account blocking take effect on the next request.

## Lost phone number recovery (Proposed)

| Situation | How the customer recovers |
|---|---|
| Google is linked | Sign in with Google, then update the phone number in account settings (requires OTP on the new number). |
| Phone-only, with past orders | Support verifies identity (recent order ID, delivery address, and verified email if present), then sends a one-time, 15-minute phone-change link. The customer verifies the new number by OTP. |
| Phone-only, no past orders | Create a new account with the new phone number. |

Every phone number change must verify the new number by OTP, revoke all existing sessions, and write an `auth_events` record. Support must never overwrite a phone number directly.

## Open decisions

| # | Decision | Recommendation |
|---|---|---|
| 1 | Production SMS provider | Use `sms/fake.py` for free in dev/staging. India production SMS has no free tier at scale (telecoms charge per SMS + DLT is required); pick a low-cost Indian provider (e.g. MSG91, Fast2SMS, 2Factor.in) and keep SMS volume low via Google login and 30-day sessions. |
| 2 | Changing a phone number | OTP on the new number plus a fresh login; separate design |
| 3 | Recycled numbers: a new owner could enter the old owner's account | Add an extra check for accounts unused for a long time |
| 4 | Ask for email again after a skip? | Not at login; offer it in account and checkout |
| 5 | WhatsApp OTP as a backup | Decide after measuring SMS delivery |
