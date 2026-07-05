# RoadLink — Vehicle Subscription & Protection Model

## 1. Final pricing (as you specified)

| Item                                 | Price                   | Notes                                                                                          |
| ------------------------------------ | ----------------------- | ---------------------------------------------------------------------------------------------- |
| Vehicle Protection Subscription      | ₹299/month, per vehicle | Recurring. Gates QR generation entirely. Comes with a 7-day money-back guarantee (Section 3.5) |
| Sticker order — 1st time per vehicle | Free                    | 2 Reflective stickers, bundled the moment the subscription first activates                     |
| Sticker order — every time after     | ₹199 + shipping + GST   | 2 Reflective stickers, any combination of the 2 designs                                        |

Subscription is **per vehicle**, not per account — a user with 2 vehicles pays ₹299 × 2, and each vehicle has its own independent protection status and renewal date.

## 2. Vehicle Protection States (state machine)

```
pending_payment → active → (renewal date passes, unpaid) → grace_period → lapsed
                     ↑______________________(payment succeeds)_______________|
```

| State             | Meaning                                          | QR behavior                                                                                                                                                     | Dashboard shows                                 |
| ----------------- | ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `pending_payment` | Vehicle created, subscription never activated    | **No QR exists at all** — nothing to generate yet                                                                                                               | "Not Active — Protection Required"              |
| `active`          | Subscription paid, within current billing period | QR live, full report/notification loop works normally                                                                                                           | "Active & Protected" (verified-green)           |
| `grace_period`    | Renewal date passed, payment not yet received    | **QR stays live** — recommended 5-day window (adjust to your risk tolerance) so a real emergency/theft report can still reach the owner while a payment retries | "Renewal overdue — X days left" (signal-amber)  |
| `lapsed`          | Grace period expired, still unpaid               | QR resolves to a "Protection Lapsed" page instead of the normal report categories — the vehicle stops being reachable                                           | "Not Active — Reactivate to Restore Protection" |

## 3. Full flow, step by step

1. **Sign up:** Full Name + Mobile → OTP → account created (unchanged from earlier auth spec).
2. **Add Vehicle:** registration number, make, model, optional nickname, "Show my name publicly" toggle. On save, the vehicle record is created with `protectionStatus: 'pending_payment'`. **No QR is generated at this point — not even a placeholder.**
3. **Payment screen opens automatically** right after Save Vehicle (this is the one payment flow that can't be skipped or deferred, unlike sticker orders). Shows the ₹299/month subscription, what it includes (protection + first sticker order free), and a "Subscribe & Activate" button.
4. **On successful payment:**
   - Backend sets `protectionStatus: 'active'`, `currentPeriodStart`/`currentPeriodEnd` (now + 30 days)
   - **Only now** does the QR generation service run — signed token created, QR image ready
   - Send the "Congratulations" notification (Section 6)
   - Frontend routes to QR Code Detail (Screen 10), now showing a real QR for the first time
5. **Order Sticker (first time):** user picks the Reflective plan (only plan available for now), picks 2 designs (same design twice is allowed). Because `hasUsedFreeStickerOrder` is `false` for this vehicle, the order total is ₹0. Button reads **"Place Order"**, not "Proceed to Payment" — there's nothing to pay. On confirm: backend sets `hasUsedFreeStickerOrder: true`, order created with `paymentStatus: 'paid'` (amount 0), shipping address collected (with "Save as default" checkbox, per your spec).
6. **Order Sticker (any time after):** same design-picker flow, but now the order summary shows Subtotal (₹199), Shipping, GST, and Total, with a **"Proceed to Payment"** button leading into the same Razorpay checkout built earlier.

## 3.5 Seven-Day Money-Back Guarantee (chosen over a free trial — see discussion below)

We evaluated a free 7-day trial against a pay-now/refund-within-7-days guarantee for this feature. **The guarantee won** — full reasoning is worth keeping here so future team members understand why, not just what:

- A free trial re-opens the free-QR loop you deliberately closed with this paywall, for 7 days, on every signup — and creates a fraud surface (repeat trial accounts) that doesn't exist anywhere else in the product.
- A trial captures no payment method, so converting someone at day 7 requires a second, separate conversion funnel on top of the renewal-reminder system already built. The guarantee needs none of that — it's just a cancellation-and-refund path on an already-`active` subscription.
- For a low-cost (₹299), instantly-demonstrable product like this, the guarantee gives the same "risk-free" psychological reassurance with better cash flow and one less state to manage.

**How it works:**

- Payment happens immediately at Add Vehicle (unchanged from Section 3, step 3) — subscription activates, QR generates, first sticker order unlocks immediately, exactly as already specified.
- For 7 days from `currentPeriodStart`, the vehicle's Settings screen shows a "Cancel & Refund" option in addition to the normal "Cancel Subscription" action.
- **If the free first sticker order has not shipped yet:** cancel-and-refund is available in full — `protectionStatus` reverts to `pending_payment`, QR is revoked (existing token set `active: false`), Razorpay refund issued for the subscription charge, and the `hasUsedFreeStickerOrder` flag resets to `false` since they never actually received anything.
- **If the free sticker has already shipped or been delivered:** the subscription fee is still refundable, but a message explains the sticker itself can't be recalled, so this window closes for that specific order once shipment is marked — implement this as a simple check: `if (order.fulfillmentStatus in ['shipped', 'delivered']) { block the refund CTA, show explanation }`.
- After day 7, the "Cancel & Refund" option disappears from Settings — only the normal (non-refunded) "Cancel Subscription" remains, which simply stops future renewals without refunding anything already paid.

## 4. What happens if they never pay (Add Vehicle → abandon)

If a user saves a vehicle and backs out of the payment screen instead of completing it:

- Vehicle stays in `pending_payment` forever until they pay — nothing auto-deletes it
- **Dashboard:** that vehicle's card shows a "Not Active" tag (signal-amber, not alert-red — this isn't an emergency state, just an incomplete setup) instead of the normal "Vehicle Verified" badge, with a "Proceed to Payment" button in place of the usual status banner
- **QR icon on the card:** still shown, but visually locked (grayed out or with a small lock badge). Tapping it opens a modal — "QR Not Activated" + one line explaining the vehicle needs an active subscription — with a single "Activate Now" button leading straight to the payment screen, not the normal QR display
- **In-app nudge:** rather than a push notification every single day (which would violate your own quiet-hours/notification-prefs design elsewhere in the app, and would get muted fast), show this as a **session-based in-app banner or modal** — once per app open while any vehicle is unpaid, not an external push every day. Save the "every 2–3 days" cadence for actual push/SMS notifications (Section 6), which are less intrusive if spaced out.

