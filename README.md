<div align="right">

**English** | [עברית](README.he.md)

</div>

# NodeBB Post Follow

**Follow individual posts — not entire topics.**

NodeBB Post Follow lets users subscribe to specific posts and choose exactly which events matter to them. Get notified when a followed post is edited, deleted, restored or receives a direct reply, without having to watch every post in its topic.

It also includes automatic following rules, bulk actions, a private followed-posts page, notification controls, moderation-aware cleanup, an admin dashboard and an optional REST API.

## Why follow a post?

NodeBB's built-in topic watching follows a whole conversation. Sometimes that is more than a user wants: perhaps they only need to know when one important answer changes, when a particular post receives a reply, or when a deleted post is restored.

This plugin adds a more focused option. Users can follow one post, customize the events for that post, and manage all their followed posts from one place.

## Screenshots

The red frames highlight the plugin's additions to NodeBB. Personal details are blurred.

### Follow a post

The bell appears beside the reply action on each post. Use it to follow or unfollow, and open the adjacent options menu to choose which events to receive.

![Follow button and per-post options](docs/screenshots/en-post-bell.png)

### Manage followed posts

The **Posts I Follow** profile page brings followed posts together. Filter, sort, adjust individual settings or remove follows in bulk.

![Posts I Follow page](docs/screenshots/en-followed-posts.png)

### Personal preferences

Users can enable automatic following and choose how they want to receive notifications about followed posts.

![User notification and automatic-follow settings](docs/screenshots/en-user-settings.png)

### Administration

Administrators can configure limits, exclusions, cleanup and other plugin-wide behaviour from the ACP.

![Post Follow administration settings](docs/screenshots/en-admin.png)

## Features

### 1. Follow individual posts

- A compact **bell button** is added beside the reply button on every post.
- Click the bell to follow or unfollow. A short toast confirms the action; following itself does not create a notification.
- A nearby options menu lets users choose any combination of:
  - Post edits
  - Post deletion
  - Post restoration
  - Direct replies to the post
  - Changes to the post's topic: moving, locking, pinning, and changing its title when the followed post is the topic's first post
- At least one event must remain selected.
- New follows start with **edits only** by default.

### 2. Bulk-follow actions

From a topic, users can follow in one action:

- All of their own posts in the topic
- All posts by the selected author in the topic
- Every post in the topic

The configured follow limit still applies.

### 3. A private “Posts I Follow” page

A dedicated page in the user's profile shows their followed posts. It is visible only to that user and provides:

- Filtering by category and topic title
- Sorting by recently followed, recently edited, post date or topic
- Status indicators for deleted posts and deleted or locked topics
- Per-post event settings
- **Unfollow all**
- **Unfollow deleted / locked**

### 4. Automatic following

Users can configure automatic following in their account settings:

- Posts they create
- Posts they reply to or quote
- Posts they bookmark

Users can choose the events they want to follow for these automatically followed posts.

### 5. Clear, controlled notifications

- A separate notification preference is added: **When something happens to a post I follow**.
- Users can choose on-site notifications, email, both or none.
- While a notification for the same post and event remains unread, another notification for that same post/event is not sent to that user.
- The author of an edit does not receive a notification about their own edit.
- Users who no longer have permission to read the topic are skipped.

### 6. Works alongside NodeBB topic watching

The plugin is designed to avoid duplicate edit and reply notifications.

When a user watches a topic and has the corresponding NodeBB core notification enabled, the plugin skips its own edit or reply notification for that user. If the user watches the topic but has disabled that core notification — or does not watch the topic — the plugin can still notify them about the specific post they follow.

Deletion and restoration notifications are sent by this plugin and are not suppressed by this rule.

This makes it possible, for example, to receive replies across a watched topic while receiving edit notifications for one particular post.

### 7. Administration and safeguards

The **ACP → Plugins → Post Follow** page includes:

- **Per-user follow limit:** 500 by default; set to 0 for unlimited follows.
- **Group exemptions:** selected groups can be exempted from the limit.
- **Existing follows are preserved:** changing the limit does not remove existing follows.
- **Statistics:** total follows, followed posts, users following posts, most-followed posts and notification counts by event.
- **Follow exclusions:** disable the bell and notifications for selected categories, topics or individual posts. Existing follows are retained.
- **Minimum edit size:** ignore very small edits (3 changed characters by default); set to 0 to notify about every edit.
- **Automatic cleanup:** a daily task removes follows for posts that no longer exist. Follows of deleted posts or posts in deleted topics are removed after a grace period (30 days by default; set to 0 to keep them).
- **Manual cleanup:** administrators can run cleanup immediately from the ACP.

