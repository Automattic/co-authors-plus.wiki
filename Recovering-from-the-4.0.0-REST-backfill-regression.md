Co-Authors Plus 4.0.0 shipped a bug that could silently remove guest authors from published posts and replace them with the original `post_author`. This page explains how to tell whether your site was affected, how to stop further damage, and how to recover the affected posts.

The fix is in Co-Authors Plus 4.0.1 — upgrade to that version or later before following any of the recovery steps below.

## What went wrong

4.0.0 added a filter on `rest_prepare_{post_type}` that tried to seed coauthor taxonomy terms for posts that predated the plugin. The filter checked whether the REST response contained a `coauthors` field and, if not, replaced the post's coauthor terms with a single term derived from `post_author`.

The check was response-based rather than database-based, so any authenticated REST request that narrowed the response — for example `GET /wp/v2/posts?_fields=id` — made the filter believe the post had no coauthors, even when it actually did. The filter then replaced every existing coauthor with the user named in `post_author`. The original coauthor assignments were not recorded anywhere before being overwritten.

See [issue #1241](https://github.com/Automattic/co-authors-plus/issues/1241) for the original report and reproducer.

## Who is affected

Your site is at risk if **all** of the following were true at any point while 4.0.0 was active:

- Guest authors or multi-author posts existed (sites that only use single, user-linked authors cannot see the bug by definition — the filter replaces multiple coauthors with `post_author`, which for single-author posts is usually the same user).
- Authenticated requests were being made against `/wp/v2/posts` or `/wp/v2/{custom-post-type}`. Common sources include Jetpack, the block editor data layer, headless front-ends, export scripts, cron jobs, staging sync tools, and any integration that uses an application password.
- At least one of those requests used `_fields` (or a plugin that injects `_fields` into responses it does not own) to narrow the response so that `coauthors` was excluded.

If you run a purely single-author, editor-only site with no REST-based automation, you are almost certainly unaffected. If you run a multi-author newsroom, a headless site, a site with an integrations layer, or anything with active application passwords, assume you may be affected until you have verified otherwise.

## Immediate actions

1. **Upgrade to 4.0.1 (or later).** The backfill filter is removed. Until the site is on 4.0.1, every affected REST request is still actively corrupting data.
2. **If you cannot upgrade immediately, block the filter.** Add the following to a must-use plugin so it runs before the REST route is handled:

   ```php
   add_action( 'init', function () {
       global $coauthors_plus;
       if ( ! $coauthors_plus ) {
           return;
       }
       foreach ( (array) $coauthors_plus->supported_post_types() as $post_type ) {
           remove_filter(
               "rest_prepare_{$post_type}",
               array( $coauthors_plus, 'backfill_coauthor_terms_in_rest' ),
               10
           );
       }
   }, 99 );
   ```

   This is a temporary workaround, not a substitute for upgrading.
3. **Audit and pause automation.** If you can identify the cron job, integration or tool that was issuing narrowed requests, consider pausing it until you have finished recovery, so you are not chasing a moving target.

## Detecting affected posts

There is no perfect signal, because the filter did not log anything and the pre-corruption state was not preserved. The shape of the damage is specific, though: every affected post ends up with **exactly one** coauthor term, and that term is the one derived from `post_author`.

The following WP-CLI command lists candidate posts — those whose current sole coauthor is the same user as `post_author`. This will match both genuinely-affected posts *and* legitimate single-author posts, so you will need to triage the results.

```sh
wp post list \
    --post_status=publish,future,draft,private \
    --post_type=post \
    --format=ids \
  | xargs -I{} wp eval "
        \$post = get_post({});
        \$terms = wp_get_object_terms( \$post->ID, 'author', array( 'fields' => 'slugs' ) );
        if ( 1 !== count( \$terms ) ) { return; }
        \$author = get_userdata( \$post->post_author );
        if ( ! \$author ) { return; }
        if ( 'cap-' . \$author->user_nicename === \$terms[0] ) {
            echo \$post->ID . PHP_EOL;
        }
    "
```

Replace `--post_type=post` with whatever post types have CAP support enabled.

**Narrowing the triage further:**

- **Compare to a snapshot.** If you have a backup of the `wp_term_relationships` and `wp_posts` tables from before 4.0.0 was installed, diffing the term assignments is the most reliable signal. Posts whose coauthor term changed between the snapshot and today are the ones to look at first.
- **Cross-reference with an editorial system.** If your newsroom keeps a spreadsheet, CMS, or asset-management record of who wrote each piece, compare the candidate list against that. Discrepancies are recoveries.
- **Look at modification times.** Posts whose `post_modified` sits inside the 4.0.0 window but whose `post_author` did not change there are suspicious — the term likely flipped to match the unchanged `post_author` via the bug rather than a deliberate edit.

## Recovering affected posts

Coauthor assignments are not captured per post revision, so there is no automatic way to roll back to the correct author list from the post record alone. Recovery has to come from somewhere that did preserve the information. In rough order of preference:

1. **Database backup taken before 4.0.0 was installed.** Restore the `wp_term_relationships` table (or just the rows for the affected object IDs) from the backup. This is by far the cleanest route.
2. **Staging or mirror site that was not on 4.0.0.** If you have a sibling environment that the broken REST traffic never hit, export its coauthor term assignments and import them into production.
3. **Editorial record of record.** Spreadsheet, CRM, asset manager, mastheads — whatever you already used as a source of truth for bylines. Reassign the affected posts from there, either via the post edit screen or by scripting against the `add_coauthors()` method:

   ```sh
   wp eval 'global $coauthors_plus; $coauthors_plus->add_coauthors( 123, array( "guest-author-slug-1", "guest-author-slug-2" ) );'
   ```

   If your editorial source of truth is a CSV or similar, a small shell loop driving `wp eval` is usually quicker than clicking through the UI. (The built-in `wp co-authors-plus assign-coauthors` is aimed at import migrations, not targeted recovery — it looks up authors via a post-meta key rather than taking the author list on the command line.)
4. **Accept the loss.** If none of the above exist, the original byline is gone. Document which posts are known to be affected and move on — silently shipping a partially-wrong byline is worse than acknowledging the gap.

Whichever route you take, re-run the detection query afterwards. It should return fewer candidates — ideally only genuinely-single-author posts.

## Verifying that you are out of the woods

Once the site is on 4.0.1:

1. Run the regression test scenario yourself. From a logged-in session that can edit posts, request `/wp/v2/posts/<id>?_fields=id` against a known multi-author post, then reload the post's editor or run the detection query from above. Coauthors should be unchanged.
2. Re-enable any automation you had paused.
3. Keep the detection query handy. If it ever starts returning more candidates than it did immediately after recovery, investigate — either an integration is corrupting things by a different route, or a rollback accidentally reinstated 4.0.0.

## If you need help

- File a follow-up issue on the plugin repo: [Automattic/co-authors-plus/issues](https://github.com/Automattic/co-authors-plus/issues).
- WP VIP customers: raise a ticket. The VIP Support team can help with database-level recovery from backups.

## A note on the broader pattern

The bug landed because a REST response filter made destructive writes to the database on a GET request, using the response shape (rather than the database) to decide whether to fire. That is worth remembering as a general shape to avoid: inferring persistent state from whatever happens to be in the current response is almost always a footgun, and write operations belong behind explicit, operator-initiated triggers — not on the request-handling path.
