# YRAL Analytics Events Reference

Complete reference of all analytics events tracked in the YRAL mobile app. Each event includes a `event` field (the event name) and a `feature_name` field (the category) in addition to the properties listed below.

---

## App

| Event Name | Properties |
|---|---|
| `first_app_launch` | `date_time` (String) |
| `splash_screen_viewed` | — |
| `app_onboarding_shown` | `onboarding_step` (AnalyticsOnboardingStep) |

**AnalyticsOnboardingStep**: `game_intro_start`, `balance_intro`, `rank_intro`, `game_intro_end`

---

## Auth / Signup / Login

| Event Name | Properties |
|---|---|
| `auth_screen_viewed` | `page_name` (SignupPageName) |
| `signup_clicked` | `page_name` (SignupPageName) |
| `signup_journey_selected` | `auth_journey` (AuthJourney) |
| `signup_initiated` | `auth_journey` (AuthJourney) |
| `signup_success` | `is_referral` (Boolean), `referrer_user_id` (String), `auth_journey` (AuthJourney), `affiliate` (String?) |
| `login_success` | `auth_journey` (AuthJourney), `affiliate` (String?) |
| `auth_failed` | `auth_journey` (AuthJourney), `affiliate` (String?) |
| `anonymous_auth_failed` | `affiliate` (String?), `reason` (String?) |
| `auth_session_state_changed` | `from_state` (AuthSessionState), `to_state` (AuthSessionState), `initiator` (AuthSessionInitiator), `cause` (AuthSessionCause), `flow` (AuthSessionFlow?) |
| `identity_transition` | `previous_distinct_id` (String), `new_distinct_id` (String), `reset_reason` (String) |
| `signup_nudge_dismissed` | `dismiss_action` (SignupNudgeDismissAction) |
| `phone_number_entered` | `country_code` (String), `phone_length` (Int) |
| `otp_request_initiated` | `attempt_number` (Int), `request_type` (OtpRequestType) |
| `otp_screen_viewed` | `phone_number` (String) |
| `otp_validation_result` | `validation_status` (OtpValidationStatus), `failure_reason` (String?), `phone_number` (String) |
| `otp_dismissed` | — |

**AuthJourney**: `google`, `apple`, `phone`

**SignupPageName**: `splash`, `home`, `menu`, `conversation`, `profile`, `video_creation`, `upload_video`, `leaderboard`, `tournament`, `create_influencer`

**AuthSessionState**: `authenticated`, `unauthenticated`

**AuthSessionInitiator**: `user`, `system`

**AuthSessionCause**: `refresh_token_missing`, `refresh_token_expired_or_invalid`, `refresh_access_token_failed`

**AuthSessionFlow**: `token_validation`, `token_refresh`

**SignupNudgeDismissAction**: `close`, `skip`

**OtpRequestType**: `initial`, `resend`

**OtpValidationStatus**: `success`, `failure`

---

## Home / Feed

| Event Name | Properties |
|---|---|
| `home_page_viewed` | `affiliate` (String?) |
| `bottom_navigation_clicked` | `category_name` (CategoryName) |
| `feed_toggle_clicked` | `feed_type` (FeedType), `is_expanded` (Boolean) |
| `feed_loader_shown` | `duration_ms` (Long) |

**CategoryName**: `upload_video`, `leaderboard`, `tournaments`, `profile`, `menu`, `home`, `refer_and_earn`, `wallet`, `chatbot`

**FeedType**: `default`, `ai`, `nsfw`

---

## Video

| Event Name | Properties |
|---|---|
| `video_started` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean) |
| `video_impression` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean) |
| `video_viewed` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean) |
| `video_clicked` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean), `cta_type` (CtaType), `page_name` (CategoryName) |
| `nsfw_enabled` | `page_name` (String) |
| `video_reported` | `video_id` (String), `publisher_user_id` (String), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean), `report_reason` (String) |
| `delete_video_initiated` | `page_name` (CategoryName), `video_id` (String) |
| `video_deleted` | `page_name` (CategoryName), `video_id` (String), `cta_type` (VideoDeleteCTA) |
| `video_downloaded` | `video_id` (String) |
| `video_duration_watched` | `canister_id` (String), `creator_category` (String), `display_name` (String), `feed_type` (String), `hashtag_count` (Int), `is_hot_or_not` (Boolean), `is_logged_in` (Boolean), `is_nsfw` (Boolean), `like_count` (Long), `post_id` (String), `publisher_canister_id` (String), `publisher_user_id` (String), `share_count` (Long), `user_id` (String), `video_category` (String), `video_id` (String), `view_count` (Long), `nsfw_probability` (Double), `absolute_watched` (Double), `percentage_watched` (Double), `video_duration` (Double) |

