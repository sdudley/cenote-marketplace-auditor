# Changelog

## [0.8.0] - 2026-12-15

### ✨ Major New Features

- **Quotes are now stored in the database** with full version history. A new
quote task (on the Tasks page) fetches quotes into the database, and each quote now has a version list and
version details dialog, like licenses and transactions. Quotes and quote details
can be exported as JSON.
- **Slack notifications for quotes**, posted to a new configurable quotes channel.
- **Forge 0% take rate promotion**: each Forge app can now be given a promo start and
end date (inclusive), during which Forge Cloud sales are calculated with a 0% take rate.
DC/Server and pre-migration Connect sales are not affected. The Apps page now uses an
"Edit App Data" dialog in place of inline editing.
- **Updated Cloud take rates** for the 2026-10-01 rate change: Forge apps move from 16% to
17%, and Connect apps from 20% to 25%.
- **Multi-instance licenses and transactions** are called out in the license and
transaction lists, linked to each other, and show their related entitlement numbers.
- **Apportionment Excel export**, with a pivot tab shown first, a detail breakout by
app/hosting/year, a year-apportionment sort, and additional reconciliation fields
(purchase date, transaction created/updated dates, Marketplace invoice).

#### Other

- The license, transaction and quote version lists now show the old and new values of
each changed field, not just the field names.
- Transactions are flagged as exceptions when a refund is issued more than 30 days
after the purchase.
- Slack: new "Skip $0 sales" option to omit $0.00 sales from sales notifications.
Refunds and downgrades are still posted.
- Slack: new "Evaluation Site URL Filter (regex)" option to post only new evaluations
whose cloud site hostname matches the pattern, such as to skip bug bounty sites.
An invalid regex posts all evaluations and logs an error.
- Quote lines and schedules are sorted, and the Quotes page shows both the local and
Atlassian creation dates, plus a new "Product Platform" column.

### 🐛 Bug Fixes

- Fix automatic population of Solutions Partner discounts with the REST API v3.
- Fix apportionment of payments made for free licenses (such as during a grandfathering
window), which were previously dropped.
- Fix apportionment for transactions with zero days of maintenance, and of overlap
pricing for transactions that are not upgrades or downgrades.
- Fix the estimated price of refunds of overlapping transactions.
- Fix license column visibility.
- Scrolling back/forward in tables no longer resets the scroll position, and table
footers no longer scroll horizontally.
- Fix a layout shift on the Tasks page when a task starts or ends.

### 🔒 Security

- Upgrade vite for CVE-2026-140097 (RCE), plus js-yaml, stream-json, react-router-dom
and other dependencies for reported vulnerabilities.

## [0.7.0] - 2026-06-15

### ✨ Major New Features

- Support for fetching quotes from the Marketplace API. The new "Quotes" sidebar
nav item performs a live fetch of accepted quotes from the Marketplace, then displays
a paginated list of quotes and details.

## [0.6.0] - 2026-06-04

### ✨ Major New Features

- Migrate to **Marketplace REST API v3** to replace the deprecated calls to V.2.
Configuration now uses **Developer ID** (with automatic resolution from a legacy
Vendor ID on startup when only the latter is set). Note that this upgrade will
cause a new version to be created for every existing transaction and license in
your database, since the V.3 API includes a new "productId" field with every record.
- **App pricing** can be viewed and edited in the UI (loaded from the V3 pricing APIs).
- New **Apportionment** page summarizing monthly revenue by app, hosting, and year/month.
- **Monthly price apportionment** for an individual transaciton is visible in the transaction reconciliation dialog.
- **Atlassian's view of license history**: new button added to license details dialog to display historical license versions, fetched in real time from the Marketplace API, which may show more or less detail than
the local database history.


## [0.5.0] - 2026-04-24

### ✨ Major New Features

- Support for Atlassian's cloud discount rate change on 2026-04-01.
- Support for Minimum Quantity Billing (MQB) pricing.
- Add a new "App" section to the sidebar, which allows you to configure each app as Forge
or not, as well as a Forge migration date, so that the Cloud discount rate can be correctly
calculated.
- Slack messages now include hyperlinks to the actual license. For this to work correctly,
the new "Base URL" must be configured in the app configuration page.

#### Other

- Add support for new social impact and foundation license types.
- Slack notification exceptions now also list the difference between the expected
and actual prices.
- Clicking on a license SEN will hyperlink to a search of the the related transaction,
and vice versa.
- The Docker container includes a restart policy and health check to ensure that the
container remains running.

### 🐛 Bug Fixes

- Works around a bug in the Atlassian Marketplace API (MP-557) introduced in February 2026
that caused certain licenses from 2018 to be exported multiple times regardless of the
date filter, causing hundreds or thousands of duplicate versions to be created for these
licenses.
- For systems impacted by this scenario, the SQL script in migrations/license-version-fix.sql
contains a query to show the duplicated versions, as well as a query to remove them from the
database.
- Correctly display the SEN of server licenses.
- Fix an off-by-one error for date calculations when the server running the app was
east of UTC.

## [0.4.0] - 2026-02-07

### ✨ Major New Features

