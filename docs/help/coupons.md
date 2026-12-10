---
title: "Discount coupons for paid events"
meta_description: "How to create, manage, and share discount coupons for your Cloomba paid event — flat or percentage off, usage limits, preview, and the attendee redemption flow."
section: null
section_position: 0
position: 55
status: published
generated: from whitetown/cloomba-content — do not edit here, open an issue instead
---

You can issue discount coupons on paid Cloomba events — flat amount off or percentage off, with optional usage limits and expiry. Useful for early-bird discounts, partner perks, comp tickets for speakers, or any private promo.

---

### Creating a coupon

On a paid event, open the **Coupons** panel and create a new coupon:

- **Code** — what attendees will type at checkout
- **Discount** — flat amount in the event's currency, or a percentage
- **Usage limit** — optional cap on how many times the coupon can be redeemed
- **Expiry** — optional date after which the coupon stops working

Coupons are tied to a single event — the same code on two events is two separate coupons.

---

### Sharing the code

Send the code wherever your audience is — newsletter, Slack, a partner's site, a printed flyer. Anyone with the code can apply it at checkout.

If a coupon should reach only specific people, send it privately and keep the usage limit low.

---

### Putting the code in a link

Add `?coupon=` and the code to your event link, and the code is applied for the guest when they open checkout:

```
https://cloomba.com/e/your-event?coupon=EARLYBIRD
```

The guest sees the new total right away and can remove the code. A code that has expired or is used up shows the usual message, and the guest can still buy at the regular price. A code linked to a ticket type that requires one unlocks that ticket, as a typed code does.

On an embedded event, put `coupon=` in the `src` URL or `data-cloomba-coupon` on the button — see [Embed an event on your website](/help/embed-event).

---

### Attendee experience

On the RSVP screen, attendees see a **Have a coupon code?** field. Entering a valid code shows the new total before they pay. Invalid, expired, or used-up codes are rejected with a clear message.

---

### Managing existing coupons

The Coupons panel shows each coupon's redemption count. You can:

- Edit the code, discount, limit, or expiry
- Delete a coupon to disable it (existing tickets bought with it are NOT affected)

---

### Coupons + off-platform payment

Coupons apply on the platform price displayed to the attendee. For [off-platform payment](/help/off-platform-payment) where Cloomba doesn't see the money, coupons don't apply — express any discount in your payment instructions text instead.

---

### Coupons + pay-what-you-want tickets

Coupons don't apply to a [pay-what-you-want](/help/ticket-types) ticket either: the guest already chooses the amount, so a discount off it has nothing to bite on. The code field is hidden on those tickets and a code entered elsewhere won't apply to them.

If you want a cheaper option for a particular group, add a second ticket type at the price you have in mind and put **Require a coupon code** on it. That gives you the same effect — a private price for people holding the code — on a ticket where the number is yours to set.

---

### Coupons + fees

Cloomba's fee is calculated on the **final** price after the coupon — so a coupon that drops the price to zero results in no Cloomba fee.
