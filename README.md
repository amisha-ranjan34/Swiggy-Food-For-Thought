# Swiggy Mandli — Interactive Prototype

Swiggy Mandli is a mobile-style, clickable prototype that demonstrates how hostel students could combine late-night food orders from the same restaurant into one group delivery. Members can join or create a pool, add food, see an indicative shared delivery fee, make a simulated payment, and collect their individually tagged bags at the hostel gate using a pickup code.

> **Prototype only:** This project is a front-end demonstration. Swiggy MCP calls, UPI payments, pool-member activity, order placement, and order tracking are simulated in the browser. It does not connect to Swiggy or a payment gateway.

## Key features

- **Restaurant discovery:** Browse the sample restaurants and search by restaurant, cuisine, or dish.
- **Shared ordering pools:** View available hostel-block pools, join an existing pool, or start a new one.
- **Group fee sharing:** See the delivery fee per person change as the pool grows:
  - 1–2 people: ₹45 each
  - 3–5 people: ₹30 each
  - 6 people: ₹20 each
- **Menu and cart:** Add or remove menu items and view the amount due.
- **Pool room:** See members, payment status, the pool countdown, fee milestones, and pool rules.
- **Simulated split payment:** Trigger a demo UPI payment flow for an individual pool share.
- **Order tracking:** View the order's progress and a generated pickup code for collection at the hostel gate.
- **Demand forecast concept:** View a sample heatmap showing expected ordering demand by hostel block and hour.
- **MCP activity panel:** Inspect the Swiggy Food MCP-style calls made by the prototype, alongside Mandli-layer actions.

## Demo scenario and sample data

The prototype is preloaded with sample hostel and restaurant data:

- **Pickup location:** Block C, Hostel Gate 2
- **Restaurants:** Biryani Zone, Pizza Hub, and Chai Adda
- **Existing pools:** Sample pools in Block C and Block A
- **Pool timing:** Existing pools have demo countdowns; a newly created pool closes after 15 minutes.
- **Free dessert concept:** A restaurant-funded dessert coupon is shown in the demo when a pool reaches five members.

The restaurant menus, prices, ratings, members, and demand heatmap are hard-coded demo data. They are not live listings or forecasts.

## How to run

There is no build step or package installation required.

1. Download or clone this project.
2. Open `Mandli_prototype.html` in a modern web browser.
3. Use the bottom navigation to explore **Home**, **Pools**, **Track**, and **Me**.
4. Open a restaurant to add items to the cart.
5. Join an existing pool or create a new one from the **Pools** screen.
6. Open the pool room to explore the fee split and demo payment flow.
7. Use the **MCP** button in the header to inspect the simulated tool-call log.

For the best experience, view the prototype in a mobile-sized browser window. The layout also adapts to narrow screens.

## Main user flow

1. A student opens Mandli and checks the restaurants and pools available near their hostel.
2. They join a pool for a restaurant or create a new pool.
3. They add their food items and review their share of the delivery fee.
4. Pool members pay individually in the simulated payment flow.
5. At pool close, unpaid demo members may be dropped. If the pool has fewer than three members, the prototype offers a solo-shipping or cancellation path.
6. When the pool ships, the prototype creates one combined order and shows a tracking screen.
7. At the hostel gate, each member uses their pickup code to collect their tagged bag.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts: Montserrat and Rubik

The prototype is implemented as a single self-contained HTML file. It does not require a framework, bundler, database, or server.

## Project structure

```text
.
└── Mandli_prototype.html   # Complete interactive prototype
```

## Important implementation notes

- The interface and interactions are implemented in the HTML file using vanilla JavaScript.
- Restaurant, menu, pool, member, and address information is stored in in-file demo data.
- The MCP panel records illustrative tool names and responses. The responses are explicitly simulated; no MCP server or Swiggy API is called.
- Payment confirmations and refunds are demo interactions, not real financial transactions.
- Order status advances on a local timer. It is not connected to a delivery partner or live location service.
- The pickup code is a prototype value, not a secure or verified collection credential.
- The demand forecast is a static illustrative heatmap, not the output of a trained forecasting model.

## Possible next steps

To turn the concept into a production application, the prototype would need, among other things:

- Authentication and verified hostel/student membership
- A backend for pool creation, membership, deadlines, and order coordination
- Integration with supported restaurant discovery, cart, and order APIs
- A real payment gateway with per-member payment tracking, refunds, and reconciliation
- Secure, unique pickup codes and a gate-side verification flow
- Live order-status updates and delivery-partner integration
- A data pipeline and validated forecasting model for demand prediction
- Error handling, privacy controls, security review, and automated tests

## Disclaimer

This is a concept prototype created to demonstrate the Mandli group-ordering experience. Restaurant names, prices, ratings, order states, fees, and transactions are illustrative and should not be treated as live Swiggy information or a working ordering service.