- Implement email/password authorization. The app prompts to create an admin account on initial run (or after upgrading existing pre-0.4.0 deployments). Additional users can be created or administered using the new "Users" tab.
- The UI is now built with responsive design, allowing the app to render correctly on mobile devices.
- Exceptions with transactions are now posted to the configured Slack channel (if any). Exceptions include pricing calculation mismatches as well as maintenance date mismatches. (Since MQB pricing calculations are not yet implemented, this means that MQB transactions will also generally show up as exceptions with small dollar differences.)
- Report data is now streamed from the marketplace in small chunks, allowing vendors with large transaction/license lists to be processed without getting SIGKILLs and running out of memory in the node process.

#### Data Display Enhancements

- The task page displays a progress counter when processing licenses, transactions and validations.
- Slack notifications of transactions now include the sale type.
- Slack notifications of evaluations now include the evaluation opportunity size.

#### Other

- Remove upgrade code for Atlassian's September 2025 addition of Entitlement Numbers for DC licenses, since this code should no longer be necessary for most users. If you have previously imported data to this app but you have not yet upgraded to 0.3.x, please upgrade to 0.3.x first and execute the upgrade job on the Tasks page before upgrading to 0.4.0.

## [0.3.1] - 2026-01-21

#### Data Display Enhancements

- License maintenance periods are now colored green or red, depending on whether the license is
expired or active.

### 🐛 Bug Fixes

- Fixed off-by-one-dollar pricing error for refunds
- Minimal support for Maximum Quantity Billing (MQB) transactions. This update prevents errors from
being thrown when processing these transactions, although the pricing calculation is not yet supported.

## [0.3.0] - 2025-10-08

### ✨ Major New Features

- **Add Support for Data Center Entitlement Numbers** - Atlassian upgraded its licenses in September 2025 to
include entitlement numbers for Data Center licenses, instead of just SENs. Previously, we were selecting
a primary key for records of the app entitlement number (if it existed), or if not, the SEN. The addition
of the entitlement number to DC licenses resulted in their records being duplicated in the database, and it
also prevented the transaction reconciler from finding previous linked versions of transactions. This update
adds a new job that removes the duplicate licenses, and updates the transaction linking. It will take two
cycles of clicking "Start All Tasks" on the Tasks page in order to fully correct the data: the first pass
will scrub the duplicated data, and the second pass will re-download the current license data and associate
it with the correct license. Alternatively, if you have scheduled data retrieval enabled, you can just wait
for it to run twice.
- WARNING: this update will irretrievably remove intermediate license versions for DC licenses that
were modified between the date Atlassian made the changes and the date you run this upgrade. The prior
(pre-September) history of the license will be retained, as will the state going forward.
- Since this upgrade deletes from your database, we recommend making a database backup before
installing the upgrade.

#### Data Display Enhancements

- Add "Payment Status" column to the transaction report
- Call out dual licenses in license page with "(Dual License)" in the License Type column.

### 🐛 Bug Fixes

- Perform better maintenance date range checks to ensure consistency.
- Fixed pricing logic for downgrades.
- Transaction view now works on smaller screens and phones.
- The diff view for transactrions now shows differences of arrays correctly.
- The reconciler version is incremented in order to accommodate this change, which forces a
re-reconcile of existing records.

## [0.2.1] - 2025-06-21

- docker-compose.yaml now defaults to latest version of container
- Fix missing user-visible version number

## [0.2.0] - 2025-06-21

### ✨ Major New Features
- **Price math display** - The transaction reconcile dialog now shows the full price calculation formula and details
- **Custom column configuration** - Drag-and-drop interface for reordering and showing/hiding columns
- **Transaction filters** - Added filters for Sale Type, Hosting, App, and Reconciliation Status
- **License filters** - Added filters for License Type (multi-select), Status, Hosting, and App
- **Transaction and license export** - Add buttons to download individual transaction and license data (in details dialog for current or historical record)
- **Human-readable names in license/transaction detail view** - We format keys to be human-readable instead of displaying JSON keys
- **Enhanced diff views** - Add red strikeout of key names and child objects in diff views
- **Sandbox license annotations** - Sandbox licenses are now colored
- **Dual licensing annotations** - Transactions now call out dual licensing

#### Data Display Enhancements
- **Discounts column** - Add "Discounts" column to transaction list to show contents of Atlassian discount field
- **Maintenance date range** - Add transaction list column with full maintenance date range
- **Discounts array usage** - Instead of guessing Solutions Partner discounts, use the discounts array
- **Auto-reconciliation of more free transactions** - Auto-reconcile more types of licenses that should be free
- **Re-reconciliation logic** - Re-reconcile old versions of transactions if our pricing logic has been corrected

### 🐛 Bug Fixes

- **Entitlement ID handling** - Fix error importing transactions and licenses that had no entitlementIds
- **Sandbox detection** - Fix bug causing non-sandbox transactions to be considered sandbox
- **Price calculation** - Fix price calculation for 0-day transactions
- **Reconcile notes** - Fixed bug with reconcile notes when viewing multiple transactions
- **Nested object display** - Fix version diff display to properly show added nested objects
- **Solutions Partner discount** - Add 20% as a valid Solutions Partner discount for cloud sales

## [0.1.0] - 2025-06-13

### Initial Release
- Initial version of the Marketplace Auditor application
- Basic transaction and license management functionality
- Core reconciliation and pricing features
