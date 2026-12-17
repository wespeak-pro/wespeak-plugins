# Contacts

`getChatLabels`, `setConversationLabels`, `updateContactInfo` and
`addConversationNote` are available to agents and higher roles; `importContacts`
requires supervisor or higher. Availability in the current connection is
authoritative. When the account restricts agent contacts, agents can change only
conversations assigned to them or unassigned. None of these tools sends anything
to the guest.

## Labels: `getChatLabels` and `setConversationLabels`

Read the account's labels with `getChatLabels` and use their IDs; never guess an
ID from a label name. `searchConversations` rows show each conversation's
labels.

```json
{"conversationIds":["conversation-example-01","conversation-example-02"],"add":["label-example-stayed"]}
```

One call changes up to 50 conversations. Labels not named keep their state; an
unknown label ID refuses the whole call. Read `results`: each conversation is
reported separately, a label that was already there leaves it `unchanged`, and a
conversation that failed carries its `error`. Retry only the failed ones.

When the user asks to label a group ("everyone who stayed in October"), find the
conversations first, show the user how many match and how they were selected,
and label them after they agree.

## Contact details: `updateContactInfo`

```json
{"conversationId":"conversation-example-01","name":"Avery Lane","email":"avery@example.com"}
```

Send only the fields that change: `name`, `email` and `country` (ISO 3166,
such as `AR`). An empty string clears a field. They belong to the contact and
are saved on all of its conversations; an invalid email address refuses the
whole edit. The phone number cannot be edited. The tool takes no other field:
a note about the contact goes on the conversation, with `addConversationNote`.

## Internal notes: `addConversationNote`

```json
{"conversationId":"conversation-example-01","content":"Asked for a crib.\n\nArrives late, around 10 pm."}
```

The team sees the note in the panel; the guest never does. Plain text is
accepted, and blank lines become paragraphs. Simple HTML (`<p>`, `<strong>`,
lists, links) also works; other markup is shown as text. `messageId`, exactly as
`getConversationMessages` returns it, anchors the note to that message. The note
is saved under the user's email. Write the note the user asked for; a draft of a
guest reply belongs in a note only when the user wants it there.

## Importing contacts: `importContacts`

For a spreadsheet of contacts, send the rows in batches of up to 100, one batch
after the previous one finishes:

1. Read the sheet and map its columns to `name`, `phone`, `email`, `checkIn`,
   `checkOut` and `estimatedAmount`. Write phones in international format with
   `+` and the country code, and dates as `YYYY-MM-DD`. Ask the user when a
   column or the country of national-format numbers is unclear.
2. Send the batch with `dryRun: true`. Show the user the `summary`: how many rows
   would be imported, which are invalid (with the reason in `errors`), which
   repeat another row and which already have a conversation on that WhatsApp
   number (`already_exists`).
3. With the user's confirmation, send the same rows with `dryRun: false`.

```json
{"dryRun":true,"contacts":[{"name":"Avery Lane","phone":"+5491155550001","checkIn":"2027-03-01","checkOut":"2027-03-04"}],"labelIds":["label-example-campaign"]}
```

Every imported contact becomes a closed conversation on one of the account's
WhatsApp numbers: the default one, or `senderId` from `availableSenders`. The
batch's `labelIds`, its funnel stage (`stageId` or `funnelId` from
`getFunnelConfig`) and `assistantEnabled` apply to all its rows; with
`assistantEnabled: false` the virtual assistant stays paused on them. Without a
stage, the account's first funnel stage is used. A contact that already has a
conversation on another WhatsApp number is not a duplicate.

Importing sends nothing to the guests. Contacting them afterwards is a separate
step in the panel (a template or a campaign). If another import is running on
the same number, the call is refused (`import_in_progress`): wait and retry. If
an import fails midway, part of the batch may already exist: repeat the batch
with `dryRun: true` before retrying it.
