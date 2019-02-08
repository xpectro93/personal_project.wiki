## USERS

| Column Name   | Data Type |
| ------------- | ------------- |
| id            | integer/ primary key |
| username      | string     |
| password      | string     |
| email         | string     |


## BLOGS

| Column Name | Data Type |
|-------------| -----------|
|id    | integer/primary key|
|user_id | integer |
| title | string |
|blog_url | string |

## POSTS

| Column Name | Data Type |
|-------------|-----------|
|id    | integer/primary key|
| blog_id |  integer   |
| user_id | integer |
| username | string |
|title | string |
| body | text |
| link_title | string |
| link_url | string |
|tag_id | integer |
| like_id | integer |


## FOLLOWERS

| Column Name | Data Type |
|-------------|-----------|
|user_id      | integer |
|follower_id | integer|

## TAGS
|Column Name | Data Type |
|------------|------------|
|id | integer/primary key |
| name | string |

## POST_TAGS
| Column Name | Data Type |
|-------------|-----------|
|tag_id | integer |
| post_id | integer |


## IMAGES

| Column Name | Data Type |
|------------|------------|
| id | integer / primary key|
|user_id | integer |
| url | string |
| caption | string |

## POSTS_IMAGES

| Column Name | Data Type |
|------------|------------|
| id | integer / primary key|
| image_id | integer |

## LIKES

| Column Name | Data Type |
|------------|------------|
|id | integer |
|user_id | integer |
|post_id | integer |


