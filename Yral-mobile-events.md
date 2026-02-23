# YRAL Analytics Events Reference

Complete reference of all analytics events tracked in the YRAL mobile app. Each event includes a `event` field (the event name) and a `feature_name` field (the category) in addition to the properties listed below.

---

## App

| Event Name | Description | Properties |
|---|---|---|
| `first_app_launch` | When the app is launched for the first time | `date_time` (String) |
| `splash_screen_viewed` | When splash screen is shown | — |
| `app_onboarding_shown` | When an onboarding step is shown to the user | `onboarding_step` (AnalyticsOnboardingStep) |

**AnalyticsOnboardingStep**: `game_intro_start`, `balance_intro`, `rank_intro`, `game_intro_end`

---

## Auth / Signup / Login

| Event Name | Description | Properties |
|---|---|---|
| `auth_screen_viewed` | When the user sees the signup screen | `page_name` (SignupPageName) |
| `signup_clicked` | When user clicks on the Login CTA | `page_name` (SignupPageName) |
| `signup_journey_selected` | When user clicks on either signup with Google or signup with Apple | `auth_journey` (AuthJourney) |
| `signup_initiated` | When signup/login is initiated | `auth_journey` (AuthJourney) |
| `signup_success` | When new user signs up successfully | `is_referral` (Boolean), `referrer_user_id` (String), `auth_journey` (AuthJourney), `affiliate` (String?) |
| `login_success` | When existing user logs in successfully | `auth_journey` (AuthJourney), `affiliate` (String?) |
| `auth_failed` | On authentication failure | `auth_journey` (AuthJourney), `affiliate` (String?) |
| `anonymous_auth_failed` | On anonymous authentication failure | `affiliate` (String?), `reason` (String?) |
| `auth_session_state_changed` | When the authentication session state changes | `from_state` (AuthSessionState), `to_state` (AuthSessionState), `initiator` (AuthSessionInitiator), `cause` (AuthSessionCause), `flow` (AuthSessionFlow?) |
| `identity_transition` | When the user's distinct ID changes (e.g., anonymous to authenticated) | `previous_distinct_id` (String), `new_distinct_id` (String), `reset_reason` (String) |
| `signup_nudge_dismissed` | User dismisses login nudge | `dismiss_action` (SignupNudgeDismissAction) |
| `phone_number_entered` | User enters phone number | `country_code` (String), `phone_length` (Int) |
| `otp_request_initiated` | User requests OTP | `attempt_number` (Int), `request_type` (OtpRequestType) |
| `otp_screen_viewed` | OTP screen displayed | `phone_number` (String) |
| `otp_validation_result` | OTP verification result | `validation_status` (OtpValidationStatus), `failure_reason` (String?), `phone_number` (String) |
| `otp_dismissed` | User dismisses the OTP screen | — |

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

| Event Name | Description | Properties |
|---|---|---|
| `home_page_viewed` | When user lands on the home page | `affiliate` (String?) |
| `bottom_navigation_clicked` | When user clicks on any bottom nav | `category_name` (CategoryName) |
| `feed_toggle_clicked` | When user clicks on the feed type toggle | `feed_type` (FeedType), `is_expanded` (Boolean) |
| `feed_loader_shown` | When the feed loading indicator is shown | `duration_ms` (Long) |

**CategoryName**: `upload_video`, `leaderboard`, `tournaments`, `profile`, `menu`, `home`, `refer_and_earn`, `wallet`, `chatbot`

**FeedType**: `default`, `ai`, `nsfw`

---

## Video

