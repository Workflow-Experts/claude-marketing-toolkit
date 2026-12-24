# Common GHL API Endpoints

Example requests for the most commonly used GHL API endpoints. All examples use curl with Private Integration Token authentication. Replace placeholder values (YOUR_TOKEN_HERE, LOCATION_ID, etc.) with real values.

These curl examples can be pasted directly into Postman's URL bar and it will auto-format the method, headers, and body for you. They also translate directly into HTTP module settings in Make/n8n.

These examples were checked against HighLevel's `2021-07-28` docs on 23 December 2026. They haven't been run against a live account. If you're using `v4`, read "Moving to v4" near the end first.

Every request needs these headers:
```
Authorization: Bearer YOUR_TOKEN_HERE
Version: 2021-07-28
```

Most POST/PUT requests also need:
```
Content-Type: application/json
```

---

## Contacts

### Create a Contact

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/contacts/' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "phone": "+441234567890",
    "locationId": "LOCATION_ID"
  }'
```

`locationId` is required. Everything else is optional but you'll want at least a name and an email or phone.

### Upsert a Contact (Create or Update)

This is usually what you want instead of separate create/update calls. It creates the contact if they don't exist, or updates them if they do. Matching is based on your location's "Allow Duplicate Contact" settings (email, phone, or both).

**Leave `tags` out of this request.** On an existing contact, the list you send replaces every tag they have. Use the Add Tags endpoint instead.

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/contacts/upsert' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "phone": "+441234567890",
    "locationId": "LOCATION_ID"
  }'
```

### Get a Contact

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/contacts/CONTACT_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

### Search Contacts

The old "Get Contacts" endpoint (`GET /contacts/`) is deprecated. Use the advanced search endpoint instead:

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/contacts/search' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "locationId": "LOCATION_ID",
    "page": 1,
    "pageLimit": 20,
    "filters": [
      {
        "field": "email",
        "operator": "eq",
        "value": "john@example.com"
      }
    ]
  }'
```

This endpoint supports advanced filter combinations. Check the official docs for the full list of filterable fields and operators: https://marketplace.gohighlevel.com/docs/2021-07-28/ghl/contacts/search-contacts-advanced

### Update a Contact

```bash
curl --request PUT \
  --url 'https://services.leadconnectorhq.com/contacts/CONTACT_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "firstName": "Jane"
  }'
```

Only include the fields you want to change. Fields you don't include stay as they are.

**Don't use this endpoint to add a tag.** Sending `tags` here replaces every tag on the contact. Use the Add Tags endpoint below.

### Delete a Contact

```bash
curl --request DELETE \
  --url 'https://services.leadconnectorhq.com/contacts/CONTACT_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

---

## Tags

### Add Tags to a Contact

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/contacts/CONTACT_ID/tags' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "tags": ["tag-name-1", "tag-name-2"]
  }'
```

### Remove a Tag from a Contact

```bash
curl --request DELETE \
  --url 'https://services.leadconnectorhq.com/contacts/CONTACT_ID/tags' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "tags": ["tag-to-remove"]
  }'
```

---

## Custom Fields

### Get Custom Fields for a Location

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/locations/LOCATION_ID/customFields' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

This returns all custom fields with their IDs, names, and types. To set a value on a contact, you need the field's ID or its key. The display name won't work.

### Set a Custom Field Value on a Contact

Custom field values are set through the contact update endpoint. You can use either the field ID or the field key. The key is easier to find because it's the part after `contact.` in the custom field reference. For example, if your custom field's merge tag is `{{contact.custom_field_for_testing}}`, the key is `custom_field_for_testing`.

```bash
curl --request PUT \
  --url 'https://services.leadconnectorhq.com/contacts/CONTACT_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "customFields": [
      {
        "key": "custom_field_for_testing",
        "fieldValue": "the value you want to set"
      }
    ]
  }'
```

You can also use `"id"` instead of `"key"` if you have the field ID, but the key is usually quicker to find.

Older examples use `field_value`. HighLevel has deprecated it on `2021-07-28` and removed it in `v4`, so use `fieldValue`. This applies to contacts. For creating or updating opportunities on `2021-07-28`, the documented name is still `field_value`.

---

## Opportunities (Pipeline)

### Get Pipelines

Run this first to find your pipeline IDs and stage IDs:

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/opportunities/pipelines?locationId=LOCATION_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

### Search Opportunities

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/opportunities/search' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "locationId": "LOCATION_ID",
    "limit": 100,
    "page": 1,
    "filters": [
      { "field": "pipeline_id", "operator": "eq", "value": "PIPELINE_ID" },
      { "field": "status", "operator": "eq", "value": "open" }
    ]
  }'
```

This returns the open opportunities in one pipeline. Filters are combined with AND unless you group them. The maximum `limit` is 500. Increase `page` until a page comes back with fewer results than `limit`. To go past 10,000 records, copy the last opportunity's `sort` value into `searchAfter` unchanged and leave out `page`. Stop when a page comes back empty.