**GameType**: `hot_or_not`, `smiley`

**CtaType**: `like`, `share`, `refer_and_earn`, `report`, `creator_profile`, `nsfw_toggle`, `mute`, `unmute`, `delete`, `video_play`, `follow`, `unfollow`

**VideoDeleteCTA**: `profile_thumbnail`, `video_fullscreen`

---

## Game

| Event Name | Properties |
|---|---|
| `game_voted` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean), `stake_amount` (Int), `stake_type` (TokenType), `option_chosen` (String), `is_tutorial_vote` (Boolean), `swipe_action` (SwipeAction?) |
| `how_to_play_clicked` | `game_type` (GameType) |
| `game_played` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean), `stake_amount` (Int), `stake_type` (TokenType), `option_chosen` (String), `conclusion` (GameResult), `won_loss_amount` (Int), `is_tutorial_vote` (Boolean), `affiliate` (String?) |
| `game_concluded_bottomsheet_clicked` | `stake_amount` (Int), `stake_type` (TokenType), `conclusion` (GameResult), `won_loss_amount` (Int), `cta_type` (GameConcludedCtaType) |
| `game_tutorial_shown` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean) |
| `forced_gameplay_nudge_shown` | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean) |

**TokenType**: `cents`, `sats`, `yral`

**GameResult**: `win`, `loss`

**GameConcludedCtaType**: `keep_playing`, `learn_more`

**SwipeAction**: `swipe`, `click`

---

## Menu

| Event Name | Properties |
|---|---|
| `menu_page_viewed` | — |
| `menu_clicked` | `cta_type` (MenuCtaType) |

**MenuCtaType**: `login`, `talk_to_the_team`, `terms_of_service`, `privacy_policy`, `log_out`, `delete_account`, `follow_on`

---

## Upload Video

| Event Name | Properties |
|---|---|
| `upload_video_page_viewed` | — |
| `video_creation_page_viewed` | `type_ext` (VideoCreationType), `credits_fetched` (Boolean?), `credits_available` (Int?) |
| `select_file_clicked` | — |
| `file_selection_success` | `file_type` (String) |
| `video_upload_initiated` | `caption_added` (Boolean), `hashtags_added` (Boolean), `type_ext` (VideoCreationType), `affiliate` (String?) |
| `video_upload_success` | `video_id` (String), `publisher_user_id` (String), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean), `type_ext` (VideoCreationType), `affiliate` (String?) |
| `video_upload_error_shown` | `reason` (String), `type_ext` (VideoCreationType), `affiliate` (String?) |
| `video_upload_type_selected` | `type_ext` (VideoCreationType) |
| `video_generation_model_selected` | `model` (String) |
| `create_ai_video_clicked` | `model` (String), `prompt` (String) |
| `ai_video_generated` | `model` (String), `prompt` (String), `is_success` (Boolean), `reason` (String?), `reason_type` (AiVideoGenFailureType?) |

**VideoCreationType**: `ai_video`, `upload_video`

**AiVideoGenFailureType**: `trigger_failed`, `generation_failed`

---

## Profile

| Event Name | Properties |
|---|---|
| `profile_page_viewed` | `total_videos` (Int), `is_own_profile` (Boolean), `publisher_user_id` (String) |
| `edit_profile_started` | `source` (EditProfileSource) |
| `edit_profile_completed` | `username_updated` (Boolean), `profile_image_updated` (Boolean), `bio_updated` (Boolean) |
| `edit_profile_cancelled` | — |
| `upload_video_clicked` | `page_name` (String) |

**EditProfileSource**: `settings`, `profile`

---

## Notifications

