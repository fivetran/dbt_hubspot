## Decision Log

### Joining email events to contacts that share an email address
More than one contact can hold the same email address, for example a deleted contact and a live contact. To keep one row per event, each email event joins to one contact:

1. A live contact before a deleted contact.
2. Then the most recently created contact.

A live contact wins even if it was created after the event. A contact is often deleted and recreated, and the contact table has no deletion date. So the current state wins. Email metrics in `hubspot__contacts`, `hubspot__contact_lists`, and `hubspot__daily_contact_history` follow that contact, so the other contacts on the address get none. For details, see [issue #235](https://github.com/fivetran/dbt_hubspot/issues/235).

### Deals with more than one owner ID
A HubSpot deal typically has a single primary owner, so `owner_id` usually holds one integer ID. Sometimes, though, a deal syncs with two or more owner IDs in `owner_id`, separated by a semicolon (for example, `35252170;44023296`). Before v1.11.2, this value broke the owner join in `int_hubspot__deals_enhanced` on warehouses that implicitly cast it to a number, such as Snowflake.

When a deal has more than one primary owner ID, we match it to the **first** ID in the list. That owner's fields (for example, `owner_email_address` and `owner_full_name`) appear in `hubspot__deals`.

We chose the first ID because:
- HubSpot doesn't define which of these IDs is the primary owner or what order they're in, so any choice is a convention. The first ID is the simplest one to choose.
- Returning one row per owner breaks the one-row-per-deal grain of `hubspot__deals` and `hubspot__deal_stages`, and double-counts deal amounts.

The `owner_id` column keeps the original value, so you can still see every owner ID on the deal.
