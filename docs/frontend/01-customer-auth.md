# Frontend - Customer Login and Signup

> Follows the core idea and core rules in [00-overview.md](../00-overview.md).
> API, tables and security rules: [backend/01-customer-auth.md](../backend/01-customer-auth.md).

## Requirements (confirmed)

1. Two ways to start: **Continue with Google** or **phone number and OTP**.
2. Every customer must verify a phone by OTP, including Google users.
3. Email is requested, with a clear **Skip** button.
4. This covers normal customers only.

Login and signup are one flow. The customer does not need to know whether they already have an account. Technical choices below are **Proposed**.

## Screens

```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> Otp: phone submitted
    Start --> Phone: new Google account
    Start --> SignedIn: known Google account
    Phone --> Otp: phone submitted
    Otp --> Phone: change number
    Otp --> ConfirmLink: phone already has an account
    Otp --> SignedIn: verified
    ConfirmLink --> SignedIn: link or do not link
    SignedIn --> Email: ask_email is true
    SignedIn --> Done: ask_email is false
    Email --> Done: save or skip
    Done --> [*]
```

"Change number" returns to `Start` instead when the customer began with a phone number.

| Screen | Content |
|---|---|
| Start | Phone field with fixed `+91`, "Send OTP", "Continue with Google" |
| Phone | "Verify your phone to finish signing up", phone field, "Use another method" |
| OTP | Masked phone, 6-digit field, resend countdown, "Change number" |
| Confirm link | "This number already has an account. Link your Google account to it?" with Link and Not now |
| Email | Email field, "Save", and an equally easy to find "Skip" |

After sign-in, the customer returns to the page they came from. The email screen never blocks access: closing it leaves them signed in.

## The backend decides the next screen

The frontend shows the screen given by `next` in the API response. It does not guess whether an account exists.

```ts
type AuthNext = "phone_required" | "otp_sent" | "confirm_link" | "signed_in";

interface AuthStep {
  next: AuthNext;
  masked_phone: string | null;
  resend_after_seconds: number | null;
  ask_email: boolean;
  notice: "google_not_linked" | null;
}
```

These types come from the generated OpenAPI client; do not write them by hand.

## Sequence: new Google customer

```mermaid
sequenceDiagram
    actor C as Customer
    participant F as Frontend
    participant G as Google
    participant B as Backend

    F->>B: POST /auth/google/start
    B-->>F: nonce
    C->>G: Continue with Google
    G-->>F: ID token
    F->>B: POST /auth/google
    B-->>F: phone_required
    C->>F: Enter phone
    F->>B: POST /auth/otp/send
    B-->>F: otp_sent
    C->>F: Enter OTP
    F->>B: POST /auth/otp/verify
    B-->>F: signed_in and session cookie
    F->>B: GET /auth/me
    F-->>C: Return to previous page
```

## Code structure

```text
frontend/src/features/auth/
  api.ts                  Calls through the generated client
  useCurrentUser.ts       GET /auth/me
  useAuthFlow.ts          Current step and actions
  AuthPage.tsx            Chooses the screen
  RequireCustomer.tsx     Protects account and checkout pages
  errorMessages.ts        Error code to customer message
  returnTo.ts             Safe return path
  components/
    StartStep.tsx
    PhoneStep.tsx
    OtpStep.tsx
    ConfirmLinkStep.tsx
    EmailStep.tsx
    GoogleButton.tsx
```

Routes: `/login` for the flow, and `/verify-email` for the link sent by email.

## State

| Data | Where |
|---|---|
| Current user | TanStack Query, key `["me"]` |
| Current auth step | TanStack Query, loaded from `GET /auth/flow` |
| Phone, OTP and email input | Component form state |
| Session and flow tokens | HTTP-only cookies; JavaScript cannot read them |

- On page refresh, `GET /auth/flow` restores the correct screen.
- Never put the phone, OTP or tokens in the URL, local storage, analytics or error reports.
- On logout, clear all customer-specific cached data and tell other open tabs.
- A `401` from `/auth/me` means a guest. It is not an error message.

## Google button

- Use Google's official Identity Services button and branding.
- Load the script only on the login page.
- Get the nonce first, then initialise the button with it.
- If the script is blocked or fails, show the phone option normally.
- Send the ID token straight to the backend. Do not decode it to make decisions.
- Content Security Policy must allow the required Google sources.

## Phone and OTP fields

**Phone**

- `type="tel"`, `autocomplete="tel-national"`, numeric keyboard.
- Accept pasted spaces, a leading `0` or `+91`, and clean them before sending.
- Browser validation is only for convenience. The backend checks again.

**OTP**

- Use **one real input**, styled as six boxes if wanted. This makes paste, autofill and screen readers work.
- `inputmode="numeric"`, `autocomplete="one-time-code"`, `maxlength="6"`.
- Submit automatically at six digits, only once per code.
- On a wrong code, clear the field, keep focus and show attempts left.
- The resend countdown uses `resend_after_seconds` from the backend.

## Error messages

| Code | Message or action |
|---|---|
| `invalid_phone` | "Enter a valid 10-digit mobile number." |
| `invalid_otp` | "That code is not correct. N attempts left." |
| `otp_expired` | "This code has expired. Request a new one." |
| `otp_locked` | "Too many wrong attempts. Request a new code." |
| `rate_limited` | "Too many requests. Try again in N." |
| `captcha_required` | Show CAPTCHA, then retry |
| `flow_expired` | Return to Start: "Your session timed out. Please start again." |
| `google_invalid` | "Google sign-in did not work. Try again or use your phone." |
| `account_blocked` | "This account is unavailable. Contact support." |
| `sms_unavailable` | "We could not send the code. Please try again." |
| Network failure | Keep the input and offer Retry |

For `notice: google_not_linked`, sign the customer in and show: "This account is already linked to a different Google account."

## Protected pages

- `RequireCustomer` sends a guest to `/login?returnTo=/checkout`.
- `returnTo` accepts only paths on our own website. Reject full URLs and paths starting with `//` or containing `\`.
- This is only for convenience. The backend protects the data.
- Guests can browse and use the cart; login is required at checkout.

## Accessibility

- Every field has a visible label; errors are linked to their field and announced.
- Move focus to the heading or first field when the screen changes.
- Do not announce the resend countdown every second.
- All actions work by keyboard and with 200% zoom.

## Required tests

**Component tests:** phone cleaning, OTP paste and single submit, resend countdown, every error code, safe `returnTo`.

**Browser tests**, using the fake SMS provider and a test Google verifier:

1. New phone customer who skips email.
2. New phone customer who adds email.
3. New Google customer who verifies a phone.
4. Google customer who refreshes at the phone step and continues.
5. Existing phone linked to Google, and linking declined.
6. Guest who logs in at checkout and returns with the cart intact.

## Open decisions

- Full page (recommended, simpler on mobile) or popup for login.
- CAPTCHA provider.
- Text and links for terms and privacy consent.
- Languages for login screens.
- Whether to ask for the customer's name here or at checkout (recommended: checkout).
