# Postia for ChatGPT, Claude Code and Codex

Postia's MCP server is at `https://mcp.postia.app`. Sign-in is OAuth: the
first time, the browser opens Postia, you sign in and press Allow. Connected
assistants are listed, and can be disconnected, in Postia > Settings >
Account > AI assistants.

## Connecting

[Install Postia in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b23f907334881919c5e22ea3af16db0)

Open the plugin page and install Postia. When prompted, sign in to Postia
and allow access. Try “List my connected channels and prepare a draft for
the first one. Show me the preview without publishing or scheduling it.”

See the [setup guide](https://postia.app/help/ai/) for Claude, Claude Code,
Codex and other MCP clients.

## What the tools can do

The server acts on your own Postia account and, through it, on the social
accounts you connected to Postia. Most tools only read or save drafts, but
some send posts out in your name, delete things or make public links. Here is
each kind, so you know what you are allowing.

**Publish and send to your social networks.** These put posts on your
connected accounts, where other people see them:

- `publish_post` sends a draft out now.
- `schedule_post` queues a draft; Postia sends it by itself at that time.
- `send_on` sends a post that already went out to more channels.
- `retry_publication` sends a failed or skipped delivery again.
- `save_relay_rule` and `set_relay_rule_active` create and switch on
  autoposting rules. A rule keeps sending new posts from one channel on to
  others by itself, with no further question, until it is switched off or
  deleted.
- `update_post` on a scheduled post changes what will go out, and a post made
  with `repeat` keeps sending copies until `stop_repeat` ends it.

**Delete.**

- `take_down` deletes a published post from a social network. This cannot be
  undone.
- `delete_post` deletes a post from Postia (not from the networks).
- `remove_media` detaches an attachment and deletes its file; `remove_cover`
  drops a video cover; `remove_video_music` takes your track off a video.
- `delete_channel_set`, `delete_folder`, `delete_hashtag_set`,
  `delete_signature`, `delete_watermark` and `delete_relay_rule` delete those
  items from Postia.

**Share and change access.**

- `create_share_link` makes a public link to a post's preview that anyone who
  has the link can open without a Postia account; `revoke_share_link` stops it
  working.
- `set_channel_active` switches a connected channel off or on; an off channel
  gets nothing.

**Change your Postia setup, without sending anything.** `create_post`,
`update_post` on drafts, `duplicate_post`, `start_upload`,
`finish_upload`, `upload_media_base64`, `add_media_from_url`,
`add_cloud_file`, `set_media_alt`, `generate_subtitles` and `update_subtitles` (Studio and Agency plans), `reorder_media`, `unschedule_post`, `stop_repeat`, `move_to_folder`, the
`save_*` and `set_default_*` tools, `update_watermark`,
`save_setting_defaults`, `rename_channel` (in Postia only),
`set_default_destination`, `mark_notifications_read` and `refresh_analytics`.

**Read only.** The `list_*` and `get_*` tools, `preview_post`, `browse_cloud`,
`search_places` and `search_music` change nothing.

**Payments.** No tool pays, buys or changes your plan. `get_plan` only reads
it; plans are changed in the Postia app.

The tools that send or delete are marked as such in their MCP annotations
(`openWorldHint`, `destructiveHint`), and `publish_post`, `schedule_post`,
`send_on`, `retry_publication`, `take_down` and `save_relay_rule` tell the
assistant to confirm with you first.

## Tools

list_channels, get_network_settings, get_setting_choices,
get_composer_library, list_posts, get_post, create_post, update_post,
preview_post, start_upload, finish_upload, upload_media_base64,
add_media_from_url, set_media_alt, generate_subtitles, get_subtitles, update_subtitles, reorder_media, remove_media, remove_cover, set_video_music, remove_video_music, schedule_post, publish_post,
unschedule_post, stop_repeat, search_places, search_music, retry_publication, duplicate_post, delete_post,
get_removable, take_down, send_on, create_share_link, revoke_share_link,
list_cloud_drives, browse_cloud, add_cloud_file, list_channel_sets,
save_channel_set, delete_channel_set, save_folder, delete_folder,
move_to_folder, save_hashtag_set, delete_hashtag_set, save_signature,
set_default_signature, delete_signature, update_watermark,
set_default_watermark, delete_watermark, get_setting_defaults,
save_setting_defaults, list_relay_rules, save_relay_rule,
set_relay_rule_active, delete_relay_rule, get_relay_history,
set_channel_active, rename_channel, set_default_destination,
list_notifications, mark_notifications_read, get_plan,
get_audience, get_post_stats, get_publishing_stats, refresh_analytics (on plans with analytics).
Posts are drafts until publish_post or schedule_post.
