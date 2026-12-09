---
name: twilio-account-setup
description: >
  Create and configure a Twilio account from scratch. Covers signup (Full
  access or Limited trial), Limited trial limits, getting credentials (Account
  SID and API key), buying a phone number, verifying recipient numbers on a
  Limited trial, SDK installation, first API call, subaccount management
  (creation, inheritance, credential isolation, limits), and enabling specific
  products (Conversations, Verify, ConversationRelay, WhatsApp). Use this skill
  before any other Twilio skill if you do not yet have a Twilio account or need
  to enable a product. For Organization-level governance (SSO, SCIM,
  multi-team), see `twilio-organizations-setup`.
---

## Overview

Every Twilio skill requires an active Twilio account and credentials. This skill covers the one-time setup steps that are prerequisites for all other Twilio skills.

---

## Quickstart

### 1. Sign up

Sign up at [twilio.com/try-twilio](https://www.twilio.com/try-twilio) and verify your email and your personal phone number.

### 2. Choose a plan

After signup you choose a plan. Recommend **Full access** unless the user says they do not want to add a credit card.

| | Full access (recommended) | Limited trial |
|---|---|---|
| Credit card at signup | Required, pay only for what you use | Not needed |
| Free units | 30% more, no expiry | Expire after 30 days |
| Phone number | Dedicated number you buy after identity verification | Temporary shared number |
| Recipients | Anyone, in any country allowed by your geo permissions | Up to 5 verified numbers in your own country |
| Products | Full catalog | Basic products only |

### Full access: build with your own number

1. Choose **Full access**. If you started on Limited trial, [upgrade your account](https://1console.twilio.com/go?to=/account/__account__/us1/upgrade/v2).
2. Create an API key at [Console > Settings > API keys](https://1console.twilio.com/go?to=/account/__account__/settings/us1/api-keys/list) and store it in environment variables:

```bash
export TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
export TWILIO_API_KEY=SKxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
export TWILIO_API_SECRET=your_api_key_secret
```

3. Buy a phone number at [Console > Phone numbers](https://1console.twilio.com/go?to=/account/__account__/us1/senders-hub/list/phone-numbers/inventory). Buying a number requires identity verification (KYC). To send SMS to US numbers you also need A2P 10DLC registration. See `twilio-compliance-onboarding`.
4. Install the SDK and send your first message:

**Python**
```bash
pip install twilio
```
```python
import os
from twilio.rest import Client

client = Client(os.environ["TWILIO_API_KEY"], os.environ["TWILIO_API_SECRET"], os.environ["TWILIO_ACCOUNT_SID"])
message = client.messages.create(
    to="+15558675310",
    from_="+15017122661",  # the number you bought
    body="Hello from Twilio!"
)
print(f"Sent: {message.sid}")
```

**Node.js**
```bash
npm install twilio
```
```node
const twilio = require("twilio");
const client = twilio(process.env.TWILIO_API_KEY, process.env.TWILIO_API_SECRET, {
    accountSid: process.env.TWILIO_ACCOUNT_SID,
});

const message = await client.messages.create({
    to: "+15558675310",
    from: "+15017122661",  // the number you bought
    body: "Hello from Twilio!",
});
console.log(`Sent: ${message.sid}`);
```

### Limited trial: try Twilio without a credit card

1. Choose **Limited trial**. The phone number you verified at signup becomes your first verified recipient.
2. Open [Console home](https://1console.twilio.com/go?to=/account/__account__) and use the **Try it out** cards, or call the API with the shared trial number and a Twilio template:

```bash
# SMS: the template name goes in Body
curl -X POST "https://api.twilio.com/2010-04-01/Accounts/$TWILIO_ACCOUNT_SID/Messages.json" \
  -u "$TWILIO_ACCOUNT_SID:$TWILIO_AUTH_TOKEN" \
  -d "To=+15558675310" -d "From=<shared trial number>" \
  -d "Body=sms_order_confirmation"

# Voice: the template URL goes in Url
curl -X POST "https://api.twilio.com/2010-04-01/Accounts/$TWILIO_ACCOUNT_SID/Calls.json" \
  -u "$TWILIO_ACCOUNT_SID:$TWILIO_AUTH_TOKEN" \
  -d "To=+15558675310" -d "From=<shared trial number>" \
  -d "Url=https://webhooks.twilio.com/v1/Voice/Template/voice_speech_recognition"
```

Verify and Lookup work on a Limited trial with no setup. Open **Try out Verify** from Console home and copy the shared Verify Service SID from the request it shows. Trial verifications go by SMS (upgraded to RCS when available) or voice. Other channels need an upgrade. Free verifications are used only when a check succeeds.

```bash
# Verify: send a code
curl -X POST "https://verify.twilio.com/v2/Services/<shared Verify Service SID>/Verifications" \
  -u "$TWILIO_ACCOUNT_SID:$TWILIO_AUTH_TOKEN" \
  --data-urlencode "To=+15558675310" \
  --data-urlencode "Channel=sms"

# Verify: check the code the user entered
curl -X POST "https://verify.twilio.com/v2/Services/<shared Verify Service SID>/VerificationCheck" \
  -u "$TWILIO_ACCOUNT_SID:$TWILIO_AUTH_TOKEN" \
  --data-urlencode "To=+15558675310" \
  --data-urlencode "Code=123456"

# Lookup: check a phone number
curl -X GET "https://lookups.twilio.com/v2/PhoneNumbers/+15558675310" \
  -u "$TWILIO_ACCOUNT_SID:$TWILIO_AUTH_TOKEN"
```

Each **Try it out** card in the Console shows the shared number and the available templates. Limited trial sends use Twilio templates with a trial disclaimer, reach only verified numbers, and have daily limits (50 SMS, 50 WhatsApp, 100 emails, 10 minutes per call). Free units expire after 30 days. Upgrade to Full access to keep building.

Limited trial limits:
- Message content is Twilio templates only
- A2P 10DLC and RCS are not available
- TwiML `<Record>` and `<Stream>` are not available
- ConversationRelay is not available
- Verify channels: SMS (with RCS) and voice only
- Orchestration products are not available: Conversation Memory, Conversation Orchestrator, Enterprise Knowledge and Conversation Intelligence. All four become free to try after upgrade.
- Subaccounts: 1

---

## Key Patterns

### Verify Recipient Numbers (Limited trial only)

Limited trial accounts can only send template messages and make calls to **verified phone numbers**, up to 5 per account. The phone number you sign up with is verified automatically.

1. Go to [Console > Phone Numbers > Verified Caller IDs](https://1console.twilio.com/go?to=/account/__account__/us1/senders-hub/list/caller-id)
2. Click **Add a new Caller ID** and verify via SMS code

Upgrading removes this restriction.

### Enable Specific Products

Some products require explicit activation:

| Product | How to enable |
|---------|--------------|
| Conversations | [Console > Conversations > Manage > Overview](https://console.twilio.com/us1/develop/conversations/manage/overview) > **Enable Conversations** |
| Verify | [Console > Verify > Services](https://1console.twilio.com/go?to=/account/__account__/us1/verify/services) > **Create new**. Limited trial: no setup, use the shared service from **Try out Verify** on Console home. |
| WhatsApp (Try it out) | [Console home > Try it out > Send a WhatsApp message](https://1console.twilio.com/go?to=/account/__account__) |
| ConversationRelay | [Console > Voice > ConversationRelay](https://console.twilio.com/us1/voice/conversation-relay) > complete onboarding form |

### SDK Installation

| Language | Install | SDK package |
|----------|---------|-------------|
| Python | `pip install twilio` | `twilio` |
| Node.js | `npm install twilio` | `twilio` |
| Java | Maven/Gradle | `com.twilio.sdk:twilio` |
| C# | `dotnet add package Twilio` | `Twilio` |
| Ruby | `gem install twilio-ruby` | `twilio-ruby` |
| PHP | `composer require twilio/sdk` | `twilio/sdk` |
| Go | `go get github.com/twilio/twilio-go` | `twilio-go` |

### Initialize the Client

Always load credentials from environment variables -- never hardcode them.

**Python**
```python
import os
from twilio.rest import Client

client = Client(os.environ["TWILIO_API_KEY"], os.environ["TWILIO_API_SECRET"], os.environ["TWILIO_ACCOUNT_SID"])
```

**Node.js**
```node
const twilio = require("twilio");
const client = twilio(process.env.TWILIO_API_KEY, process.env.TWILIO_API_SECRET, {
    accountSid: process.env.TWILIO_ACCOUNT_SID,
});
```

Use an API key rather than the Auth Token in applications. For key scoping and rotation, see `twilio-security-api-auth`.

### Twilio CLI Setup

The CLI is useful for quick operations and local webhook testing.

```bash
# Install (macOS)
brew tap twilio/brew && brew install twilio

# Install (npm -- all platforms)
npm install -g twilio-cli

# Login (creates an API key automatically)
twilio login

# Verify setup
twilio phone-numbers:list
```

The CLI stores profiles for switching between accounts:
```bash
# List profiles
twilio profiles:list

# Switch active profile
twilio profiles:use my-project

# Use environment variables instead of profiles
export TWILIO_ACCOUNT_SID=ACxxxxxxxx
export TWILIO_API_KEY=SKxxxxxxxx
export TWILIO_API_SECRET=xxxxxxxx
```

Precedence: `--profile` flag > environment variables > active profile.

### Accounts and Subaccounts

**Creating a new Twilio account:** Accounts can only be created from the Console UI — there is no API for creating top-level accounts. A new account is automatically created when a user signs up. Additional accounts can be created from Console > My Accounts (or "View all accounts").

**To see all your accounts:** Console > My Accounts shows all accounts and subaccounts you have access to. For Organization-wide visibility, see Console > Admin > Accounts (requires Organization admin role). See `twilio-organizations-setup` for Organization-level governance.

### Subaccounts

Subaccounts are child accounts under your main (parent) account. Use them for multi-tenant apps, per-customer isolation, or team separation.

**How they differ from the parent account:**
- Resources (numbers, calls, messages) are **isolated** — a subaccount cannot see the parent's resources or other subaccounts' resources
- Billing is **consolidated** to the parent — a single Twilio balance for all subaccounts
- Voice and SMS permissions **inherit** from the parent
- Phone numbers can be transferred between parent and subaccounts

**Create via Console:** Console > My Accounts > Create Subaccount

**Create via API:**

**Python**
```python
subaccount = client.api.accounts.create(friendly_name="Customer A")
print(f"Subaccount SID: {subaccount.sid}")
# Store securely — auth_token is only shown at creation time
# e.g., secrets_manager.store("subaccount_auth_token", subaccount.auth_token)
```

**Node.js**
```javascript
const subaccount = await client.api.accounts.create({ friendlyName: "Customer A" });
console.log(`Subaccount SID: ${subaccount.sid}`);
```

### Subaccount Credential Isolation

**Always use the subaccount's own credentials** (API Keys or Auth Token) when accessing subaccount resources — do NOT use the parent account's credentials as a shortcut.

**Python — access subaccount resources**
```python
# Correct: use subaccount credentials
sub_client = Client(subaccount.sid, subaccount.auth_token)
call = sub_client.calls.create(
    to="+15558675310",
    from_="+15017122661",  # number owned by this subaccount
    url="https://yourapp.com/voice"
)

# Also correct: parent credentials with subaccount SID (v2010 API only)
parent_client = Client(os.environ["TWILIO_ACCOUNT_SID"], os.environ["TWILIO_AUTH_TOKEN"])
calls = parent_client.api.accounts(subaccount.sid).calls.list()
```

**Critical:** Resources on separate subdomains (`studio.twilio.com`, `taskrouter.twilio.com`) **require subaccount-specific credentials**. Parent account credentials will not work on these subdomains.

### Subaccount Limits

- **Default limit:** 1,000 subaccounts per parent account
- **Limited trial accounts:** Can create only 1 subaccount — upgrade to create more
- **At the limit:** Contact Twilio Support with your use case to request an increase
- **Closing:** Set status to `closed` via API or Console. Closed subaccounts are automatically deleted after 30 days
- **Suspension cascade:** Suspending the parent account automatically suspends ALL subaccounts

### Move from Limited trial to Full access

1. Click **Upgrade** at the top of the Console, or go to [Upgrade your account](https://1console.twilio.com/go?to=/account/__account__/us1/upgrade/v2)
2. Provide your name, billing address, tax information if you are a business, a funding amount and a credit card
3. Upgrading resets all free units to 100% and removes the 30-day expiry
4. The shared trial number does not carry over. Buy your own after identity verification (KYC)

---

## Check current facts before quoting them

Prices, country and channel support, registration and approval timelines, throughput limits and error code meanings change often. Before you quote any of these, look them up with the `twilio__search` tool from the twilio-docs MCP server that installs with this plugin, and read the page with `twilio__retrieve`. If the docs and this skill disagree, follow the docs and name the page you used. If the docs server is not available, say the figure comes from this skill and may be out of date.

---

## CANNOT

- **Cannot create top-level accounts via API** — Only Console UI. A new account is created at signup; additional accounts from Console > My Accounts.
- **Cannot create more than 1 subaccount on Limited trial** — Upgrade your account first, then you can create up to 1,000.
- **Cannot access subdomain resources with parent credentials** — Studio, TaskRouter, and other subdomain APIs require subaccount-specific credentials. Parent credentials return auth errors.
- **Cannot undo a closed subaccount after 30 days** — Closed subaccounts are permanently deleted. Suspension is reversible; closure is not.
- **Cannot keep the trial number** — Limited trial accounts use a shared number. Buy your own after upgrading and completing identity verification.
- **Cannot send to unverified numbers on Limited trial** — Only verified numbers (up to 5) can receive template messages or calls.
- **Cannot send custom message content on Limited trial** — Only Twilio-provided templates.
- **Cannot use a Limited trial after 30 days without upgrading** — When the trial ends, upgrading is the only action available.
- **Promoting a new Auth Token stops the old one immediately** — Update every application and webhook signature check before you promote. See `twilio-security-api-auth`.
- **API Key secrets shown only once at creation** — Store them immediately. Cannot be retrieved afterward.
- **ConversationRelay requires approval** — Limited access product. Activation is not instant.

---

## Next Steps

- **Organization governance (SSO, SCIM, multi-team):** `twilio-organizations-setup`
- **Secure credential management and API Keys:** `twilio-security-api-auth`
- **Send your first SMS:** `twilio-sms-send-message`
- **Send your first WhatsApp message:** `twilio-whatsapp-send-message`
- **Receive incoming messages:** `twilio-messaging-webhooks`
- **US SMS compliance (A2P 10DLC):** `twilio-compliance-onboarding`
- **Webhook setup:** `twilio-webhook-architecture`
