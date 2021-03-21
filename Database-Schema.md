## Tables

-   users
-   super_goals
-   goals
-   obstacles
-   review_entries

## users

| column name     | type    | constraints             |
| --------------- | ------- | ----------------------- |
| id              | integer | primary key             |
| email           | string  | unique, not null, index |
| password_digest | string  | not null                |
| session_token   | string  | not null, index         |

## super_goals

| column name | type    | constraints |
| ----------- | ------- | ----------- |
| id          | integer | primary key |
| user_id     | integer | not null    |
| description | string  | not null    |
| motivation  | string  | not null    |
| impact      | string  | not null    |
| nickname    | string  | not null    |

## goals

| column name   | type    | constraints |
| ------------- | ------- | ----------- |
| id            | integer | primary key |
| user_id       | integer | not null    |
| super_goal_id | integer | not null    |
| description   | string  | not null    |
| motivation    | string  | not null    |
| impact        | string  | not null    |
| strategy      | string  | not null    |
| deadline      | date    | not null    |
| evidence      | string  | not null    |
| satisfaction  | string  | not null    |

## obstacles

| column name | type    | constraints |
| ----------- | ------- | ----------- |
| id          | integer | primary key |
| goal_id     | integer | not null    |
| description | string  | not null    |
| solution    | string  | not null    |

## review_entries

| column name | type    | constraints |
| ----------- | ------- | ----------- |
| id          | integer | primary key |
| goal_id     | integer | not null    |
| entry       | string  | not null    |