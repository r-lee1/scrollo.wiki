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

## Posts
* DashboardContainer + Dashboard
    * PostIndexContainer + PostIndex
        * Route: /#/dashboard
        * State: posts, users
        * Components:
            * PostIndexItem
                * State: posts[:id], users[:id], ui

* _PostShowContainer + PostShow_
    * _Route: /#/posts/:postId_
    * _State: posts[:id], users[:id], ui_

* PostFormContainer + PostForm
    * Route: /#/posts/new
    * State:errors.postForm

* Likes

## Session
* SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login

## Footer