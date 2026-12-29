# FieldWorks for Cursor

Use Rowe, the FieldWorks assistant, from Cursor to review and manage one FieldWorks business. Ask what needs your attention today, what's booked this week, or which requests are waiting, and ask Rowe to make changes for you.

## Install and connect

1. Install the FieldWorks plugin in Cursor (Cursor desktop 3.26.13 or later).
2. Connect the FieldWorks server. No client ID, secret, password or token needs to be entered: the plugin points Cursor at `https://mcp.fieldworksplatform.app/cursor/mcp`, and Cursor discovers FieldWorks sign-in automatically (OAuth with PKCE).
3. Sign in with your verified FieldWorks owner, super admin or admin account.
4. Choose **one business**, review the access FieldWorks offers for that business, and approve it.

You need an existing, verified FieldWorks account with an active business. Connecting never creates an account or business. Business owners and super admins can approve access for Rowe to make changes when Rowe is enabled for the selected business. Other admins can approve read-only access. Worker and customer-only accounts cannot connect.

Each connection covers one business. To use a different business, disconnect and reconnect, then choose that business.

### Saving customers

Saving customers is optional. If you want Cursor to add or edit customers, separately opt in when you connect. Without that permission, Cursor cannot save customers. Every customer save requires your approval in FieldWorks.

### Existing connections

Existing connections keep the access they were originally granted, and updating the plugin does not add permissions. To get the access described here, disconnect FieldWorks in Cursor and under Integrations in FieldWorks, then connect again and approve the access for one business.

## What you can do

Depending on your role and the access you approve, you can review your business, requests, jobs and customer history, and use Rowe to:

- Read and update your business profile, services and add-ons, service coverage, and weekly hours.
- Review inventory and stock, and add or edit inventory items.
- Manage requests, prepare and send quotes, and start jobs from accepted quotes.
- Review schedules and jobs, change appointments and job status, and assign workers.
- Add or edit customers, if you opted in to saving customers.
- Read and send messages to customers.

Example requests: "Which requests are waiting on me?" "What jobs are on the schedule this week?" "Update our weekly hours."

Available tools reflect your current business, role and approved access.

## Approvals

Cursor follows the Rowe permission mode saved in FieldWorks under **Settings → AI assistant**:

- **Review every change**: Rowe waits for your approval before saving a change.
- **Review important changes**: Rowe saves routine changes automatically and asks you to approve important ones, such as names, prices and activation.
- **Apply supported changes automatically**: Rowe saves supported changes automatically after FieldWorks validates them.

Some actions always require approval in FieldWorks, regardless of the mode. These include saving a customer, changing the business phone number, and sending a quote or message. For messages and quotes, FieldWorks shows the exact content and recipient. Saving a quote draft does not send it.

When a change needs your approval, Cursor provides a FieldWorks approval link. Open it, review the exact change, and approve or cancel it. Cursor waits for that approval before applying the change. Allowing Cursor to run a tool does not approve the change in FieldWorks.

## What stays in FieldWorks

Payments, changing sign-in credentials, and actions that this plugin doesn't offer remain in FieldWorks. FieldWorks returns a link when you need to finish something there, such as recording a physical inventory count or editing a location.

## Skills

- **Chief of Staff** (`fieldworks-chief-of-staff`): an on-demand brief of requests, jobs and customers that need attention.
- **Requests & Quotes** (`fieldworks-requests-quotes`): triage requests by lifecycle status, and prepare quotes and replies for review.
- **Schedule** (`fieldworks-schedule`): review upcoming jobs, prepare for visits, and make requested schedule changes. Booked work is not a guarantee of availability.
- **Customers** (`fieldworks-customers`): review a customer and their returned history before a call, or save a customer if you opted in.

## Disconnect

Remove the connection in FieldWorks under Integrations, and disconnect or remove the FieldWorks server in Cursor.

## License

MIT. See [LICENSE](LICENSE).

[Privacy policy](https://fieldworksplatform.app/privacy) · [Support](mailto:support@fieldworksplatform.app)
