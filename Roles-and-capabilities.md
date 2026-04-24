Co-Authors Plus leans on WordPress's built-in capability system rather than defining its own roles. The plugin's permission surface is small — four questions, each of which can be answered by a capability or remapped via a filter.

This page explains each question, which capabilities answer it by default, and how to change that answer for a custom role or a specific user.

## The four questions

### 1. Can this user assign or remove co-authors on a post?

**Default answer:** yes if the user has `edit_others_posts` (typically Editors and Administrators).

**The code path:** `CoAuthors_Plus::current_user_can_set_authors()`. The method computes an answer from core capabilities, then passes it through the `coauthors_plus_edit_authors` filter for final say. The meta box, the REST write endpoints, and the `/coauthors/v1/search` endpoint all funnel through this method, so changing it here changes every author-editing surface at once.

**How to change it:**

```php
// Let any user who can edit the post manage its co-authors.
add_filter( 'coauthors_plus_edit_authors', function ( $can ) {
    if ( $can ) {
        return $can;
    }
    return current_user_can( 'edit_posts' );
} );
```

Prefer adjusting the capability map (`add_cap`/`remove_cap` on the role) when you want the change to stick across upgrades and show up in role-editing plugins. Use the filter for narrower, context-sensitive rules.

### 2. Can this WP user appear in the author-picker autocomplete?

**Default answer:** yes if the user has `edit_posts` (Contributors and above).

**The code path:** inside `CoAuthors_Plus::search_authors()`, the capability is fetched via the `coauthors_edit_author_cap` filter and handed to `get_users()`. Users who don't have the capability are silently excluded from search results.

**How to change it:**

```php
// Allow users with a custom 'byline_eligible' cap to be picked as co-authors.
add_filter( 'coauthors_edit_author_cap', function () {
    return 'byline_eligible';
} );
```

This does not affect guest authors — they always appear in the picker regardless of any WP user capability, because they don't have a linked user account in the first place.

### 3. Can this user view or edit guest-author profiles?

**Default answer:** yes if the user has `list_users` (typically Administrators).

**The code path:** `CoAuthors_Guest_Authors::$list_guest_authors_cap` is set from the `coauthors_guest_author_manage_cap` filter at construction time. The Guest Authors admin list, individual guest-author edit screens, and the delete flow all check against this stored capability.

**How to change it:**

```php
// Let Editors manage guest authors without elevating to Administrator.
add_filter( 'coauthors_guest_author_manage_cap', function () {
    return 'edit_others_posts';
} );
```

### 4. Can this user see a co-author's biography in REST responses?

**Default answer:** yes if the user has `edit_posts`.

**The code path:** inside `conditionally_hide_author_term_description()`, the required capability comes from the `coauthors_rest_view_description_cap` filter. Users who fail the check still receive the author object — they just get an empty `description`.

**How to change it:**

```php
// Expose bios to everyone — necessary for public author pages on some themes.
add_filter( 'coauthors_rest_view_description_cap', function () {
    return 'read';
} );
```

## The capabilities CAP relies on, at a glance

| Question | Default capability | Filter |
|---|---|---|
| Assign/remove co-authors on a post | `edit_others_posts` | `coauthors_plus_edit_authors` (boolean override) |
| Appear in author-picker autocomplete (WP users only) | `edit_posts` | `coauthors_edit_author_cap` |
| Manage guest-author profiles | `list_users` | `coauthors_guest_author_manage_cap` |
| See co-author bios in REST | `edit_posts` | `coauthors_rest_view_description_cap` |

Plus the core capabilities CAP inherits rather than reimplementing: `edit_post` / `read_post` / `delete_post` are checked as-needed against specific post IDs, using WordPress's built-in meta-cap map.

## Roles in a typical installation

With default capabilities, you can expect:

- **Administrator** — everything above.
- **Editor** — assign/remove co-authors; appear in picker; view bios. Cannot manage guest-author profiles by default (no `list_users`).
- **Author** — appear in picker; view bios. Cannot assign co-authors (no `edit_others_posts`).
- **Contributor** — appear in picker; view bios. Cannot assign co-authors.
- **Subscriber** — none of the above. Guest authors are not subscribers by default; the "subscriber" role is not how you model a byline-without-account.

## Patterns for custom roles

### "Section editor" — can assign co-authors but not manage guest-author profiles

Default Editor already behaves this way. No changes needed.

### "Byline coordinator" — can manage guest-author profiles without touching users

Grant the custom role just enough to pass CAP's guest-author checks:

```php
$role = get_role( 'byline_coordinator' );
$role->add_cap( 'list_users' );        // CAP's default guest-author cap
$role->add_cap( 'edit_others_posts' ); // so they can also assign guest authors on posts
```

Or leave `list_users` off the role entirely and remap the guest-author capability instead:

```php
add_filter( 'coauthors_guest_author_manage_cap', fn () => 'manage_guest_authors' );
```

Then grant `manage_guest_authors` to the coordinator role. This keeps CAP's surface decoupled from the general-purpose `list_users` cap, which controls lots of unrelated admin screens.

### "Restricted guest" — can view public bylines but nothing else

Default Subscriber with `coauthors_rest_view_description_cap` lowered to `'read'` gives you public bio access without broader capability changes.

## What CAP doesn't do

- It doesn't add, remove or rename roles. Every capability it cares about is a core WordPress capability (or one you've defined), which means role editors, membership plugins and the Members plugin all Just Work with CAP's caps.
- It doesn't enforce capabilities at the data layer. A post's co-author terms are visible to anyone who can query the taxonomy — including via the core taxonomy REST endpoints. The filters above restrict the plugin's *UIs* and *its own REST endpoints*; if you're exposing author taxonomy data through a custom endpoint of your own, apply your own checks.
- It doesn't isolate guest authors per role. A guest author created by one administrator can be edited by any user with the guest-author manage capability. That's usually what you want; if you need per-user ownership of profiles, post-level caps on the `guest-author` post type are the right layer.

## See also

- [Hooks and filters](Hooks-and-filters) — the full list of CAP's extension points.
- [REST API](REST-API) — how the permission callbacks compose from the capabilities above.