| Event Name | Description | Properties |
|---|---|---|
| `video_started` | When the video starts playing | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean) |
| `video_impression` | When a new video appears on the screen, even if it hasn't started playing yet | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean) |
| `video_viewed` | When the video is watched for >= 3 seconds | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean) |
| `video_clicked` | When user interacts with any CTA/icon on the video | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean), `cta_type` (CtaType), `page_name` (CategoryName) |
| `nsfw_enabled` | When user clicks on "I agree" on the NSFW popup | `page_name` (String) |
| `video_reported` | When user reports the video successfully | `video_id` (String), `publisher_user_id` (String), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean), `report_reason` (String) |
| `delete_video_initiated` | When user clicks on delete CTA on confirmation popup | `page_name` (CategoryName), `video_id` (String) |
| `video_deleted` | When video gets deleted successfully | `page_name` (CategoryName), `video_id` (String), `cta_type` (VideoDeleteCTA) |
| `video_downloaded` | When user downloads a video | `video_id` (String) |
| `video_duration_watched` | Detailed video watch duration tracking | `canister_id` (String), `creator_category` (String), `display_name` (String), `feed_type` (String), `hashtag_count` (Int), `is_hot_or_not` (Boolean), `is_logged_in` (Boolean), `is_nsfw` (Boolean), `like_count` (Long), `post_id` (String), `publisher_canister_id` (String), `publisher_user_id` (String), `share_count` (Long), `user_id` (String), `video_category` (String), `video_id` (String), `view_count` (Long), `nsfw_probability` (Double), `absolute_watched` (Double), `percentage_watched` (Double), `video_duration` (Double) |

**GameType**: `hot_or_not`, `smiley`

**CtaType**: `like`, `share`, `refer_and_earn`, `report`, `creator_profile`, `nsfw_toggle`, `mute`, `unmute`, `delete`, `video_play`, `follow`, `unfollow`

**VideoDeleteCTA**: `profile_thumbnail`, `video_fullscreen`

---

## Game

| Event Name | Description | Properties |
|---|---|---|
| `game_voted` | When user votes/plays any game (e.g., Hot or Not, Smiley) | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean), `stake_amount` (Int), `stake_type` (TokenType), `option_chosen` (String), `is_tutorial_vote` (Boolean), `swipe_action` (SwipeAction?) |
| `how_to_play_clicked` | When user clicks on the "?" help icon | `game_type` (GameType) |
| `game_played` | When game is concluded | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean), `stake_amount` (Int), `stake_type` (TokenType), `option_chosen` (String), `conclusion` (GameResult), `won_loss_amount` (Int), `is_tutorial_vote` (Boolean), `affiliate` (String?) |
| `game_concluded_bottomsheet_clicked` | When user clicks on either "keep playing" or "learn more" on the game result bottom sheet | `stake_amount` (Int), `stake_type` (TokenType), `conclusion` (GameResult), `won_loss_amount` (Int), `cta_type` (GameConcludedCtaType) |
| `game_tutorial_shown` | When game tutorial is shown | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean) |
| `forced_gameplay_nudge_shown` | When Forced Gameplay Nudge is shown to user | `video_id` (String), `publisher_user_id` (String), `like_count` (Long), `share_count` (Long), `view_count` (Long), `game_type` (GameType), `is_nsfw` (Boolean) |

**TokenType**: `cents`, `sats`, `yral`

**GameResult**: `win`, `loss`

**GameConcludedCtaType**: `keep_playing`, `learn_more`

**SwipeAction**: `swipe`, `click`

---

## Menu

| Event Name | Description | Properties |
|---|---|---|
| `menu_page_viewed` | When user lands on the menu page | — |
| `menu_clicked` | When user clicks on any of the CTAs on the menu page | `cta_type` (MenuCtaType) |

**MenuCtaType**: `login`, `talk_to_the_team`, `terms_of_service`, `privacy_policy`, `log_out`, `delete_account`, `follow_on`

---

## Upload Video