Filter names use snake_case. The full list is in the docs: https://marketplace.gohighlevel.com/docs/2021-07-28/ghl/opportunities/search-opportunities-advanced

The older `GET /opportunities/search` endpoint is deprecated.

### Create an Opportunity

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/opportunities/' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "pipelineId": "PIPELINE_ID",
    "locationId": "LOCATION_ID",
    "name": "Deal name",
    "pipelineStageId": "STAGE_ID",
    "status": "open",
    "contactId": "CONTACT_ID",
    "monetaryValue": 1500
  }'
```

### Update an Opportunity

```bash
curl --request PUT \
  --url 'https://services.leadconnectorhq.com/opportunities/OPPORTUNITY_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "status": "won",
    "monetaryValue": 2000
  }'
```

---

## Conversations

### Search Conversations

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/conversations/search?locationId=LOCATION_ID&contactId=CONTACT_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

### Send a Message

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/conversations/messages' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Content-Type: application/json' \
  --header 'Version: 2021-07-28' \
  --data '{
    "type": "SMS",
    "contactId": "CONTACT_ID",
    "message": "Hi, this is a test message"
  }'
```

Change `type` to `"Email"` for email. Email messages also need `subject` and `html` fields.

---

## Calendars and Appointments

### Get Calendars

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/calendars/?locationId=LOCATION_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

### Get Appointments

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/calendars/events?locationId=LOCATION_ID&calendarId=CALENDAR_ID&startTime=1700000000000&endTime=1700604800000' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

`startTime` and `endTime` are Unix timestamps in milliseconds. You need one of `calendarId`, `userId` or `groupId`.

---

## Locations (Sub-accounts)

### Get a Location

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/locations/LOCATION_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

### Search Locations (Agency Level)

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/locations/search?companyId=COMPANY_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

---

## Users

### Search Users in a Location

```bash
curl --request GET \
  --url 'https://services.leadconnectorhq.com/users/search?companyId=COMPANY_ID&locationId=LOCATION_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

`companyId` is required. The older `GET /users/?locationId=` endpoint is deprecated.

---

## Workflows

### Add a Contact to a Workflow

```bash
curl --request POST \
  --url 'https://services.leadconnectorhq.com/contacts/CONTACT_ID/workflow/WORKFLOW_ID' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --header 'Version: 2021-07-28'
```

---

## Finding IDs

Most operations require IDs. Here's where to find them:

- **locationId**: In GHL, go to Settings > Business Profile. Also visible in the URL when you're inside a sub-account. Or use the Search Locations endpoint.
- **contactId**: Visible in the URL when you're viewing a contact in GHL (e.g. `contacts/detail/CONTACT_ID`). You can also search via the API by email or phone.
- **pipelineId and stageId**: Visible in the URL when you're viewing a pipeline in GHL. Or use the Get Pipelines endpoint.
- **custom fields**: Use the field key rather than the ID when updating contacts. The key is the part after `contact.` in the merge tag (e.g. `{{contact.my_custom_field}}` means the key is `my_custom_field`). If you do need the ID, use the Get Custom Fields endpoint.
- **workflowId**: Go to Automation > Workflows in GHL, click on the workflow, and the ID is in the URL.

---

## Pagination

Different endpoints use different pagination approaches:

**POST /contacts/search** uses page-based pagination. Set `page` and `pageLimit` in the request body. Increment `page` to get the next batch. The maximum is 500 per page and 10,000 records in total. To go further, use `searchAfter` with the value from the last contact you received.

Limits vary by endpoint, so check the docs page for the one you're using.

---

## Moving to v4

HighLevel released `v4` on 23 December 2026. These changes affect the examples above:

| Example | 2021-07-28 | v4 |
|---|---|---|
| Create or upsert a contact | `locationId` in the body | `locationId` removed from the body for a sub-account token. Any other token still has to send it |
| Update a contact | `PUT /contacts/{contactId}` | `PATCH /contacts/{contactId}`, with no `locationId` in the body |
| Remove tags | `DELETE /contacts/{contactId}/tags` | `POST /contacts/{contactId}/tags/remove` |
| Add to a workflow | `POST /contacts/{contactId}/workflow/{workflowId}` | `POST /contacts/{contactId}/workflows/{workflowId}` |
| Get custom fields | `GET /locations/{locationId}/customFields` | `GET /custom-fields/?objectKey=contact&documentType=FIELD` |
| Write custom field values on a contact | `fieldValue` (`field_value` still accepted) | `fieldValue` only |
| Read custom field values on a contact | `value` in the response | `fieldValue` in the response |
| Create or update an opportunity | | `monetaryValue` must be a number, 0 or more |

This table doesn't cover every change. Read the [migration guide](https://marketplace.gohighlevel.com/docs/migration-guide) and test before you switch live traffic.

---

## Full API Reference

This covers the most common endpoints. The full API includes many more (forms, surveys, invoices, payments, courses, social planner, funnels, and more).

For anything not listed here, check the official docs: https://marketplace.gohighlevel.com/docs/
