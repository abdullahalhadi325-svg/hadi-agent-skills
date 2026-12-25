---
name: f-commerce-order-workflows
description: Design order workflows for Bangladesh F-commerce (Facebook/page-based selling) — cash-on-delivery confirmation, phone and address validation, return/cancel risk signals, courier handoff, and honest seller metrics. Use when building tools or processes for social-commerce sellers who take orders in inboxes and comments.
---

# F-Commerce Order Workflows

## When to use

- A seller takes orders through Facebook page inbox, comments, WhatsApp or
  phone, and delivers cash-on-delivery (COD) through a courier.
- Building software or a process for order confirmation, dispatch,
  delivery tracking, returns, or seller dashboards.
- The pain is failed deliveries, fake orders, and money stuck with
  couriers — not a lack of a fancy storefront.

## Ground truths

- **COD is the default**, so an "order" is a promise, not a payment. The
  seller pays courier charges on refused parcels. Confirmation quality
  is profit.
- **Orders arrive as chat text.** Name, phone and address are typed
  freehand, often in Bangla, Banglish or a mix, with missing details.
  The workflow must clean this up without making the customer do form
  labour.
- **Phone number is the identity.** One reachable number matters more
  than any account system. Wrong or switched-off numbers are the top
  cause of failed delivery.
- **Trust is personal.** Customers buy from a page/person they recognise.
  Automation that sounds like a robot or hides the seller damages the
  very thing that converts.

## Workflow

### 1. Capture the order where it already happens

- Accept order details from inbox/comment/phone into one structured
  record: product, variant, quantity, price, delivery charge, name,
  phone, address, area/district, source channel.
- Pre-fill from the chat where possible; ask only for what is missing,
  in the customer's own language mix. One short message beats a form
  link for most buyers.
- Give every order a short human-readable ID the customer and courier
  can quote.

### 2. Validate phone and address before dispatch

- Normalise Bangladeshi numbers (01XXXXXXXXX), reject obviously invalid
  ones, and flag numbers with a history of refused parcels — as a risk
  signal for a confirmation call, not an automatic block.
- Check the address contains the parts a rider needs: area, road/house
  or landmark, district. Outside-Dhaka addresses need district and
  upazila/thana clarity; "near the bazaar" alone fails.
- Confirm by call or message before dispatch for first-time buyers,
  high-value orders, or flagged numbers: product, total including
  delivery charge, and expected delivery window. Record who confirmed
  and when.

### 3. Score return/cancel risk honestly

Signals worth weighting: unreachable phone after repeated tries, address
too vague to deliver, order placed then customer goes silent, repeated
refusals from the same number/address, unusually large first order.
Use the score to decide confirmation effort (extra call, partial advance
for delivery charge where the seller's policy allows), never to silently
cancel or to shame the customer. Keep the reason visible to the seller.

### 4. Hand off to the courier cleanly

- Generate the parcel label data from the structured record — no
  retyping names and numbers by hand.
- Record courier, tracking/consignment ID, dispatch date, COD amount and
  delivery charge as separate fields. Mixing product price and delivery
  charge is how reconciliation dies.
- Track states explicitly: confirmed → dispatched → out for delivery →
  delivered / refused / returned. Each state change timestamped, with
  the source (courier webhook, rider call, manual entry).

### 5. Reconcile money like it matters

- Track per order: COD collected, courier charge, return charge,
  product cost, net. Show sellers totals that match what the courier
  actually remitted, and flag mismatches instead of hiding them.
- Returns go back into stock only after inspection; record condition.
  A returned parcel is not automatically sellable inventory.

### 6. Report metrics sellers can trust

- Delivery success rate, refusal rate, return rate, average days to
  cash-in-hand, and repeat-buyer share — each with its denominator
  visible. A percentage without its base count misleads small sellers.
- Separate "orders taken" from "orders delivered and paid". Dashboards
  that celebrate inbox orders while parcels bounce are decoration.
- Never inflate numbers for marketing screenshots; sellers make stock
  and ad-spend decisions from these figures.

## Guardrails

- Do not spam customers: confirmation and delivery updates only, in the
  channel they ordered from, with an easy opt-out.
- Do not use fake orders, fake reviews or borrowed customer data to make
  a page look busy; platforms and customers both punish it.
- Store customer phone/address data minimally, access-controlled, and
  never sell or share lists between sellers.
- Advance-payment requests must state exactly what the advance covers
  and the refund rule if the seller fails to deliver.

## Output checklist

- [ ] One structured order record from chat/phone capture, with
      human-readable ID.
- [ ] Phone normalised and validated; address checked for rider-usable
      completeness.
- [ ] Confirmation step before dispatch for new/flagged/high-value
      orders, logged with time and channel.
- [ ] Risk signals drive confirmation effort, with reasons visible; no
      silent auto-cancels.
- [ ] Courier handoff generated from the record; COD, delivery charge
      and product price tracked separately.
- [ ] Order states timestamped through delivered/refused/returned;
      returns inspected before restocking.
- [ ] Metrics show denominators and separate orders taken from orders
      delivered and paid.