| Event Name | Description | Properties |
|---|---|---|
| `upload_video_page_viewed` | When user lands on upload video page | — |
| `video_creation_page_viewed` | When user lands on the video creation page (AI or upload) | `type_ext` (VideoCreationType), `credits_fetched` (Boolean?), `credits_available` (Int?) |
| `select_file_clicked` | When user clicks select file | — |
| `file_selection_success` | When user successfully selects a file | `file_type` (String) |
| `video_upload_initiated` | When user clicks on upload CTA and video upload is initiated | `caption_added` (Boolean), `hashtags_added` (Boolean), `type_ext` (VideoCreationType), `affiliate` (String?) |
| `video_upload_success` | Video uploaded successfully | `video_id` (String), `publisher_user_id` (String), `is_game_enabled` (Boolean), `game_type` (GameType), `is_nsfw` (Boolean), `type_ext` (VideoCreationType), `affiliate` (String?) |
| `video_upload_error_shown` | When upload error is shown | `reason` (String), `type_ext` (VideoCreationType), `affiliate` (String?) |
| `video_upload_type_selected` | When user selects a video upload type (AI or manual) | `type_ext` (VideoCreationType) |
| `video_generation_model_selected` | When user selects an AI video generation model | `model` (String) |
| `create_ai_video_clicked` | When user clicks to create an AI-generated video | `model` (String), `prompt` (String) |
| `ai_video_generated` | When AI video generation completes (success or failure) | `model` (String), `prompt` (String), `is_success` (Boolean), `reason` (String?), `reason_type` (AiVideoGenFailureType?) |

**VideoCreationType**: `ai_video`, `upload_video`

**AiVideoGenFailureType**: `trigger_failed`, `generation_failed`

---

## Profile

| Event Name | Description | Properties |
|---|---|---|
| `profile_page_viewed` | When user lands on profile page or a creator's profile | `total_videos` (Int), `is_own_profile` (Boolean), `publisher_user_id` (String) |
| `edit_profile_started` | User opens edit profile screen | `source` (EditProfileSource) |
| `edit_profile_completed` | User clicks on save changes | `username_updated` (Boolean), `profile_image_updated` (Boolean), `bio_updated` (Boolean) |
| `edit_profile_cancelled` | User exits without saving | — |
| `upload_video_clicked` | When user clicks on upload video CTA | `page_name` (String) |

**EditProfileSource**: `settings`, `profile`

---

## Notifications

| Event Name | Description | Properties |
|---|---|---|
| `enable_push_notification_popup_shown` | When the push notification permission popup is shown | `source` (AnalyticsAlertsRequestType) |
| `notifications_enabled` | When user enables push notifications | `source` (AnalyticsAlertsRequestType) |

**AnalyticsAlertsRequestType**: `follow_back`, `video`, `default`, `tournament`

---

## Wallet

| Event Name | Description | Properties |
|---|---|---|
| `wallet_page_viewed` | When user lands on the wallet page and wallet gets loaded | — |
| `cents_to_dolr_converted` | Tapping on Withdraw Now after updating withdraw amount in Wallet for Cents to DOLR flow | `cents_converted` (Double) |
| `third_party_wallet_transferred` | Tapping on Send icon in Wallet transfer screen | `token_transferred` (Double) |
| `sats_to_btc_converted` | Tapping on Withdraw Now after updating withdraw amount in Wallet for SATs to BTC flow | `sats_converted` (Double) |
| `video_views_rewards_nudge_shown` | When BTC rewards nudge is shown to the user based on video views | `video_id` (String?), `current_views` (Long?), `reward_amount_btc` (Double?) |
| `how_to_earn_clicked` | When user clicks on "How to earn" in wallet section | — |
| `airdrop_claimed` | On airdrop claim attempt (both success and failure) | `token_type` (TokenType), `is_success` (Boolean), `claimed_amount` (Int), `is_auto_credited` (Boolean) |

---

## Referral

| Event Name | Description | Properties |
|---|---|---|
| `referral_received` | When a referral attribution is received from an install referrer | `source` (String?), `medium` (String?), `campaign` (String?), `term` (String?), `content` (String?) |
| `attribution_failed` | When referral attribution fails | `reason` (String), `error_code` (Int?), `raw_referrer` (String?), `processors_checked` (List\<String\>?), `is_enterprise_device` (Boolean?), `has_work_profile` (Boolean?) |
| `refer_and_earn_page_viewed` | When user lands on refer page | `earned_amount` (Double) |
| `referral_history_viewed` | When user clicks on referral history | `earned_amount` (Double) |
| `share_invites_clicked` | When user clicks on share invites | `referral_bonus` (Double) |

---

## Share & Follow

