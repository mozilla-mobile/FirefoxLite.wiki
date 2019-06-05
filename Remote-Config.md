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
| str_menu_items                    | [JSON](#str_bottom_bar_items)       |
| str_bottom_bar_items              | [JSON](#str_bottom_bar_items-str_menu_bottom_bar_items-and-str_private_bottom_bar_items)       |
| str_menu_bottom_bar_items         | [JSON](#str_bottom_bar_items-str_menu_bottom_bar_items-and-str_private_bottom_bar_items)       |
| str_private_bottom_bar_items      | [JSON](#str_bottom_bar_items-str_menu_bottom_bar_items-and-str_private_bottom_bar_items)       |

# JSON Format

#### `str_bottom_bar_items`
Sample Json:
```javascript
[
    { "type":0 },
    { "type":1 },
    { "type":2 },
    { "type":3 },
    { "type":4 },
    { "type":5 },
    { "type":6 },
    { "type":7 },
    { "type":8 },
    { "type":9 },
    { "type":10 },
    { "type":11 }
]
```

*Item size needs to be 12*

| variable | value options           |
|----------|-------------------------|
| type     |  Bookmarks: `0` <br> Downloads: `1` <br> History: `2` <br> Screenshots: `3` <br> Turbo Mode: `4` <br> Private Browsing: `5` <br> Night Mode: `6` <br> Block Image: `7` <br> Find In Page: `8` <br> Clear Cache: `9` <br> Perferences: `10` <br> Exit App: `11` |

#### `str_bottom_bar_items`, `str_menu_bottom_bar_items` and `str_private_bottom_bar_items`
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
| type     |  Tab Counter: `0` <br> Menu: `1` <br> New Tab: `2` <br> Search: `3` <br> Capture: `4` <br> Pin Shortcut: `5` <br> Bookmark: `6` <br> Refresh: `7` <br> Share: `8` <br> Forward: `9` <br> Private Home: `10` <br> Delete Tab: `11` <br> Tracker: `12` |

Notes:
* Can not contain duplicate items
* `str_bottom_bar_items` only support `Tab Counter` and `Menu` for the item positions `0` and `4`
* `str_bottom_bar_items` and `str_menu_bottom_bar_items` has not supported `Private Home`, `Delete Tab` and `Tracker`
* `str_private_bottom_bar_items` has not supported `Tab Counter`, `Menu`, `New Tab`, `Capture` and `Bookmark`

#### `life_feed_providers`
Sample Json:
```javascript
[
   {
      "name":"News Source A",
      "type":"news",
      "url":"https://sample-url-1",
      "enable":true
   },
   {
      "name":"News Source B",
      "type":"news",
      "url":"https://sample-url-2",
      "enable":true
   }
]
```

| variable | value options           |
|----------|-------------------------|
| name     | String(`Newspoint`) |
| type     | String |
| url      | URL |
| enable   | Boolean |

#### `str_e_commerce_shoppinglinks`
Sample Json:
```javascript
[
   {
      "source":"bukalapak",
      "name":"Name 1",
      "img":"image_1",
      "url":"https://sample-url-1"
   },
   {
      "source":"tokopedia",
      "name":"Name 2",
      "img":"image_2",
      "url":"https://sample-url-2"
   }
]
```

| variable | value options           |
|----------|-------------------------|
| source   | String(`bukalapak,tokopedia`) |
| name     | String |
| img      | String |
| url      | URL |

#### `str_e_commerce_coupons`
Sample Json:
```javascript
[
   {
      "id":"2019042901",
      "category":"coupons",
      "subcategory":"limited-time",
      "source":"bukalapak",
      "feed":"banner",
      "name":"Name 1",
      "img":"https://image-url-1",
      "url":"https://sample-url-1",
      "end":1577707200000,
      "active":true
   },
   {
      "id":"2019042901",
      "category":"product",
      "subcategory":"smartphones",
      "source":"tokopedia",
      "feed":"list",
      "name":"Name 2",
      "img":"https://image-url-2",
      "url":"https://sample-url-2",
      "end":1577900000000,
      "active":true
   }
]
```

| variable     | value options       |
|--------------|---------------------|
| id           | String |
| category     | String(`product,coupons`) |
| subcategory  | String(`smartphones,computer,limited-time,credit-card`) |
| source       | String(`bukalapak,tokopedia`) |
| feed         | String(`banner,list`) |
| name         | String |
| img          | URL |
| url          | URL |
| end          | String |
| active       | String |