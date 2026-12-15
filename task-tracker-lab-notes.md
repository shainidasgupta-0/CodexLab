# Task Tracker Lab Notes

## Running the application

Task Tracker is a FastAPI application that stores tasks in `data/tasks.json`. The app was run locally at `http://127.0.0.1:8001`, with interactive API documentation at `/docs`. The root path `/` returned `Not Found` because the project does not define a homepage. The health endpoint returned `{"status":"ok"}`.

Requests pass through routes in `app/main.py`, task logic in `app/service.py`, and file operations in `app/store.py`. Request and response models are defined in `app/schemas.py`.

## Status filter bug

`GET /tasks?status=open` initially returned an empty list. The service compared each task's status with the literal string `"status"` instead of the requested value. After correcting the comparison, verification returned three open tasks and one done task from the original sample data.

## Completion persistence bug

Completing a task initially returned `done`, but reading it again returned `open`. The service updated a copy and never saved the task list. The fix updates the task in the list and calls `save_tasks`.

Verification with a temporary data file confirmed that a subsequent read retained `done` and a completion timestamp. A later direct API request completed task 3 in the project's data file; the following GET returned the same status and timestamp.

## Search feature

The `q` parameter now searches for text anywhere in a task's title or description, without regard to case. It can be combined with the status filter. Curl checks confirmed title and description matches, uppercase queries, and combined status and search requests.

## Git and verification

The fixes, search feature, and contributor guide were committed on `codex/lab-fixes` as `9e6026f` (`Fix task operations and add search`). The direct completion request changed `data/tasks.json` after that commit; review this runtime data change before a future commit. The project has no configured automated test suite.
