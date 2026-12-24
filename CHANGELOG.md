# Changelog

All notable changes to `fopost` are documented here.

## Unreleased

### Added

- `linkedin-page` in `PLATFORMS` and the `Platform` type.
- `client.designs`: `list`, `create`, `get`, `update` (returns a `DesignSaveResult` with the
  `design` and the saved `version`), `delete`, `versions` (`include_document=True` adds
  each version's document), `restore_version`, `duplicate`, `export` (`png`, `jpg`, `pdf`,
  `mp4` or `gif` into the media library), `bulk_create` (one design per row), `posts`,
  `text_to_slides` and `from_post`. The design `document` is a plain dict.
- `client.fonts`: `list` (the built-in library plus a workspace's uploads), `upload` (a
  path, an open binary file, or `(filename, bytes, mime_type)`) and `delete`.
- `client.video_edits`: `ops`, `list`, `create` with `operations` as
  `{"op": ..., "params": {...}}` dicts or `VideoEditOperation`s, and `get`.
- `media.generate_alt_text(media_id)` returns an `AltTextResult`. Uses AI credits.
- Models `Design`, `DesignVersion`, `DesignSaveResult`, `DesignDeleteResult`,
  `DesignExport`, `DesignExportFile`, `DesignPost`, `TextToSlidesResult`, `SlideCover`,
  `SlidePoint`, `SlidesBrand`, `FontList`, `LibraryFont`, `LibraryFontFile`,
  `UploadedFont`, `VideoEdit`, `VideoEditOperation`, `VideoEditOpInfo`,
  `VideoEditResultMedia`, `VideoEditOutput`, `AltTextResult`, and the tuples
  `DESIGN_KINDS`, `VIDEO_EDIT_OPS`, `VIDEO_EDIT_STATUSES`.
- `posts.validate_bulk_import` and `posts.commit_bulk_import` take an optional `accounts`
  list (account ids or platform names), sent comma-separated and applied to every CSV row
  whose own `accounts` cell is empty.
- `inbox.resolve(workspace_id=, type=, account_id=None, before=None)` resolves every
  unanswered item of one type, optionally only on some accounts or only items dated before
  `before`, and returns how many changed. Nothing is sent to a platform.
- `inbox.list`, `inbox.threads` and `inbox.conversations` take `status` (`unanswered`,
  `replied` or `resolved`) and `since` (a `datetime` or ISO 8601 string), and `account_id`
  accepts a list of ids.
- X engagement: `inbox.repost`, `inbox.unrepost`, `inbox.bookmark` and `inbox.unbookmark`
  on X items (where `can_repost` / `can_bookmark` are true), `accounts.follow_x_user` and
  `accounts.unfollow_x_user` taking a numeric X user id and returning an `XFollowResult`,
  and the pass-through reads `accounts.get_x_post(post_id, account_id)` returning an `XPost`
  and `accounts.search_x_posts(q, account_id, max_results=None, next_token=None)` returning
  an `XSearchResult` with `posts` and `next_token`. The inbox item gained `reposted`,
  `bookmarked`, `can_repost` and `can_bookmark`. Actions and follows need the `inbox` and
  `publish` scopes, reads `inbox`; a spent X balance raises `PaymentRequiredError`
  (`platform_balance_spent`). Existing X accounts must be reconnected first, since the grant
  now asks for the bookmark and follow permissions and an older token answers a 409
  `reconnect_required`. Every one of these calls is an X API call metered to the workspace.
- Ads tracking (`ads` scope): `ads.send_conversions` is the Conversions API send with a
  required `idempotency_key` sent as the `Idempotency-Key` header (a reused key answers
  `replayed=True`), `ads.conversion_batches` lists stored batches with hashed identifiers,
  and `ads.upload_conversions` takes an optional `idempotency_key`. Events accept
  `eventId`, `actionSource`, `sourceUrl`, `externalId`, `clientIpAddress`,
  `clientUserAgent`, `clickId`, `browserId` and `contentIds`.
- Pixels: `ads.pixels`, `create_pixel` (the answer carries the install `code`),
  `get_pixel`, `update_pixel`, `share_pixel`, `pixel_stats` (last 28 days) and
  `event_match_quality`.
- Custom conversions: `ads.custom_conversions`, `create_custom_conversion`,
  `get_custom_conversion`, `update_custom_conversion`, `delete_custom_conversion`.
