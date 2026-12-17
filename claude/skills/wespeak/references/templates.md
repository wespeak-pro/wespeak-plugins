# WhatsApp templates

`listMessageTemplates`, `createMessageTemplate` and `deleteMessageTemplate`
manage the WhatsApp templates of the account's WhatsApp API numbers, like the
panel's templates page. They are available to supervisors and higher roles.
Sending an approved template to a guest is in [Messaging](messaging.md).

Templates live per number. Each tool works on the account's default number
unless it receives a `channelId`; when the account has several numbers, the
answer lists them in `availableNumbers`. Ask the user which number when it is
not clear.

## See the templates and their review: `listMessageTemplates`

```json
{"status":"REJECTED"}
```

Each template comes with its `templateId`, text and Meta's review `status`:
`APPROVED` (it can be sent), `PENDING` (Meta is reviewing it), `IN_APPEAL`
(Meta is reviewing an appeal of its rejection), `REJECTED` (with Meta's
`rejectionReason`), `PAUSED`, `DISABLED`, `ERROR` (WeSpeak no longer found it in
Meta's list), or `DRAFT` (saved in the panel, never sent to Meta). Any other
status is Meta's own word, and the `status` filter takes it too.
`metaListUnavailable` means Meta's list could not be read, so the statuses are
the last ones WeSpeak stored. Filter by `status` or by text with `search`; pages
hold 20 templates, starting at `page: 0`.

## Create one: `createMessageTemplate`

Write the template with the user: its name, language, category, and its text.

- `category`: `UTILITY` for messages about a guest's stay or booking,
  `MARKETING` for offers and promotions. Meta may change it on review.
- `header` (optional): text only, up to 60 characters. Templates with an image,
  video or document header are created in the panel.
- `body`: up to 1024 characters, and it cannot end with a variable. The
  variables are `{{contact_name}}`, `{{email}}`, `{{check_in}}`, `{{check_out}}`
  and `{{amount}}`, filled from the conversation when the template is sent, and
  `{{free_text}}`, once, which whoever sends the template writes. With
  `{{free_text}}`, include `freeTextExample`: Meta reviews the template with it.
- `footer` (optional): up to 60 characters.
- `buttons` (optional, up to 3): `QUICK_REPLY`, `URL` with a fixed address, or
  `PHONE_NUMBER` with an international number.

Preview it first:

```json
{"name":"Winter offer","language":"en_US","category":"MARKETING","body":"Hi {{contact_name}}, this winter we have {{free_text}} for your next stay.","freeTextExample":"20% off","buttons":[{"type":"URL","text":"Book now","url":"https://hotel.example/book"}],"dryRun":true}
```

The preview returns the template as Meta would receive it, including the name
Meta gets (`metaName`), and any `warnings` about what Meta tends to reject. Show
it to the user, adjust it if needed, and create it only after they confirm, with
the same input and `"dryRun":false`. A refused template comes back with each
problem (`problems`) or with Meta's reason, and nothing is created.

A new template is `PENDING` until Meta reviews it. Check it later with
`listMessageTemplates`; once `APPROVED`, `getMessageTemplates` offers it on that
number's conversations. Creating a template sends nothing to guests; Meta bills
templates when they are sent. WeSpeak does not edit a template after Meta
reviews it: to fix a rejected one, create a new template under another name.

## Delete one: `deleteMessageTemplate`

```json
{"templateId":"template-example-01","dryRun":true}
```

The preview says which template would be deleted and whether it is also
deleted from WhatsApp (`deletesFromWhatsApp`). Deleting cannot be undone: the
template can no longer be sent from the chat, campaigns or automations, and
Meta keeps its name locked for 30 days. Confirm with the user, naming the
template, then repeat the call with `"dryRun":false`. When Meta does not
confirm the deletion, nothing is deleted; tell the user and let them retry or
delete it from the panel. If WhatsApp no longer has the template, only the
panel's copy is deleted and the answer says so (`goneFromWhatsApp`).
