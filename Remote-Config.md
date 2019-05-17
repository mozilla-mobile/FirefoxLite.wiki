# Parameters

| Key                               | Value Type |
|-----------------------------------|------------|
| rate_app_dialog_threshold         | Long       |
| rate_app_notification_threshold   | Long       |
| share_app_dialog_threshold        | Long       |
| enable_my_shot_unread             | Boolean    |
| banner_manifest                   | String     |
| screenshot_category_manifest      | URL        |
| feature_survey                    | Long       |
| vpn_recommender_url               | URL        |
| vpn_recommender_package           | String     |
| first_launch_timer_minutes        | Long       |
| first_launch_notification_message | String     |
| enable_life_feed                  | Boolean    |
| life_feed_providers               | [JSON](#life_feed_providers)       |
| str_e_commerce_shoppinglinks      | [JSON](#str_e_commerce_shoppinglinks)       |
| str_e_commerce_coupons            | [JSON](#str_e_commerce_coupons)       |
| str_coupon_banner_manifest        | URL        |
| rate_app_dialog_text_positive     | String     |
| rate_app_dialog_text_negative     | String     |
| pref_s_news                       | String     |
| str_share_app_dialog_title        | String     |
| str_share_app_dialog_content      | String     |
| str_share_app_dialog_msg          | String     |
| str_bottom_bar_items              | [JSON](#str_bottom_bar_items-and-str_menu_bottom_bar_items)       |
| str_menu_bottom_bar_items         | [JSON](#str_bottom_bar_items-and-str_menu_bottom_bar_items)       |

# JSON Format

#### `str_bottom_bar_items` and `str_menu_bottom_bar_items`
Sample Json:
```javascript
[
    { "type":0 },
    { "type":1 },
    { "type":2 },
    { "type":3 },
    { "type":4 }
]
```

*Item size needs to be 5*

| variable | value options           |
|----------|-------------------------|
| type     |  Tab Counter: `0` <br> Menu: `1` <br> New Tab: `2` <br> Search: `3` <br> Capture: `4` <br> Pin Shortcut: `5` <br> Bookmark: `6` <br> Refresh: `7` <br> Share: `8` <br> Forward: `9` |


#### `life_feed_providers`
Sample Json:
```javascript
[
   {
      "name":"News Source A",
      "type":"news",
      "url":"http://sample-url",
      "enable":true
   },
   {
      "name":"News Source B",
      "type":"news",
      "url":"http://sample-url-2",
      "enable":true
   }
]
```

| variable | value options           |
|----------|-------------------------|
| name     | String |
| type     | String |
| url      | URL |
| enable   | Boolean |

#### `str_e_commerce_shoppinglinks`
TODO


#### `str_e_commerce_coupons`
TODO