| Event Name | Description | Properties |
|---|---|---|
| `video_share_clicked` | When user clicks the share button on a video | `video_id` (String), `source_screen` (SourceScreen), `is_owner` (Boolean) |
| `share_app_opened_from_link` | When user opens the app from a shared link | `video_id` (String) |
| `user_followed` | When user clicks on follow icon on feed or in profile page | `publisher_user_id` (String), `source` (SourceScreen), `cta_type` (CtaType) |
| `user_unfollowed` | When user clicks on un-follow icon on feed or profile | `publisher_user_id` (String), `source` (SourceScreen), `cta_type` (CtaType) |
| `followers_list_viewed` | When user clicks to check followers/following list | `publisher_user_id` (String), `total_count` (Long), `tab` (FollowersListTab) |

**SourceScreen**: `homefeed`, `profile`

**FollowersListTab**: `following`, `followers`

---

## Leaderboard

| Event Name | Description | Properties |
|---|---|---|
| `leaderboard_page_viewed` | When user lands on leaderboard | `leaderboard_tab` (LeaderBoardTabType) |
| `leaderboard_page_loaded` | When leaderboard data finishes loading | `leaderboard_tab` (LeaderBoardTabType), `rank` (Int), `visible_rows` (Int?) |
| `leaderboard_tab_clicked` | When user clicks on a leaderboard tab | `leaderboard_tab` (LeaderBoardTabType) |
| `leaderboard_calendar_clicked` | When user clicks the calendar icon on leaderboard | `leaderboard_tab` (LeaderBoardTabType), `rank` (Int) |
| `leaderboard_day_selected` | When user selects a specific day on leaderboard calendar | `day` (Int), `date` (String), `rank` (Int), `visible_rows` (Int?) |

**LeaderBoardTabType**: `daily`, `all`

---

## AI Chatbot

| Event Name | Description | Properties |
|---|---|---|
| `influencer_cards_viewed` | Influencer selection screen is shown | `influencers_shown` (List\<String\>), `total_cards` (Int) |
| `influencer_card_clicked` | User clicks on an influencer card | `influencer_id` (String), `influencer_type` (String), `click_type` (InfluencerClickType), `position` (Int) |
| `chat_influencer_clicked` | User clicks Talk from profile or card | `influencer_id` (String), `influencer_type` (String), `source` (InfluencerSource) |
| `chat_session_started` | Chat screen is opened with influencer | `influencer_id` (String), `influencer_type` (String), `chat_session_id` (String), `source` (InfluencerSource) |
| `user_message_sent` | User sends a message in chat | `influencer_id` (String), `influencer_type` (String), `chat_session_id` (String), `message_length` (Int), `message_type` (String), `message` (String) |
| `ai_message_delivered` | AI sends a response to user | `influencer_id` (String), `influencer_type` (String), `chat_session_id` (String), `response_latency_ms` (Int), `response_length` (Int), `message` (String) |

**InfluencerClickType**: `talk`, `view_profile`

**InfluencerSource**: `card`, `profile`

---

## Create Bot

| Event Name | Description | Properties |
|---|---|---|
| `create_bot_cta_clicked` | User taps on "Create Bot" entry point | `source` (BotCreationSource) |
| `bot_creation_started` | User enters 3-step creation flow | `source` (BotCreationSource) |
| `bot_description_submitted` | User completes Step 1 (Describe your bot) | `description_text` (String), `source` (BotCreationSource) |
| `bot_description_accepted` | User accepts generated description (Step 2) | `description_edited` (Boolean), `description_text` (String), `source` (BotCreationSource) |
| `bot_profile_generated` | System generates bot identity (Step 3 screen) | `name_generated` (String), `avatar_generated` (Boolean), `source` (BotCreationSource) |
| `create_bot_clicked` | User taps final "Create Bot" button | `retries` (Int), `source` (BotCreationSource) |
| `bot_creation_success` | Bot successfully created | `bot_id` (String), `source` (BotCreationSource) |
| `bot_creation_failed` | Bot creation failed | `error_code` (String), `error_stage` (BotCreationErrorStage), `retry_available` (Boolean), `source` (BotCreationSource) |

**BotCreationSource**: `chat_page`, `profile_page`

**BotCreationErrorStage**: `user_description`, `asset_generation`, `final_create`

---

## Tournament

