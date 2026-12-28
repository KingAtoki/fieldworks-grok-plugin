# FieldWorks for Cursor

See your FieldWorks business requests, scheduled jobs and customer history from Cursor, and plan your week. Ask what needs your attention today, what's booked this week, which requests are waiting, or what a customer has booked before.

This plugin is read-only. FieldWorks never sends, books, changes or charges anything from Cursor.

## Install and connect

1. Install the FieldWorks plugin in Cursor (Cursor desktop 3.26.13 or later).
2. Connect the FieldWorks server. No client ID, secret, password or token needs to be entered: the plugin points Cursor at `https://mcp.fieldworksplatform.app/cursor/mcp`, and Cursor discovers FieldWorks sign-in automatically (OAuth with PKCE).
3. Sign in with your verified FieldWorks owner or admin account and approve access.
4. Choose the business, or businesses, this connection can read. If you manage more than one business, you can select several and ask about each of them.

You need an existing, verified FieldWorks owner or admin account with an active business. Connecting never creates an account or business. Worker and customer-only accounts cannot connect.

## What you can ask

The connection offers 15 read-only tools covering your connected businesses, their requests, scheduled jobs and customers, plus your account contexts and service provider lookups:

`get_account_contexts`, `get_business_overview`, `list_business_requests`, `get_business_request`, `list_business_jobs`, `get_business_job`, `list_business_customers`, `get_business_customer`, `list_my_properties`, `list_my_requests`, `get_my_request`, `list_my_jobs`, `get_my_job`, `search_service_providers`, `get_service_provider`.

Request descriptions, quote details, payments, inventory and settings are not available through this connection. FieldWorks returns links to the matching screen in the FieldWorks admin app for those details and for any change.

Example questions: "Which requests are waiting on me?" "What jobs are on the schedule this week?" "What work have we booked for this customer?"

## Skills

- **Chief of Staff** (`fieldworks-chief-of-staff`): an on-demand brief of requests, jobs and customers that need attention.
- **Requests & Quotes** (`fieldworks-requests-quotes`): triage requests by lifecycle status and draft reply wording for you to review and paste. Quote details are not available.
- **Schedule** (`fieldworks-schedule`): review upcoming jobs and prepare for visits. Booked work is not a guarantee of availability.
- **Customers** (`fieldworks-customers`): review a customer and their returned history before a call.

## Disconnect

Remove the connection in FieldWorks under Integrations, and disconnect or remove the FieldWorks server in Cursor.

## License

MIT. See [LICENSE](LICENSE).

[Privacy policy](https://fieldworksplatform.app/privacy) · [Support](mailto:support@fieldworksplatform.app)
