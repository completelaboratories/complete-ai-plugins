# What each Complete tool does

For people who review or connect Complete. Server: `https://mcp.completelabs.com` (Streamable HTTP, OAuth with PKCE, clients register themselves).

- **Read:** looks up the signed-in person's own Complete records and changes nothing.
- **Write:** changes something only the signed-in person sees, such as a private draft.
- **Sensitive write:** reaches other people, or removes something saved. Ask every time.

No tool takes a payment, reads health records or shows another person's calendar.

## Tools an assistant can call

| Tool | Class | What it changes |
|---|---|---|
| `list-complete-activities` | Read | Nothing |
| `get-complete-activity` | Read | Nothing |
| `get-complete-activity-room` | Read | Nothing |
| `complete-activity-groups` | Read | Nothing |
| `propose-complete-activity` | Write | Makes a private draft. Contacts nobody |
| `edit-complete-activity` | Write | Replaces the person's own draft. Contacts nobody |
| `plan-complete-activity` | Write | Saves time, place and workout options on the draft. Books nothing |
| `complete-activity-plan-choice` | Write | Saves the option the person picked, and keeps earlier versions |
| `complete-activity-preferences` | Write | Saves a preference the person states. Health conditions aren't accepted |
| `remove-complete-activity-preference` | Sensitive write | Removes a saved preference or gym membership |
| `save-complete-activity-group` | Sensitive write | Saves a group. Saving over one replaces its members |
| `delete-complete-activity-group` | Sensitive write | Deletes a saved group. Nobody is told |

## Buttons in the Complete card

Only the person can press these. An assistant can't see or call them.

| Tool | Class | What it does |
|---|---|---|
| `send-complete-activity-invitations` | Sensitive write | Emails each invitee their own invitation |
| `coordinate-complete-activity` | Sensitive write | Offers times, or proposes one exact time, to the group |
| `respond-complete-activity-invitation` | Sensitive write | Sends the person's own answer to the organizer |
| `get-complete-activity-invitation` | Read | Refreshes the person's own invitation |
| `get-complete-activity-calendar-review-link` | Write | Makes a private link to the person's calendar page on Complete |
| `confirm-complete-activity-membership` | Write | Saves whether the person belongs to a gym |

In assistants that don't show the card, people send invitations from the activity's page on the Complete website.

## Who can use it

A Complete account is needed, and people can make one while connecting. Complete is for people 13 and over with a guardian, and 18 and over otherwise. An assistant with a higher minimum age keeps it.

Questions: support@completelabs.com
