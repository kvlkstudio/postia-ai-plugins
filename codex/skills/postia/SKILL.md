---
name: postia
description: Write, schedule and publish social media posts through Postia. Use when the user wants to post to Telegram, Instagram, Facebook, Threads, X, LinkedIn, WordPress or other channels connected to Postia, to check what was scheduled or published, or to see how channels are growing and how deliveries went.
---

# Postia

The Postia MCP server acts on the user's own Postia account.

1. `list_channels` for the channel ids. Use only channels with `active: true`.
2. For each network in the post, `get_network_settings` (pass `network`) tells
   what it takes: privacy, audience, category, tags, playlist, first comment,
   poll, flair, link buttons… Fill every setting marked `required`, and the
   ones the user asked for. Settings with `choices_from` read their options
   from `get_setting_choices`. Signatures, watermarks, hashtag sets and
   folders come from `get_composer_library`.
3. `create_post` with the text and channel ids, plus `title` (YouTube, Reddit,
   Pinterest, blogs…), `settings`, and `channel_overrides` for a channel that
   needs its own text. It is saved as a draft; nothing goes out yet.
4. Attach files — pictures, videos, documents:
   - local files of any size: `start_upload`, then send the file's bytes
     in an HTTP PUT to its `upload_url`, then `finish_upload`;
   - small files when there is no shell: `upload_media_base64`;
   - a public https link to the file, or a Google Drive, Dropbox or
     OneDrive share link: `add_media_from_url`.
   Order of upload is the order in the carousel; `reorder_media` changes it.
   Give every picture `alt` (what it shows, for people who cannot see it)
   when attaching it, or later with `set_media_alt`. For a video cover, upload a
   picture with `as: "cover"`.
   Subtitles for a video: `generate_subtitles` (Studio and Agency plans only;
   check that `get_plan` lists `subtitles`, otherwise tell the user it needs an
   upgrade), then `get_subtitles` until `status` is `ready`, and
   `update_subtitles` to edit lines, position, size or style. They are burned
   into the video when the post publishes.
5. `preview_post` and fix what its `warnings` say (too long, dropped media,
   missing title). Show the user the final text and the channels, and ask
   before `publish_post` or `schedule_post`. Times are ISO 8601 with a time
   zone.
6. `get_post` afterwards shows where it went, with links and errors per
   channel; `retry_publication` resends a failed one, `duplicate_post` makes a
   new draft from an old post.
7. Repeating: `repeat: {"times": ["10:00"]}` in create_post sends it every
   day at 10:00 (several times go out soonest first, in the user's time
   zone); add `"every": 3, "unit": "day"` (or "week", "month") for every
   3 days and so on. Each send becomes a post of its own. `stop_repeat` ends it.
   A scheduled post can be changed with `update_post` without unscheduling;
   `scheduled_at` there moves it.
8. Places for Facebook and Instagram: `search_places`, then its value in
   the `place` setting. Music for an Instagram Reel: `search_music`, then its
   value in the `music` setting.

Beyond a single post:
- Already published: `get_removable` + `take_down` deletes it from a network,
  `send_on` sends it to more channels, `create_share_link` gives a preview
  link for someone to approve. Ask before take_down and send_on.
- Connected drives: `list_cloud_drives`, `browse_cloud`, `add_cloud_file`.
  Google Drive shows only the files the user chose for Postia in the app
  (From cloud, Google Drive); if nothing is there, ask them to choose some, or
  to send a share link for `add_media_from_url`.
- Channel sets (`list_channel_sets`, `save_channel_set`; `channel_set_id` in
  create_post), folders, hashtag sets, signatures, watermarks and per-network
  defaults (`save_setting_defaults`) can be managed too.
- Autoposting rules: `list_relay_rules`, `save_relay_rule`,
  `set_relay_rule_active`, `get_relay_history`. Ask before creating one.
- Video subtitles (Studio and Agency; `get_plan` lists `"subtitles"`):
  `generate_subtitles` transcribes a video attachment (up to 5 minutes) and
  burns captions into the video on publish; poll `get_subtitles` until status
  is `ready`, and use `update_subtitles` to edit lines, position, size or style.
- Community (Solo, Studio and Agency; `get_plan` lists `"community"`):
  `list_inbox_threads`, `get_inbox_messages`, `reply_inbox_message` for
  private messages, and `list_comments`, `reply_comment`, `hide_comment`,
  `delete_comment` for comments. Ask the user before sending a reply or
  deleting a comment.
- `list_notifications` answers "what failed?"; `get_plan` shows limits.

For numbers: `get_audience` is followers per channel over time;
`get_post_stats` is views, reach, likes, comments, shares, saves and clicks per
post, with totals; `get_publishing_stats` is Postia's own record of what was
published, failed or skipped. The first two come from the networks, and each
network decides what it reports: a missing number means it was not given, so do
not call it zero. All need a plan with analytics; if the call says it is not
part of the plan, tell the user it is in Postia under Plan.

The first call opens the browser to sign in to Postia and allow access. The user can disconnect the assistant in Postia: Settings > Account > AI assistants.
