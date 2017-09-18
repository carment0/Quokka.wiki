
# Main Tables

## users

|columns name | data type | details|
|:-----------|------------:|:------------:|
id | integer | not null, primary key
name|	string|	not null
username|	string|	not null, indexed, unique
email|	string|	not null, indexed, unique
avatar_url|	string	
job_title|	string	
admin|	boolean|	default false
owner|	boolean|	default false
password-digest|	string|	not null
session_token|	string|	not null, unique, indexed
created_at|	datetime|	not null
updated_at|	datetime|	not null

## projects

|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
name|	string|	not null
description|	text|	
graph_id|
admin_id|	integer|	not null
created_at|	datetime|	not null
updated_at|	datetime|	not null

## Task
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
title|	text|	not null	
author_id|	integer|	not null
assignment_id|	integer
project_id|	integer|	not null
created_at|	datetime|	not null
updated_at|	datetime|	not null

## Subtask
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
title|	text|	not null	
author_id|	integer|	not null
assignment_id|	integer
task_id|	integer|	not null
project_id|	integer|	not null
created_at|	datetime|	not null
updated_at|	datetime|	not null

# Join Tables

## user_projects
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
user_id|	integer|	not null
project_id|	integer|	not null

## user_tasks
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
user_id|	integer|	not null
task_id|	integer|	not null

## project_task
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
project_id|	integer|	not null
task_id	integer|	not null

## task_subtask
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
task_id|	integer|	not null
subtask_id|	integer|	not null