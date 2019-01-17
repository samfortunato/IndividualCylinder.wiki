# Sample State

Sample state for an individual video page.

```json
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "username": "testaroonie",
        "profile_picture_url": "https://img.cdn.com/000/prof_pic_1.png"
      },
      "2": {
        "id": 2,
        "username": "yoDingo",
        "profile_picture_url": "https://img.cdn.com/000/prof_pic_2.png"
      }
    },

    "subscriptions": {
      "40": {
        "id": 40,
        "channel_id": 1
      }
    },

    "videos": {
      "1": {
        "id": 1,
        "title": "Tester Title Totally fanTastic",
        "description": "sup yo check my amazing vid. like comment subscribe",
        "video_file_url": "https://vid.cdn.com/000/vid_1.mp4",
        "captions_url": "https://cap.cdn.com/000/cap_1.vtt",
        "video_thumbnail_url": "https://thumb.cdn.com/000/thumb_1.png",
        "uploader_id": 2,
        "category_id": 5,
        "views": 302024,
        "likes": 104,
        "dislikes": 7,
        "record_date": "20160811-00:00:13",
        "lang": "en",
        "allow_embed": true
      }
    },

    "categories": {
      "5": {
        "id": 5,
        "name": "comedy"
      }
    },

    "comments": {
      "502": {
        "id": 502,
        "reply_id": null,
        "user_id": 2,
        "video_id": 1,
        "body": "dude this vid is sick. 3 out of 5 stars",
        "upvotes": 304,
        "downvotes": 1
      }
    },

    "likes": {
      "302": {
        "id": 302,
        "user_id": 1,
        "video_id": 1,
        "like_type": "like"
      }
    }
  },

  "ui": {
    "loading": true,
    "captions": true,
    "theaterMode": false
  },

  "errors": {
    "login": ["Incorrect username or password"],
    "commentForm": ["Comment can't be blank"]
  },

  "session": {
    "currentUserId": 2
  }
}
```