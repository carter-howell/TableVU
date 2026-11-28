# TableVU: From First Conversation to Daily Orders

This walkthrough explains how the three parts of TableVU fit together: the customer storefront, the restaurant's tools, and platform administration. It is a product and demonstration guide, not an independently validated launch checklist or a substitute for Stripe's account requirements.

[Back to the project showcase](../README.md)

## 1. Introduce the Service

Start with [TableVU's business page](https://tablevu.web.app). Explain the core offer: a branded ordering site without an upfront website build fee, supported by a percentage of online orders. The public offer is 10%; individual restaurant terms can be configured by the platform administrator. Processing fees are separate.

Ask about the restaurant's menu, food photos, branding, pickup process, operating hours, desired online ordering times, domain, and staff who need access. The inquiry form opens an email with the entered information; it is not an automatic account provisioning flow.

![TableVU business introduction](../media/01-tablevu-overview.jpg)

## 2. Provision the Restaurant

The platform administrator handles hosting/domain setup and creates the restaurant through **/admin**. Enter the restaurant information, map its domain, assign the owner's Google email, and choose whether to clone a starter menu. Configure the platform fee and the appropriate payment mode.

New domains may also need Firebase Authentication authorization and App Check/reCAPTCHA domain configuration. Creating a Firestore domain mapping alone does not provision DNS, hosting, or authentication authorization.

![Restaurant creation and management directory](../media/09-platform-onboarding.jpg)

**Result:** The restaurant has an assigned storefront and staff access without gaining control over other tenants.

## 3. Configure the Menu

The owner signs in with an allowed Google account and opens **/edit**. Create categories, add items, set prices and descriptions, and add images and tags. Use the movement controls to arrange the menu, and visibility controls to hide content without deleting it.

For customizations, enter a group and choices, such as Bread with Sourdough and Gluten-Free. Enable item instructions only when free-form input is useful, and optionally set a placeholder. Mark an item Sold Out to keep it visible but stop new purchases.

![Menu editor with item options and note controls](../media/05-menu-management.jpg)

**Result:** The customer's cart can ask for the same choices the kitchen expects to receive.

## 4. Set Branding, Tax, and Ordering Availability

Update the logo, colors, typography, welcome text, contact information, and pickup instructions. Enter the tax rate as a percentage, including decimals where needed. Display multi-line business hours and set the restaurant timezone.

Select the days that accept online orders and set the time window for each day. Review the closed-ordering message. Set a realistic pickup estimate and confirm changes on the public site.

![Weekday ordering windows](../media/07-ordering-hours.jpg)

![Branding and logo controls](../media/08-branding-settings.jpg)

**Result:** The restaurant controls both the look of the site and when it can accept online work.

## 5. Rehearse Payments in Sandbox

Use sandbox mode for a demonstration, not a live purchase. The platform administrator selects sandbox for the restaurant, and the restaurant uses **Connect Stripe** from **/orders** to complete the matching sandbox connection. Refresh its status and check payment capabilities.

Demonstrate the menu, cart, required name, order type, item options, notes, and checkout. Use Stripe-supported test details only in a confirmed test environment. Verify the resulting test transaction, webhook delivery, order creation, status record, fee configuration, and dashboard entries. Exercise an eligible full refund separately.

The showcase images are local fixtures, not evidence that these backend steps were exercised during screenshot capture.

## 6. Walk Through the Customer Journey

1. Open the restaurant domain and check the pickup estimate.
2. Choose a menu category and add an available item.
3. Add the same item again if a second person needs different options.
4. Open the cart and customize each entry separately.
5. Adjust quantities and add item notes where enabled.
6. Enter a name, select To Go or Dine In, and review tax and total.
7. Select Checkout and complete the appropriate Stripe payment flow.
8. Return to the storefront and use the order confirmation as the pickup reference.

![Customer menu](../media/02-customer-menu.jpg)

![Cart customization and order details](../media/03-cart-customizations.jpg)

![Example customer confirmation](../media/04-order-confirmation.jpg)

**Check:** A refresh should retain the locally saved cart or confirmation. A retained confirmation is not a replacement for backend payment verification. The payment webhook creates the fulfilled paid order; a checkout redirect alone is not proof of payment.

## 7. Run the Restaurant Side

Keep **/orders** open on a monitored device. If using alerts, enable them and verify a new-order sound under the actual browser/device conditions. A test beep alone is not proof that incoming-order alerts are functioning. Refreshes and mobile browser restrictions can affect audio behavior.

For each order, read the customer name and order type, then review each item, its quantity, selected options, and associated note. Read the order-wide instructions separately. Mark Preparing, Ready, and Completed as the work progresses. Review the customer-facing status on a separate device as part of the rehearsal.

![Order queue and preparation details](../media/11-order-details.jpg)

Adjust pickup time when the kitchen becomes busier. Update Sold Out or Hidden states in **/edit** as availability changes. The interface uses shared backend updates rather than requiring another website deployment for normal menu edits.

## 8. Review the Financial Flow

Compare the recorded order total, tax, platform fee rate, platform fee, processing fee, and restaurant share. Verify the Stripe payment and associated transfer/application-fee records rather than treating the application ledger as a bank statement.

![Order-based ledger](../media/10-payout-ledger.jpg)

The payment split is configured during payment processing. Restaurant staff do not manually divide a day's sales into a 90/10 bank payout. The restaurant's actual share depends on its configured fee, processing costs, tax handling, refunds, and reconciliation. Stripe's account settings and funds availability determine the timing of bank payouts.

Cancellation is a status change; refunding is a financial action. Use the eligible paid order's Refund control and its confirmation when money needs to be returned. Check the refund in Stripe and the order's recorded result. Do not assume a zeroed application summary means Stripe's fees or financial history have disappeared.

## 9. Prepare Live Setup Separately

Before accepting real customers, verify the restaurant's live connected account, live payment and payout capability, outstanding verification requirements, live API configuration, and live webhook configuration. Sandbox and live accounts are separate; do not assume an existing sandbox connection can accept real money.

Check the correct live webhook destination and signing secret, deployed secret references, the restaurant's configured platform fee, allowed domain, ordering schedule, tax configuration, and staff permissions. Opening the live onboarding portal verifies only part of this chain, not webhook fulfillment or payout success.

Once the restaurant authorizes live operation, use a legitimate authorized first purchase and verify payment, order creation, customer status, staff status updates, fee allocation, and the expected account destination. Do not enter sandbox test cards into live checkout. Bank settlement can occur later according to Stripe's payout timing.

## 10. Daily Operating Loop

1. Check connectivity, account readiness, ordering schedule, availability, and pickup timing before service.
2. Keep the order dashboard monitored; do not rely solely on browser notifications.
3. Read options and notes, prepare orders, and update status promptly.
4. Adjust availability and pickup estimates throughout service.
5. Review order-based summaries and reconcile payment exceptions in Stripe.
6. Maintain authorized staff access and verify changes when team members join or leave.

Platform maintenance actions that clear application orders or delete a restaurant are not refund tools. They do not remove Stripe transaction history or automatically settle balances. Treat production financial records as records to retain, not disposable demonstration data.

## Product Scope

TableVU's focus is direct restaurant ordering, not a delivery fleet, full POS replacement, marketplace, or complete accounting package. Browser alerts need an open supported dashboard; local customer persistence is browser-specific; dedicated historical reporting charts remain ongoing work.

For image provenance and the distinction between mocked interface states and real payments, see [media/CREDITS.md](../media/CREDITS.md).
