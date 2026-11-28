# TableVU

### A restaurant's own ordering website. A simpler path from menu to pickup.

**Status: Ongoing | Deployed web platform | Public product showcase**

I built TableVU to help local restaurants start taking direct online orders without paying an upfront website development fee. It brings the customer menu, checkout, kitchen-facing order queue, restaurant editor, and platform management together in one connected product.

Instead of making customers browse a marketing website to find the menu, TableVU puts ordering first. Instead of making restaurant owners call a developer to change a price or mark an item sold out, it gives them control over their own operation.

**[Visit TableVU](https://tablevu.web.app) | [Detailed Operating Workflow](docs/WORKFLOW.md) | [My Portfolio](https://wchowellarchive.web.app)**

![TableVU's live business website introducing branded online ordering for local restaurants](media/01-tablevu-overview.jpg)

## Why This Project Exists

A restaurant can have good food and loyal customers while still relying on phone calls, social media posts, or an out-of-date menu to take orders. Customers have to ask what is available, repeat their instructions, and work out when to arrive. Staff have to interrupt other work to answer those questions.

TableVU is designed to close that gap with a focused workflow:

**Visit the restaurant's domain > browse > customize > check out > prepare > mark ready > collect.**

| For customers | For restaurants | For the platform |
| --- | --- | --- |
| Start ordering without creating a TableVU account | Launch a branded ordering site without an upfront build fee | Support multiple restaurants through one shared application |
| See prices, available items, and pickup estimates | Update menus and availability without a developer | Manage restaurant domains, permissions, and platform fees centrally |
| Keep each item's options and notes together | Read paid orders in a structured queue | Separate restaurant data and payment configuration |
| Return to a saved cart or confirmation after refreshing | Move orders through preparation and pickup | Demonstrate in sandbox before configuring live payments |

The public business page presents a **10% revenue-share model**. The platform administrator can configure the fee for an individual restaurant. Payment processing fees are separate; the application tracks them alongside the platform's fee and restaurant share.

> **About the images:** The first image is the live TableVU landing page. The workflow images below are screenshots of the actual interface components rendered in an isolated local preview with fictional restaurant and order data. Backend actions were mocked: these images do not show real purchases, real Stripe balances, or completed account verification. Some screenshots are cropped to keep the relevant controls readable. See [screenshot provenance](media/CREDITS.md).

## Explore the Product

- [Customer workflow](#customer-workflow)
- [Restaurant workflow](#restaurant-workflow)
- [Platform workflow](#platform-workflow)
- [Payments and refunds](#payments-and-refunds)
- [What is implemented](#what-is-implemented)
- [Engineering and current boundaries](#engineering-and-current-boundaries)

## Customer Workflow

### 1. Open the Restaurant's Own Website

Each restaurant has its own domain and branding. The storefront brings together the restaurant's identity, business hours, phone number, pickup estimate, and an immediately accessible menu.

Customers do not need to sign in to a TableVU account to place an order. The goal is to reduce the distance between deciding what to eat and completing checkout.

![Customer storefront with restaurant branding, pickup estimate, categories, prices, and add buttons](media/02-customer-menu.jpg)

**Why it helps:** Customers can begin ordering directly, while the restaurant keeps its name and identity at the center of the experience.

### 2. Browse a Compact, Organized Menu

Menu categories provide shortcuts to the food customers want. Item rows show names, descriptions, prices, optional photos, and restaurant-defined tags such as Popular, Homemade, or Spicy. A plus button adds the item to the cart.

Sold-out items remain visible but cannot be purchased. Hidden items are removed from the public menu without requiring the restaurant to delete their configuration.

**Why it helps:** Customers can scan choices quickly, and staff can stop sales of an unavailable item without rebuilding the menu.

### 3. Customize Each Item Without Losing the Menu

The cart slides over the storefront rather than sending customers to an unrelated page. Customers can change quantities, select restaurant-defined options, and enter item instructions when the restaurant has enabled that field.

Adding the same item again creates a separate cart entry, so two people can order the same dish with different options. Quantity controls still work within each entry.

![Open cart showing item-by-item option selectors, quantities, and item instructions](media/15-item-options.jpg)

**Why it helps:** A burger with no onions and a burger with different cooking preferences do not collapse into one ambiguous quantity. Instructions stay attached to the item they describe.

### 4. Review Details and Use One Checkout Button

Before checkout, the cart shows the subtotal, tax, and total. Customers enter a required name, select **To Go** or **Dine In**, and can add order-level instructions. These fields sit before the checkout action rather than being hidden below it.

A single **Checkout** button opens Stripe-hosted checkout. Supported cards and wallets are presented by Stripe according to the device, browser, account, and payment-method configuration. Apple Pay and Google Pay are not guaranteed to appear on every device.

![Cart checkout section showing subtotal, tax, total, required customer name, order type, special instructions, and one Checkout button](media/03-cart-customizations.jpg)

The backend checks the order against restaurant configuration, availability, ordering hours, and pricing. The order total must be at least **$0.50**. Card details are entered through Stripe, not stored by TableVU.

**Why it helps:** Customers see one clear payment action rather than several buttons that lead to the same place. Restaurant-defined options and customer details are collected before payment.

### 5. See the Order Confirmation and Follow Its Status

The customer-facing confirmation appears near the top of the storefront. It shows the order number, total charged, and current status. It remains available across refreshes until the customer dismisses it with the close button.

The customer page subscribes to the public status record for the order, while restaurant staff manage the full order in their protected dashboard.

![Customer order confirmation showing an example order number, charged total, Ready status, and dismiss control](media/04-order-confirmation.jpg)

**Why it helps:** Customers have a clear reference for pickup without being given access to the restaurant's private orders page.

### 6. Use the Same Flow on a Phone

The mobile layout retains quick cart access, a pickup estimate, category navigation, item options, and a scrollable cart. Cart contents and customer inputs are saved locally so a refresh does not necessarily mean starting over.

<p>
  <img src="media/12-mobile-menu.jpg" alt="Mobile storefront with cart access, pickup estimate, order confirmation, and menu categories" width="300">
  <img src="media/13-mobile-cart.jpg" alt="Mobile slide-in cart with separate item entries and customization controls" width="300">
</p>

**Why it helps:** Customers can order from the device they already have in hand. Local persistence reduces lost work, but it is not cross-device account synchronization.

## Restaurant Workflow

### 1. Get a Site and Staff Access

The platform administrator creates the restaurant, maps its domain, and assigns allowed Google account emails. Authorized staff use **/edit** to manage the restaurant and **/orders** to manage orders and payment setup.

Restaurant owners manage their assigned restaurant rather than receiving platform-wide access. Staff do not need to use **/admin** for daily work.

**Why it helps:** The owner gets the controls needed to run the restaurant while other restaurants' menus, orders, and settings stay separate.

### 2. Build a Menu That Matches the Kitchen

Each item can have a name, decimal price, category, description, image URL or uploaded photo, tags, grouped customization options, and an optional instructions textbox with a custom placeholder.

Owners can add and delete items, hide them temporarily, mark them sold out, and move them up or down. Categories can be created, renamed, reordered, shown or hidden, and deleted.

![Actual menu editor showing item pricing, category, image controls, description, tags, grouped options, and item-instruction settings](media/05-menu-management.jpg)

Options can represent choices such as bread, protein, flavor, tortilla, side, or cooking preference. A restaurant can use structured choices for predictable preparation and enable a free-text note only where it is useful.

**Why it helps:** The online menu becomes an operational tool, not a static document. Owners can make common changes themselves, and the cart collects details in a format the kitchen can read.

### 3. Control When Customers Can Order

Business hours and online ordering availability are separate settings. Owners can select which weekdays accept orders and set an opening and closing time for each day, with a restaurant timezone and a custom closed-ordering message.

The editor also supports multi-line business hours, a decimal percentage tax rate, pickup instructions, and the default pickup estimate.

![Weekly ordering schedule showing per-day enabled controls and opening and closing times](media/07-ordering-hours.jpg)

**Why it helps:** A restaurant can stop online orders before closing or take orders on selected days without removing its public menu.

### 4. Make the Site Feel Like the Restaurant

Owners can customize the name, tagline, headline, welcome note, order-button text, logo, and food photography. Appearance controls include primary, accent, background, and card colors, typography choices, and corner styles.

Restaurant identity is also applied to staff page titles and icons so public and management pages feel connected.

![Branding editor with color palette, typography, corner style, logo upload and preview, pickup instructions, and welcome note](media/08-branding-settings.jpg)

**Why it helps:** Restaurants share a maintainable ordering system without all looking like the same business.

### 5. Connect Payments Through the Orders Dashboard

The owner opens **/orders**, selects **Connect Stripe**, and completes Stripe's account onboarding. The dashboard exposes connection status, card-payment status, payout status, and outstanding requirements. Owners can refresh the connection status and disconnect an existing connection when needed.

Sandbox and live are distinct payment environments. A successful sandbox demonstration does not verify a live restaurant account. Before live ordering, the correct live account must be connected and its payment capabilities and requirements checked.

![Orders dashboard with a fictional connected-account state, pickup controls, analytics, incoming orders, and payout ledger](media/06-orders-dashboard.jpg)

**Why it helps:** Payment setup is accessible from the owner's operating dashboard, while platform-wide mode selection remains under administrator control.

### 6. Receive Paid Orders and Prepare Them

The live queue brings together the order number, customer name, order type, items, quantities, selected options, item notes, order instructions, total, restaurant share, and status controls.

Staff can move orders through **Preparing**, **Ready**, and **Completed**, or mark them **Cancelled**. Cancellation and refunding are different actions: changing an order's status alone is not a promise that money has been returned.

![Incoming queue showing each item's options and notes alongside customer information, totals, and status actions](media/11-order-details.jpg)

Item notes appear with their item rather than being flattened into one hard-to-interpret block. The queue becomes scrollable after roughly ten visible orders so the rest of the dashboard remains reachable.

Staff can toggle optional audible and browser alerts. Browser permissions, audio activation, and an open dashboard are required for the supported alert behavior; this is not a closed-tab push notification service.

**Why it helps:** The kitchen receives a readable work list, and staff can communicate readiness without exposing management pages to customers.

### 7. Adjust Pickup Timing as the Kitchen Gets Busy

Pickup controls are available at the top of the dashboard. Staff can increase or decrease the estimate, and the shared backend publishes that estimate to the customer-facing site.

**Why it helps:** The restaurant can communicate a changing wait time instead of leaving customers with an unchanged default estimate during a rush.

### 8. Review Sales and the Order-Based Ledger

The dashboard summarizes order count, sales, average order value, and the best-selling item. The payout ledger separates gross sales, the platform fee, processing fees, and the restaurant share, with revenue grouped by menu category.

![Example order-based payout ledger separating gross sales, platform fees, processing fees, restaurant share, and category revenue](media/10-payout-ledger.jpg)

**Why it helps:** Owners can see how recorded sales relate to platform and processing costs without treating every dollar of gross sales as their net proceeds.

The ledger summarizes application order records. It is **not** the restaurant's bank balance or a complete Stripe accounting statement. Stripe remains the place to verify actual available funds, pending funds, fees, transfers, refunds, and bank payouts. Dedicated daily, weekly, and monthly historical charting is not presented here as a completed feature.

### 9. Work From a Phone When Needed

On small screens, incoming orders use stacked cards with the same item-note relationship and a mobile status selector.

<img src="media/14-mobile-orders.jpg" alt="Mobile restaurant order card showing item quantities, options, notes, customer total, restaurant share, and status controls" width="330">

**Why it helps:** An owner can inspect incoming orders without needing the desktop table layout. Reliable service still requires a monitored dashboard, connectivity, and a staff process for handling orders.

## Platform Workflow

TableVU is designed to support more than one restaurant without maintaining a separate application for each business.

1. Set up the restaurant's hosting domain and required domain authorization.
2. Create its restaurant record in the platform-only **/admin** page.
3. Enter its domain, business information, tax rate, pickup estimate, and initial branding.
4. Choose whether to start with a cloned example menu or an empty menu.
5. Assign the owner's allowed Google email addresses.
6. Configure the restaurant's platform fee and payment mode.
7. Let the owner refine the menu and complete Stripe onboarding from their own tools.
8. Run a sandbox rehearsal, verify live setup separately, and complete an authorized first live-order check.

![Platform administrator interface for restaurant creation, domain mapping, owner access, fee configuration, and sandbox or live selection](media/09-platform-onboarding.jpg)

The restaurant directory provides public, edit, and orders links; owner-email add/remove controls; fee settings; Stripe mode controls; and administrative actions. Clear-orders and restaurant deletion are maintenance tools, not ways to erase Stripe's transaction history or reverse payments.

**Why it helps:** A repeatable launch process makes onboarding another restaurant a configuration workflow rather than a new website development project.

## Payments and Refunds

The payment lifecycle is designed around backend confirmation rather than trusting a customer redirect:

1. The customer submits the cart to the checkout backend.
2. The server validates the restaurant, menu, schedule, quantities, options, and total.
3. Stripe Checkout collects payment and the destination-charge configuration routes the restaurant share and platform application fee.
4. A signature-verified Stripe webhook confirms a paid session before the backend fulfills the order.
5. The restaurant's queue and customer status record are updated.
6. Stripe pays out available funds according to the relevant account's payout settings.

The configured platform fee is based on the menu subtotal. Processing costs and tax are accounted for separately in the payment flow, so the Stripe application fee should not automatically be interpreted as the platform's entire profit. The backend includes reconciliation of the intended split against actual payment fees.

Eligible paid Stripe orders expose a refund action with a second confirmation step. The backend requests a refund with transfer reversal and application-fee refund behavior, and records the result against the order. Partial refunds are not currently exposed. Processing-fee treatment and insufficient-balance situations remain subject to Stripe's rules and account configuration.

The screenshots show interface states only. They are not evidence of a live charge, successful refund, or settled payout. The detailed [operating workflow](docs/WORKFLOW.md) explains what to verify before using real money.

## What Is Implemented

| Area | Current capabilities |
| --- | --- |
| Storefront | Domain-based restaurant selection, branding, contact information, business hours, category shortcuts, item tags, optional images, sold-out states |
| Cart | Separate customized entries, quantities, grouped options, optional item notes, required customer name, order type, order instructions, subtotal and tax, local persistence |
| Checkout | One Stripe Checkout action, backend validation, $0.50 total minimum, supported device-dependent payment methods |
| Customer follow-up | Persistent dismissible confirmation, order reference, charged total, public order-status listener |
| Menu management | Item and category creation, editing, deletion, ordering controls, visibility, availability, image inputs and uploads |
| Restaurant settings | Logo, color palette, typography, corner styles, copy, contact details, multi-line business hours, tax percentage, timezone, weekday ordering windows, pickup information |
| Staff operations | Google sign-in, restaurant-scoped access, live queue, item-level notes, status updates, pickup timing, optional dashboard alerts |
| Payments | Stripe Connect onboarding, status refresh, disconnect, sandbox/live configuration, per-restaurant fees, payment reconciliation, eligible full-order refunds |
| Reporting | Order count, sales, average order value, best seller, category revenue, order-based financial ledger |
| Platform administration | Restaurant creation and directory, domain mapping, optional starter-menu cloning, owner permissions, fee changes, payment mode, maintenance controls |

## Engineering and Current Boundaries

I used **Next.js, React, and TypeScript**, with **Firebase Authentication, Cloud Firestore, Cloud Storage, Cloud Functions, and Firebase Hosting**. Stripe Connect handles payment-account onboarding and the payment integration.

The frontend is currently deployed as a static Next.js export. Hostname-based restaurant selection and Firestore listeners supply each restaurant's content. Metadata, structured data, and icons are configured in the application, but this is not fully server-rendered per-domain SEO and should not be described as such.

Restaurant-scoped rules and backend authorization support the tenant separation. Supported endpoints also use App Check, rate limits, and audit records. Image processing is handled through a backend upload workflow. Private payment secrets are not part of this repository.

These controls are engineering measures, not a guarantee against abuse or an independent security certification. The platform still needs ongoing testing, monitoring, cost controls, account maintenance, and operational checks.

TableVU focuses on **direct ordering and restaurant management**. This showcase does not claim delivery dispatch, a marketplace audience, inventory synchronization with a POS, loyalty programs, native mobile apps, SMS alerts, or an implemented suite of historical reporting charts.

## What I Learned

This project taught me how many small pieces have to agree before an online order becomes useful to a real business: prices, tax, availability, customization, payment confirmation, kitchen instructions, status, and financial records.

I worked through multi-tenant domain routing, owner versus platform permissions, live data updates, mobile cart behavior, persistent customer state, image handling, Stripe Connect, webhook-driven fulfillment, refunds, and the difference between a payment split and a bank payout.

The larger lesson was to design the whole operating loop, not just the customer-facing page. A successful checkout is only one step; restaurant staff also need a clear way to receive, prepare, complete, and account for the order.

## See TableVU in Action

Visit [tablevu.web.app](https://tablevu.web.app) to learn about the service and start a restaurant inquiry. The business page collects restaurant and contact details into an email inquiry; it is not a fully automated self-service signup.

For a demonstration, walk through the [customer-to-restaurant workflow](docs/WORKFLOW.md), then discuss the restaurant's menu, domain, staff access, ordering schedule, and payment setup.

## Repository

This public repository contains **documentation and screenshots only**. Application source code is maintained privately. No application code, screenshot harness, credentials, deployment configuration, customer records, database exports, or actual restaurant financial data are included.

Portfolio: [Carter Howell](https://wchowellarchive.web.app)

GitHub: [carter-howell](https://github.com/carter-howell)