## 5. Renewal reminders (for vehicles already `active`)

Shown on the Vehicle Detail / Profile screen as "Next renewal: {date}", plus staged reminders:

| Timing                                             | Channel  | Message                                                                                    |
| -------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------ |
| 3 days before renewal                              | Push/SMS | "Your {vehicle} protection renews in 3 days."                                              |
| 1 day before renewal                               | Push/SMS | "Your {vehicle} protection renews tomorrow."                                               |
| Renewal date (auto-charge attempt)                 | —        | See Section 7 on how the actual charge happens                                             |
| If charge fails → every 2–3 days into grace period | Push/SMS | "Your payment is not completed. {vehicle} is not activated. Please activate your vehicle." |
| Grace period expires → `lapsed`                    | Push/SMS | One final notice that protection has fully lapsed and the QR is no longer active           |

## 6. Notification content (exact moments you described)

- **First activation:** _"Congratulations! Your {vehicleName} is now activated and protected."_
- **Payment failed / unpaid nag (every 2–3 days, not daily):** _"Your payment is not completed. {vehicleName} is not activated. Please activate your vehicle."_

Both route through the same Notification Orchestrator built earlier — these are just two new message templates, not new infrastructure.

## 7. One technical decision your backend dev needs to make early: recurring billing mechanism

Everything built so far (sticker orders) uses **one-time Razorpay payments** — the user pays once, done. A ₹299/month _recurring_ subscription is a different Razorpay product: **Razorpay Subscriptions** (with a UPI Autopay or card mandate set up once, then auto-charged monthly) versus just sending a manual "pay now" reminder every month and hoping the user comes back and pays by hand. Auto-charge is strongly recommended — manual monthly repayment is where most subscription products lose the majority of their users, since it only takes one missed reminder to lapse someone who genuinely wanted to stay subscribed. Flagging this now because it's a separate Razorpay integration (different API surface, mandate setup screen, webhook events) from the sticker checkout you already have working — budget it as its own task, not an extension of the existing payment code.

## 8. Data model additions (on top of what's already in `RoadLink.md` + the sticker order spec)

```javascript
// add to the `vehicles` document (or a separate `vehicle_subscriptions` collection, either works)
{
  protectionStatus: String,       // "pending_payment" | "active" | "grace_period" | "lapsed"
  razorpaySubscriptionId: String, // from Razorpay Subscriptions, once wired
  currentPeriodStart: Date,
  currentPeriodEnd: Date,
  gracePeriodEndsAt: Date,        // only set once a renewal is missed
  hasUsedFreeStickerOrder: Boolean, // default false, flips true after the first sticker order
  refundGuaranteeExpiresAt: Date  // currentPeriodStart + 7 days — Settings checks this to show/hide "Cancel & Refund"
}
```

**QR generation gate (code-level rule, not just a UI rule):** the QR generation service must only ever be called from the subscription-activated webhook handler — never from `POST /vehicles`. If any other code path can trigger QR creation, this entire paywall is bypassable.