| Event Name | Description | Properties |
|---|---|---|
| `tournament_screen_viewed` | User opens tournament screen | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `session_id` (String) |
| `tournament_registration_initiated` | User clicks Register | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `entry_fee_points` (Int), `user_point_balance` (Int), `tournament_duration` (Int), `session_id` (String) |
| `tournament_registered` | User successfully registers | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `entry_fee_points` (Int?), `entry_fee_credits` (Int?), `registration_time` (String), `session_id` (String) |
| `tournament_state_changed` | Tournament participation state changes (e.g., Join CTA activated) | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `from_state` (TournamentState), `to_state` (TournamentState), `tokens_required` (Int?), `user_diamonds` (Int?), `session_id` (String) |
| `tournament_joined` | User joins tournament | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `join_time` (String), `diamonds_allocated` (Int), `session_id` (String) |
| `tournament_answer_submitted` | User answers a video in the tournament | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `answer_result` (TournamentAnswerResult), `score_delta` (Int), `diamonds_remaining` (Int), `session_id` (String), `emoji_shown` (List\<String\>), `user_response` (String), `ai_response` (String) |
| `tournament_exit_attempted` | User presses back during tournament | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `diamonds_remaining` (Int), `session_id` (String) |
| `tournament_exit_nudge_shown` | Exit warning modal shown | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `nudge_type` (String), `session_id` (String) |
| `tournament_exit_confirmed` | User exits tournament | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `diamonds_remaining` (Int), `session_id` (String) |
| `tournament_out_of_diamonds_shown` | User runs out of diamonds | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `diamonds_remaining` (Int), `session_id` (String) |
| `tournament_ended` | Tournament duration ends | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `tournament_name` (String), `session_id` (String) |
| `tournament_result_screen_viewed` | Win/Lose screen shown | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `result` (TournamentResult), `final_score` (Int), `rank` (Int), `session_id` (String) |
| `tournament_leaderboard_viewed` | User views tournament leaderboard | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `user_rank` (Int), `is_winner` (Boolean), `session_id` (String) |
| `tournament_reward_earned` | User wins prize | `tournament_id` (String), `tournament_type` (AnalyticsTournamentType), `reward_amount_inr` (Int), `reward_currency` (String), `rank` (Int) |

**AnalyticsTournamentType**: `smiley`, `hot_or_not`

**TournamentState**: `registration_required`, `registered`, `join_now`, `join_now_with_tokens`, `join_now_with_credit`, `join_now_disabled`, `ended`

**TournamentAnswerResult**: `right`, `wrong`

**TournamentResult**: `win`, `lose`

---

## Subscription

| Event Name | Description | Properties |
|---|---|---|
| `pro_nudge_impression` | When Pro subscription nudge is shown to the user | `entry_point` (SubscriptionEntryPoint) |
| `pro_nudge_clicked` | When user clicks on the Pro subscription nudge | `entry_point` (SubscriptionEntryPoint) |
| `pro_plan_viewed` | When user views the Pro plan details page | `entry_point` (SubscriptionEntryPoint), `plan_price` (Double), `credits_offered` (Int) |
| `pro_buy_clicked` | When user clicks the buy button on the Pro plan | `plan_price` (Double), `payment_provider` (PaymentProvider) |
| `pro_payment_result` | When the Pro payment completes (success or failure) | `payment_status` (PaymentStatus), `amount_paid` (Double?), `currency` (String?), `transaction_id` (String?) |
| `pro_status_updated` | When user's Pro subscription status changes | `pro_status` (Boolean), `credits_granted` (Int), `source` (ProStatusSource) |
| `credits_consumed` | When Pro credits are consumed for a feature | `feature` (CreditFeature), `credits_used` (Int), `credits_remaining` (Int) |
| `credits_exhausted` | When user runs out of Pro credits | `last_used_feature` (CreditFeature) |

**SubscriptionEntryPoint**: `home_feed`, `profile`, `hamburger`, `ai_video`, `ai_chatbot`, `tournament`

**PaymentProvider**: `apple`, `google`

**PaymentStatus**: `success`, `failure`

**ProStatusSource**: `purchase`, `renewal`

**CreditFeature**: `ai_video`, `tournament`, `chatbot`