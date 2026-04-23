If you've just installed Co-Authors Plus, you might notice that the bylines are being added in the backend but aren't appearing on the frontend. You'll need to add the template tags to your theme before the bylines will appear.

WordPress offers template tags like [the_author()](https://developer.wordpress.org/reference/functions/the_author/) and [the_author_posts_link()](https://developer.wordpress.org/reference/functions/the_author_posts_link/) to display byline information associated with each post. You might see these inside files like single.php and author.php.

Co-Authors Plus has similar template tags for displaying multiple bylines. These are located in the template-tags.php file. Use the Co-Authors Plus template tags to list co-authors anywhere you'd normally list the author.

> **Block themes and the block editor:** if you're on a block theme or want editorial flexibility over the byline markup, the [Co-Authors blocks](./Blocks) are usually the better fit. They receive the same post context and expose the same data without hand-editing PHP templates. The template tags remain first-class for classic themes and for places where you need programmatic output.
>
> **REST API:** to read co-authors from JavaScript or an external client, the core `coauthors` field on the post resource (`GET /wp/v2/posts/{id}`) and the plugin's `coauthors/v1/authors-by-term-ids` endpoint will usually serve you better than calling template tags server-side.

## Commonly used template tags

Each of these template tags will present different aspects of the multiple bylines. For instance, the first will display the first and last name of each co-author without any links. The second will display the first and last name of each co-author linking back to their author profile page. And so on.

```
/**
 * Outputs the co-authors display names, without links to their posts.
 * Co-Authors Plus equivalent of the_author() template tag.
 *
 * @param string $between Delimiter that should appear between the co-authors
 * @param string $betweenLast Delimiter that should appear between the last two co-authors
 * @param string $before What should appear before the presentation of co-authors
 * @param string $after What should appear after the presentation of co-authors
 * @param bool $echo Whether the co-authors should be echoed or returned. Defaults to true.
 */
function coauthors( $between = null, $betweenLast = null, $before = null, $after = null, $echo = true ){
	return coauthors__echo( 'display_name', 'field', array(
		'between'     => $between,
		'betweenLast' => $betweenLast,
		'before'      => $before,
		'after'       => $after
	), null, $echo );
}
```

```
/**
 * Outputs the co-authors display names, with links to their posts.
 * Co-Authors Plus equivalent of the_author_posts_link() template tag.
 *
 * @param string $between Delimiter that should appear between the co-authors
 * @param string $betweenLast Delimiter that should appear between the last two co-authors
 * @param string $before What should appear before the presentation of co-authors
 * @param string $after What should appear after the presentation of co-authors
 * @param bool $echo Whether the co-authors should be echoed or returned. Defaults to true.
 */
function coauthors_posts_links( $between = null, $betweenLast = null, $before = null, $after = null, $echo = true ){
	return coauthors__echo('coauthors_posts_links_single', 'callback', array(
		'between'     => $between,
		'betweenLast' => $betweenLast,
		'before'      => $before,
		'after'       => $after
	), null, $echo );
}
```

```
/**
 * Outputs the co-authors display names, with links to their websites if they've provided them.
 *
 * @param string $between Delimiter that should appear between the co-authors
 * @param string $betweenLast Delimiter that should appear between the last two co-authors
 * @param string $before What should appear before the presentation of co-authors
 * @param string $after What should appear after the presentation of co-authors
 * @param bool $echo Whether the co-authors should be echoed or returned. Defaults to true.
 */
function coauthors_links($between = null, $betweenLast = null, $before = null, $after = null, $echo = true ) {
	return coauthors__echo('coauthors_links_single', 'callback', array(
		'between'     => $between,
		'betweenLast' => $betweenLast,
		'before'      => $before,
		'after'       => $after
	), null, $echo );
}
```

## Integrating template tags into your theme

To integrate Co-Authors Plus, you’ll want to replace existing author template tags in your theme with a simple conditional that uses the Co-Authors Plus template tags if Co-Authors Plus is available. The conditional prevents your site from breaking if Co-Authors Plus isn’t activated.

For example, here’s how you would update `the_author_posts_link()` to instead use `coauthors_posts_links()`:

```
if ( function_exists( 'coauthors_posts_links' ) ) {
    coauthors_posts_links();
} else {
    the_author_posts_link();
}
```

However, the example above is a relatively simplistic way of presenting bylines. There's a good chance your theme will need an adaptation of it.

### Classic themes

For a classic theme that already wraps `the_author_posts_link()` in its own function, filtering the output is often the least-invasive change. For example:

```php
add_filter( 'the_author_posts_link', function( $markup ) {
	if ( ! function_exists( 'coauthors_posts_links' ) ) {
		return $markup;
	}

	return coauthors_posts_links( null, null, null, null, false );
} );
```

### Block themes

Use the [Co-Authors blocks](./Blocks) in your byline template parts. No PHP required.

## Create a list of all co-authors

Use the  `coauthors_wp_list_authors()` template tag. This accepts many of the same arguments as `wp_list_authors()`. Look in template-tags.php for more details.


## Adding co-authors to custom post types

To ensure posts with your CPT are counted, use the `coauthors_count_published_post_types` filter.

    add_filter( 'coauthors_count_published_post_types', function( $post_types ) {
       $post_types[] = 'my_cpt_slug';
       return $post_types;
    } );

To display the metabox on your CPT, either call `register_post_type()` with `$args['supports']` containing `'author'`, or call `add_post_type_support( 'my_cpt_slug', 'author' );`