| Event Name | Properties |
|---|---|
| `enable_push_notification_popup_shown` | `source` (AnalyticsAlertsRequestType) |
| `notifications_enabled` | `source` (AnalyticsAlertsRequestType) |

**AnalyticsAlertsRequestType**: `follow_back`, `video`, `default`, `tournament`

---

## Wallet

| Event Name | Properties |
|---|---|
| `wallet_page_viewed` | — |
| `cents_to_dolr_converted` | `cents_converted` (Double) |
| `third_party_wallet_transferred` | `token_transferred` (Double) |
| `sats_to_btc_converted` | `sats_converted` (Double) |
| `video_views_rewards_nudge_shown` | `video_id` (String?), `current_views` (Long?), `reward_amount_btc` (Double?) |
| `how_to_earn_clicked` | — |
| `airdrop_claimed` | `token_type` (TokenType), `is_success` (Boolean), `claimed_amount` (Int), `is_auto_credited` (Boolean) |

---

## Referral

| Event Name | Properties |
|---|---|
| `referral_received` | `source` (String?), `medium` (String?), `campaign` (String?), `term` (String?), `content` (String?) |
| `attribution_failed` | `reason` (String), `error_code` (Int?), `raw_referrer` (String?), `processors_checked` (List\<String\>?), `is_enterprise_device` (Boolean?), `has_work_profile` (Boolean?) |
| `refer_and_earn_page_viewed` | `earned_amount` (Double) |
| `referral_history_viewed` | `earned_amount` (Double) |
| `share_invites_clicked` | `referral_bonus` (Double) |

---

## Share & Follow

| Event Name | Properties |
|---|---|
| `video_share_clicked` | `video_id` (String), `source_screen` (SourceScreen), `is_owner` (Boolean) |
| `share_app_opened_from_link` | `video_id` (String) |
| `user_followed` | `publisher_user_id` (String), `source` (SourceScreen), `cta_type` (CtaType) |
| `user_unfollowed` | `publisher_user_id` (String), `source` (SourceScreen), `cta_type` (CtaType) |
| `followers_list_viewed` | `publisher_user_id` (String), `total_count` (Long), `tab` (FollowersListTab) |

**SourceScreen**: `homefeed`, `profile`

**FollowersListTab**: `following`, `followers`

---

## Leaderboard

| Event Name | Properties |
|---|---|
| `leaderboard_page_viewed` | `leaderboard_tab` (LeaderBoardTabType) |
| `leaderboard_page_loaded` | `leaderboard_tab` (LeaderBoardTabType), `rank` (Int), `visible_rows` (Int?) |
| `leaderboard_tab_clicked` | `leaderboard_tab` (LeaderBoardTabType) |
| `leaderboard_calendar_clicked` | `leaderboard_tab` (LeaderBoardTabType), `rank` (Int) |
| `leaderboard_day_selected` | `day` (Int), `date` (String), `rank` (Int), `visible_rows` (Int?) |

**LeaderBoardTabType**: `daily`, `all`

---

## AI Chatbot

| Event Name | Properties |
|---|---|
| `influencer_cards_viewed` | `influencers_shown` (List\<String\>), `total_cards` (Int) |
| `influencer_card_clicked` | `influencer_id` (String), `influencer_type` (String), `click_type` (InfluencerClickType), `position` (Int) |
| `chat_influencer_clicked` | `influencer_id` (String), `influencer_type` (String), `source` (InfluencerSource) |
| `chat_session_started` | `influencer_id` (String), `influencer_type` (String), `chat_session_id` (String), `source` (InfluencerSource) |
| `user_message_sent` | `influencer_id` (String), `influencer_type` (String), `chat_session_id` (String), `message_length` (Int), `message_type` (String), `message` (String) |
| `ai_message_delivered` | `influencer_id` (String), `influencer_type` (String), `chat_session_id` (String), `response_latency_ms` (Int), `response_length` (Int), `message` (String) |

**InfluencerClickType**: `talk`, `view_profile`

**InfluencerSource**: `card`, `profile`

---

## Create Bot

