ezForum is a lightweight, PHP and MySQL discussion forum based on the discontinued SEO-Board 1.1.0 project. This page summarizes the features currently available in the script.

## Forum structure and access

- Organize discussions into categories, forums, and subforums.
- Configure forums as private, read-only, or post-only.
- Choose whether guests can post in a forum.
- Restrict private forums to selected user accounts.
- Allow HTML in selected forums.
- Sort selected forums by topic creation time.
- Display forum and topic counts, latest-post details, and optional forum statistics.

## Topics and posts

- Create topics and reply to existing discussions, subject to forum permissions.
- Preview a post before publishing it.
- Mark topics as sticky or locked, and move topics between forums.
- Highlight new topics and show the latest discussions on the forum home page.
- Browse topics and posts across multiple pages.
- Format post content with BBCode and smilies. See the [BBCode guide](BBCode) for supported tags.

## Search and feeds

- Search posts in forums available to the current user. Guests cannot use the search feature.
- Filter searches by forum and browse paginated results.
- Provide forum content through RSS and Atom feed endpoints.
- Support Apache `mod_rewrite` for search-engine-friendly URLs; session IDs are not placed in URLs.

## User accounts and profiles

- Register and sign in to a forum account.
- Edit account details, including email address, password, and timezone.
- Upload or remove a profile avatar.
- Add a profile biography and post signature, with separate options for BBCode and smilies.
- Choose whether to display avatars, signatures, and online status.
- View member profiles with registration date, post count, Forum Gold, and other profile details.
- Find topics by a specific member using the forum search.

## Moderation and administration

- Assign moderators and apply moderator permissions to forums.
- Lock, sticky, move, or remove topics and posts.
- Manage forum categories and their display order.
- Publish a forum announcement.
- Ban and unban users, email addresses, IP addresses, and IP ranges.
- Review a post's author IP address when authorized.
- Recount forum statistics and manage user accounts from the administration panel.

## Customization and localization

- Use language packs; English and Polish language files are included.
- Customize the forum's templates and styles in the `skin` directory.
- Configure forum behavior and access rules in `ez_options.php`.
- Use the bundled Bootstrap stylesheet and local image assets.

## Technical characteristics

- PHP application with a MySQL database, using the `mysqli` extension.
- Designed to run with PHP 8.4 or later and MySQL 8.4 or later, according to the project requirements.
- `zlib` is needed only when gzip compression is enabled.
- Free for personal and commercial use, as stated in the project README.
