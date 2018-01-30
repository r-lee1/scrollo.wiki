# React Component Hierarchy

## Functional Component Hierarchy
* Root
    * App
        * NavBar
        * MainPage
        * Footer

## NavBar
* NavBar
    * Components:
        * SessionButtonsContainer + SessionButtons
        * State: session

## PostTypeNavBar

## Posts
* PostIndexContainer + PostIndex
    * Route: /#/dashboard
    * State: posts, users
    * Components:
        * PostIndexItem
            * State: posts[:id], users[:id], ui

* PostShowContainer + PostShow
    * Route: /#/posts/:postId
    * State: posts[:id], users[:id], ui

* PostFormContainer + PostForm
    * Route: /#/posts/new
    * State:errors.postForm

* Likes

## Session
* SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login

## Footer