| Event Name | Properties |
|---|---|
| `create_bot_cta_clicked` | `source` (BotCreationSource) |
| `bot_creation_started` | `source` (BotCreationSource) |
| `bot_description_submitted` | `description_text` (String), `source` (BotCreationSource) |
| `bot_description_accepted` | `description_edited` (Boolean), `description_text` (String), `source` (BotCreationSource) |
| `bot_profile_generated` | `name_generated` (String), `avatar_generated` (Boolean), `source` (BotCreationSource) |
| `create_bot_clicked` | `retries` (Int), `source` (BotCreationSource) |
| `bot_creation_success` | `bot_id` (String), `source` (BotCreationSource) |
| `bot_creation_failed` | `error_code` (String), `error_stage` (BotCreationErrorStage), `retry_available` (Boolean), `source` (BotCreationSource) |

**BotCreationSource**: `chat_page`, `profile_page`

**BotCreationErrorStage**: `user_description`, `asset_generation`, `final_create`

---

## Tournament

| Event Name | Properties |
|---|---|
| `tournament_screen_viewed` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `session_id` (String) |
| `tournament_registration_initiated` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `entry_fee_points` (Int), `user_point_balance` (Int), `tournament_duration` (Int), `session_id` (String) |
| `tournament_registered` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `entry_fee_points` (Int?), `entry_fee_credits` (Int?), `registration_time` (String), `session_id` (String) |
| `tournament_state_changed` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `from_state` (TournamentState), `to_state` (TournamentState), `tokens_required` (Int?), `user_diamonds` (Int?), `session_id` (String) |
| `tournament_joined` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `join_time` (String), `diamonds_allocated` (Int), `session_id` (String) |
| `tournament_answer_submitted` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `answer_result` (TournamentAnswerResult), `score_delta` (Int), `diamonds_remaining` (Int), `session_id` (String), `emoji_shown` (List\<String\>), `user_response` (String), `ai_response` (String) |
| `tournament_exit_attempted` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `diamonds_remaining` (Int), `session_id` (String) |
| `tournament_exit_nudge_shown` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `nudge_type` (String), `session_id` (String) |
| `tournament_exit_confirmed` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `diamonds_remaining` (Int), `session_id` (String) |
| `tournament_out_of_diamonds_shown` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `diamonds_remaining` (Int), `session_id` (String) |
| `tournament_ended` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `tournament_name` (String), `session_id` (String) |
| `tournament_result_screen_viewed` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `result` (TournamentResult), `final_score` (Int), `rank` (Int), `session_id` (String) |
| `tournament_leaderboard_viewed` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `user_rank` (Int), `is_winner` (Boolean), `session_id` (String) |
| `tournament_reward_earned` | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `reward_amount_inr` (Int), `reward_currency` (String), `rank` (Int) |

**AnalyticsTournamentType**: `smiley`, `hot_or_not`

**TournamentState**: `registration_required`, `registered`, `join_now`, `join_now_with_tokens`, `join_now_with_credit`, `join_now_disabled`, `ended`

**TournamentAnswerResult**: `right`, `wrong`

**TournamentResult**: `win`, `lose`

---

## Subscription

| Event Name | Properties |
|---|---|
| `pro_nudge_impression` | `entry_point` (SubscriptionEntryPoint) |
| `pro_nudge_clicked` | `entry_point` (SubscriptionEntryPoint) |
| `pro_plan_viewed` | `entry_point` (SubscriptionEntryPoint), `plan_price` (Double), `credits_offered` (Int) |
| `pro_buy_clicked` | `plan_price` (Double), `payment_provider` (PaymentProvider) |
| `pro_payment_result` | `payment_status` (PaymentStatus), `amount_paid` (Double?), `currency` (String?), `transaction_id` (String?) |
| `pro_status_updated` | `pro_status` (Boolean), `credits_granted` (Int), `source` (ProStatusSource) |
| `credits_consumed` | `feature` (CreditFeature), `credits_used` (Int), `credits_remaining` (Int) |
| `credits_exhausted` | `last_used_feature` (CreditFeature) |

**SubscriptionEntryPoint**: `home_feed`, `profile`, `hamburger`, `ai_video`, `ai_chatbot`, `tournament`

**PaymentProvider**: `apple`, `google`

**PaymentStatus**: `success`, `failure`

**ProStatusSource**: `purchase`, `renewal`

**CreditFeature**: `ai_video`, `tournament`, `chatbot`
