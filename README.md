# FieldWorks

Use Rowe, the FieldWorks assistant, from Grok Build (formerly Cursor) or Grok Bot to review and manage your FieldWorks businesses. Ask what needs your attention today, what's booked this week, or which requests are waiting, and ask Rowe to make changes for you.

## Install and connect

1. Install the FieldWorks plugin in Grok Build or Grok Bot. On Grok Build desktop, version 3.26.13 or later is required.
2. Connect the FieldWorks server. No client ID, secret, password or token needs to be entered: the plugin points to `https://mcp.fieldworksplatform.app/cursor/mcp`, and FieldWorks sign-in is discovered automatically (OAuth with PKCE).
3. Sign in with your verified FieldWorks owner, super admin or admin account.
4. Choose **1 to 20 businesses**, review the access FieldWorks offers for each business, and approve it.

You need an existing, verified FieldWorks account with an active business. Connecting never creates an account or business. Business owners and super admins can approve access for Rowe to make changes when Rowe is enabled for a selected business. Other admins can approve read-only access. Worker and customer-only accounts cannot connect.

Each connection covers the 1 to 20 businesses you choose when you connect. Start with `list_rowe_businesses` to see the businesses on this connection. When more than one business is connected, say which business you mean; each tool takes that business's exact `business_ref` from the list. To change which businesses are connected, sign out of FieldWorks in Grok Build or Grok Bot and connect again. Approving the new selection replaces the previous set of businesses.

### Saving customers

Saving customers is optional. If you want the plugin to add or edit customers, separately opt in when you connect. Without that permission, the plugin cannot save customers. Every customer save requires your approval in FieldWorks.

### Existing connections

Existing connections keep the access they were originally granted, and updating the plugin does not add permissions. To get the access described here, disconnect FieldWorks in Grok Build or Grok Bot and under Integrations in FieldWorks, then connect again and approve the access for the businesses you choose.

## What you can do

Depending on your role and the access you approve, you can review your business, requests, jobs and customer history, and use Rowe to:

- Read and update your business profile, services and add-ons, service coverage, and weekly hours.
- Review inventory and stock, and add or edit inventory items.
- Manage requests, prepare and send quotes, and start jobs from accepted quotes.
- Review schedules and jobs, change appointments and job status, and assign workers.
- Add or edit customers, if you opted in to saving customers.

Example requests: "Which requests are waiting on me?" "What jobs are on the schedule this week?" "Update our weekly hours."

Available tools reflect your current business, role and approved access.

## Approvals

Edits follow the approval setting of the business being changed. By default, a change waits for your approval on a FieldWorks review card. The plugin follows the Rowe permission mode saved for that business in FieldWorks under **Settings → AI assistant**:

- **Review every change**: Rowe waits for your approval before saving a change.
- **Review important changes**: Rowe saves routine changes automatically and asks you to approve important ones, such as names, prices and activation.
- **Apply supported changes automatically**: Rowe saves supported changes automatically after FieldWorks validates them.

Some actions always require approval in FieldWorks, regardless of the mode. These include saving a customer, changing the business phone number, and sending a quote. For quotes, FieldWorks shows the exact content and recipient. Saving a quote draft does not send it.

When a change needs your approval, the plugin provides a FieldWorks approval link. Open it, review the exact change, and approve or cancel it. The plugin waits for that approval before applying the change. Allowing Grok Build or Grok Bot to run a tool does not approve the change in FieldWorks.

## What stays in FieldWorks

Payments, messaging customers, changing sign-in credentials, and actions that this plugin doesn't offer remain in FieldWorks. FieldWorks returns a link when you need to finish something there, such as recording a physical inventory count or editing a location.

## Skills

- **Chief of Staff** (`fieldworks-chief-of-staff`): an on-demand brief of requests, jobs and customers that need attention.
- **Requests & Quotes** (`fieldworks-requests-quotes`): triage requests by lifecycle status, and prepare quotes for review.
- **Schedule** (`fieldworks-schedule`): review upcoming jobs, prepare for visits, and make requested schedule changes. Booked work is not a guarantee of availability.
- **Customers** (`fieldworks-customers`): review a customer and their returned history before contacting them, or save a customer if you opted in.

## Disconnect

Remove the connection in FieldWorks under Integrations, and disconnect or remove the FieldWorks server in Grok Build or Grok Bot.

## License

MIT. See [LICENSE](LICENSE).

[Terms of Service](https://fieldworksplatform.app/terms) · [Privacy Policy](https://fieldworksplatform.app/privacy) · [Support](mailto:support@fieldworksplatform.app)