- Models `ConversionUploadResult`, `ConversionBatch`, `HashedConversionEvent`, `AdPixel`,
  `AdPixelDetail`, `PixelStats`, `PixelEventCount`, `EventMatchQuality`,
  `MatchKeyCoverage`, `CustomConversion`, `CustomConversionRule`, and the tuples
  `CONVERSION_ACTION_SOURCES`, `CUSTOM_CONVERSION_EVENT_TYPES`, `PIXEL_DATA_USE_SETTINGS`.

### Changed

- `ads.upload_conversions` returns a `ConversionUploadResult` (`id`, `accepted`,
  `event_count`, `replayed`) instead of a dict; read `result.accepted` rather than
  `result["accepted"]`.

### Removed

- **Breaking:** the `state`, `platform` and `q` filters on `inbox.list`, `inbox.threads` and
  `inbox.conversations`, and `sort="unanswered"`. Filter with `status` and `account_id`;
  `sort` is `newest` or `oldest`. `ChatAdapter.receive` takes `status` (default
  `unanswered`) in place of `state` and `platform`.
- **Breaking:** `client.blog` (`/v1/blog`: settings, website secret and test, keywords and
  articles), the `Blog*` models and `BLOG_*` constants, `ArticlePublishedPayload`, and
  `article.published` from the webhook event names. The API no longer serves them; articles
  are ordinary posts. `client.blogs` is unchanged.
- **Breaking:** the ads campaign tree, creatives, product catalogs and the Ad Library:
  `ads.account_tree`, create, get, update, delete and duplicate for campaigns, ad sets and
  network ads, `ads.creatives`, `create_creative`, `get_creative`, `delete_creative`, every
  catalog, product, feed, feed upload and product set method, `ads.library` and
  `ads.ad_library`, with the models only they returned (`AdAccountTree`, `AdCampaign`,
  `AdCampaignNode`, `AdSet`, `AdSetNode`, `NetworkAd`, `AdCreative`, `ProductCatalog`,
  `ProductCatalogsResult`, `CatalogProduct`, `CatalogProductsPage`, `CatalogBatchResult`,
  `ProductFeed`, `ProductFeedUpload`, `ProductSet`, `AdLibraryEntry`, `AdLibraryPage`). The
  API no longer serves them. `ads.create`, `ads.bulk_set_status` and the `/v1/ads/{id}`
  methods are unchanged.
- **Breaking:** from `client.ads.google`, keywords, keyword ideas and metrics, search terms,
  negative keyword lists, assets, asset groups, recommendations and the optimization score,
  with their `Google*` models. Bid strategies, the ad schedule, Local Services leads,
  conversions and `query` remain.

## 0.4.0 - 2026-10-18

### Added

- `client.queue`: `list_slots`, `create_slot`, `update_slot`, `delete_slot`, `next` and
  `preview` for the posting queue, and `schedule="queue"` on `posts.create` and `posts.update`
  to take the next free slot instead of a `schedule_at`.
- `client.connect_sessions`: `create` and `get` for hosted connect links (`ConnectSession`).
- `client.webhook_endpoints`: `list`, `create`, `update`, `delete`, `test`, `deliveries`,
  `get_delivery` and `redeliver` (`WebhookEndpoint`, `WebhookDelivery`, `WEBHOOK_EVENTS`). The
  name is deliberately not `webhooks`, which stays the signature-verification module.
- `client.automations`: `list`, `create`, `get`, `update`, `delete`, `toggle`, `stats`,
  `versions`, `get_version`, `restore_version`, `runs` and `get_run` (`Automation`,
  `AutomationVersion`, `AutomationRun`, `AutomationStats`, `AUTOMATION_TRIGGER_TYPES`).
- `client.logs.list` for the request log, with `meta.next_cursor` and `summary`
  (`RequestLogPage`).
- `posts.unpublish` (`UnpublishResult`) and bulk import: `posts.validate_bulk_import`,
  `posts.commit_bulk_import`, `posts.rollback_bulk_import`.
- `workspaces.create`, `workspaces.update`, `workspaces.delete`; `labels.create`, `labels.get`,
  `labels.update`, `labels.delete`.
- `accounts.toggle_primary`, `accounts.validate_credentials` and `accounts.refresh_token`
  (`AccountPrimary`, `AccountValidation`, `AccountTokenRefresh`).
- `accounts.list_communities`, `sync_communities`, `search_communities`, `add_community` and
  `remove_community` for X communities (`Community`, `CommunitySearchResult`).
- `media.list`, `media.upload` (multipart, up to 5 files) and `media.delete`; `MediaItem` carries
  the library-row fields (`workspace_id`, `mime_type`, `tags`, `folder_id`, `brand_role`, …).
