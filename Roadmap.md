# The Future of Monk Blog

## Table of Context
- Installer
- ACL (Access Control List)
- Metrics and APIs
- Nice to Have
  - Plugin interface/connector

## Summary

### Where We've Come From


### Where We Want to Go


## Installer
An installer for initially setting up Monk Blog still needs to developed. It should be able to test the connection to the database and setup the first admin user.

## ACL ([Access Control List](https://en.wikipedia.org/wiki/Access_control_list))
A very basic user model is currently implemented in v1.1 of Monk Blog. There is only one type of user. In the future an ACL will be implemented to allow for admin users to controller what other user access. The different type of users is yet to be decided on.

## Metrics and APIs

### Metrics
This task will result in the creation of a robust and vast dashboard containing metrics for page views, posts published, likes, social integration, third party analytics integration, and much more. The design will simple, easy to navigate, and customizable on all devices.

### APIs
A RESTful API will developed to easily access the blog engines information. The backend admin panel will be driven by this api, making it so all features that are available in the admin panel are always readily accessible in the api at all times. This api will be easy to use and will be protected using authentication tokens, which each user (with access) will be able to generate and regenerate at anytime via the admin panel.


## Nice to Have

### Plugin interface/connector
A simple support package could be developed to enable any php package/library to be integrated into Monk Blog. These plugins could open up adding admin panel features and additional support to do things in themes.