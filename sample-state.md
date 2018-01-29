```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "post body",
        url: "https://url.com",
        post_type: "image",
        author_id: 11,
        likes: 12,
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "post body 2",
        url: "",
        post_type: "text",
        author_id: 25,
        likes: 45,
        current_user_likes: true
      }
    },
    follow_users: {
      11: {
        id: 11,
        username: "user3",
        img_url: "http://pics.com/something.jpg"
      }
      23: {
        id: 23,
        username: "user5",
        img_url: "http://pics.com/something2.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    currentUser: {
      id: 57,
      username: "thisisme",
      img_url: "https://pics.com/greatavatar.jpg"
    }
  }
}
```