- `analytics.overview`, `time_series`, `top_posts`, `labels`, `posts_table`, `posting_streak`,
  `demographics`, `inbox` and `collect`, typed as `AnalyticsOverview`, `AnalyticsTimeSeries`,
  `TopPost`, `LabelAnalytics`, `PostsTable`, `PostingStreakDay`, `AudienceDemographics`,
  `InboxAnalytics` and `AnalyticsCollectResult`.
- `Workspace.connect_redirect_domains` and `updated_at`; `Label.created_at` and `updated_at`.

## 0.3.0 - 2026-10-18

### Removed

- **Breaking:** `BlogSettings.auto_publish` and the `auto_publish` argument of
  `blog.update_settings` are gone. Nothing publishes without approval: a draft goes to
  `in_review` through `blog.submit_article` first.

### Added

- `accounts.list_reddit_subreddits`, `accounts.list_reddit_subreddit_rules`,
  `accounts.list_reddit_flairs` and `accounts.set_reddit_default_subreddit` for Reddit
  destinations (a flair id is valid only in its subreddit; `None` as the default falls back
  to the profile page), `validate.subreddit(account_id=..., name=...)` returning a
  `SubredditCheck` before a post exists, and `inbox.vote(item_id, direction)` with
  `"up"`, `"down"` or `"none"` to take a vote back. `SocialAccount.reconnect_required` and
  the inbox item's `vote` and `can_vote` are new fields.
- `client.blogs`: `list_blogs`, `list_articles`, `get_article`, `create_article`,
  `update_article`, `delete_article`, `list_products` and `update_product` reach the blogs,
  articles and products already on a connected site, addressed by the platform's own ids
  (`RemoteBlog`, `RemoteArticle`, `RemoteProduct`). `update_article` edits the live article
  in place and sends only the arguments passed. Reads need the `posts` scope, writes `publish`.
- `blog.suggest_seeds(workspace_id, seeds=None, prompt=None)` returns about 10 search terms
  from the blog goal and topics (`ai` scope; an empty balance raises `PaymentRequiredError`).
- `blog.submit_article` moves a draft, failed or rejected article to `in_review` (`posts`
  scope, 409 from any other state). `publish_article` and `publish_at` now need an article
  in review, so a draft is a 409 until it is submitted.
- `BlogSettings` carries `goal`, `focus_topics`, `avoid_topics` and `plan_run` (a
  `BlogPlanRun`), and `blog.update_settings` takes `goal`, `focus_topics` and `avoid_topics`.
  `BlogKeyword.fit_reason`, `BLOG_GOALS`, and `in_review` in `BLOG_ARTICLE_STATUSES`.
  `plan_keywords` no longer fills the calendar: setting a keyword to `planned` picks it, and
  `review_hold_days` is how many days before its date it starts being written.
- `media.limits(workspace_id=None)` returns an `UploadLimits` model: `max_file_bytes`,
  `multipart_max_file_bytes`, `max_files_per_upload`, `next_tier`, `allowed_types` and the
  source of the ceiling.
- `posts.create` and `posts.update` take `files` (paths, open binary files, or
  `(filename, bytes, mime_type)` tuples). Files that fit a multipart request go in one
  request to the post endpoint; larger files are uploaded directly and attached to the
  first content block.
- `media.presign` and `media.upload_direct` accept `folder_id`, `origin`, `brand_role`,
  `brand_voice_id` and `person_consent`. `PresignedUpload.max_file_bytes` reports the
  ceiling the slot was issued under.
- `FileTooLargeError` for HTTP 413 `file_too_large`, with `max_file_bytes`, `file_bytes`
  and `upgrade_url`.
- `client.blog`: settings, keyword planning and articles under `/v1/blog`, with the
  `BlogSettings`, `BlogKeyword`, `BlogArticle`, `BlogArticleFull` and `BlogArticleImage` models.
  The workspace travels as `workspace_id` on the query string; `test_website` returns the
  site's `http_status`.
- `fopost.webhooks.verify` (also exported as `verify_webhook`): verifies any FoPost webhook
  delivery over the raw body and returns the `{event, data, timestamp}` envelope, with the
  typed `ArticlePublishedPayload` for `article.published`.

### Changed

- Presign accepts files up to 5 GB; the limit now depends on the account rather than a
  fixed size.
- `ChatAdapter.verify_webhook` now runs on the shared `fopost.webhooks` verifier. Behaviour and
  error codes are unchanged.