Follow data is also removed when a post is permanently deleted or a user is deleted.

### 8. Optional REST API and plugin integration

The REST API is **disabled by default** and can be enabled in the plugin settings.

Available endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/v3/plugins/post-follow/posts` | List the current user's followed posts |
| GET | `/api/v3/plugins/post-follow/posts/:pid` | Get follow settings for a post |
| PUT | `/api/v3/plugins/post-follow/posts/:pid` | Create or update a follow |
| DELETE | `/api/v3/plugins/post-follow/posts/:pid` | Remove a follow |

Requests are authenticated with a NodeBB API token or an authenticated session. The API follows the same permissions, follow limits and exclusions as the website.

Other plugins can use the exported API:

```js
const PostFollow = require.main.require('nodebb-plugin-post-follow').api;

await PostFollow.follow(uid, pid, settings);
await PostFollow.unfollow(uid, pid);
const isFollowing = await PostFollow.isFollowing(uid, pid);
const followedPids = await PostFollow.getFollowedPids(uid);
```

The plugin also emits:

- `action:post-follow.follow`
- `action:post-follow.unfollow`

## Installation

Install the plugin in your NodeBB installation directory:

```bash
npm install github:hershaleh/nodebb-plugin-post-follow
```

Then activate **Post Follow** in the Admin Control Panel under **Extend → Plugins**, and rebuild and restart NodeBB:

```bash
./nodebb build
./nodebb restart
```

> The GitHub installation command is provided while the package is being prepared for its npm release. The installation instructions will be updated to the npm package once it is published.

## Compatibility

- **NodeBB:** 4.x (the plugin has been checked against the NodeBB 4.16 source)
- **Theme:** designed for the Bootstrap 5-based default theme, Harmony
- **Node.js:** 18 or later

The bell is integrated into the post actions bar beside the reply action.

## Languages

The plugin includes:

- English (`en-GB`)
- Hebrew (`he`)
- Arabic (`ar`)
- Russian (`ru`)
- Spanish (`es`)

The Arabic, Russian and Spanish translations were machine-translated. Corrections from native speakers are welcome.

To contribute a translation, edit `languages/<code>/post-follow.json` and open a pull request or issue. To add a language, copy `languages/en-GB` to a folder named with the relevant NodeBB language code and translate the values. Keep the `%1`, `%2`, `%3` placeholders and the `<strong>` tags intact. Missing languages fall back to English.

## Testing

Run the fast test suite:

```bash
npm test
```

It uses Node.js's built-in test runner and does not require NodeBB or additional dependencies.

The suite includes:

- **Static checks** (`test/static.test.js`): JavaScript syntax, hook declarations, required files, translation keys and placeholders.
- **Logic tests** (`test/logic.test.js`): the actual `library.js` logic running against an in-memory mock of NodeBB's database, users, topics, posts and notifications.

**Important:** these tests do not prove that the plugin works in a live NodeBB installation. Real hook timing, notification delivery, templates, routes, permissions and browser behaviour are outside the scope of the mock-based tests.

### Integration tests with a real NodeBB

The `test/integration/` suite uses a real NodeBB installation and Redis to test hooks, posts, topics, notifications and HTTP routes.

Run it with:

```bash
NODEBB_DIR=/path/to/nodebb npm run test:integration
```

The target NodeBB installation must:

1. Be fully installed and configured.
2. Use a separate `test_database` in `config.json`.
3. Include `"test_plugins": ["nodebb-plugin-post-follow"]` in `config.json`.
4. Have this plugin installed in its `node_modules`.

**Warning:** the integration tests empty the configured `test_database`. Never point them at a production database.

The test runner checks the prerequisites before running. The GitHub Actions workflow (`.github/workflows/test.yml`) sets up and runs the integration tests automatically on pushes.

The browser UI — including the bell, options menu and ACP help popovers — is not covered by automated tests and should be checked manually.

## Contributing

Bug reports, suggestions, translation improvements and pull requests are welcome:

- [Open an issue](https://github.com/hershaleh/nodebb-plugin-post-follow/issues)
- [Browse the source code](https://github.com/hershaleh/nodebb-plugin-post-follow)

## License

[MIT](LICENSE)
