<b> /!\ work in progress. The ~~strikethrough~~ items are not implemented yet.</b>

This page describes the API for the Tasking Manager.

# General Information

This API is based on the ideas of the RESTful API.

# Projects

## ~~List of projects~~

**GET** `/projects.json`

Returns the list of projects.

Response:

Status code: 200

``` json
[{
    "id": 53,
    "name": "Name of the project",
    "short_description": "Short description",
    "created": "2014-10-06 13:06:05.130285Z",
    "author_id": 2159
}, {
    ...
}]
```

Notes:

 - Private projects will not appear in this list.

## ~~Details for a project~~

**GET** `/project/{project}.json`

Return the properties for a project for the given id.

Response:

```json
{
    "geometry": {
        "type": "MultiPolygon",
        "coordinates": [
            [
                [
                    [[[[-10.716800237592842, 6.249249636476994], [-10.716388083559112, 6.251156960592158], [...], [-10.716800237592842, 6.249249636476994]]]]
                ]
            ]
        ]
    },
    "type": "Feature",
    "id": 53,
    "properties": {
        "name": "The project name",
        "description": "The description"
    }
}
```

# Tasks

## List of tasks with state and lock status

**GET** `/project/{project}/tasks.json`

Returns the list of tasks for a project.

Response:

``` json
{
    "type": "FeatureCollection",
    "features": [{
        "geometry": {
            "type": "MultiPolygon",
            "coordinates": [
                [
                    [
                        [-1.4639282223940357, 12.35878304481958],
                        [-1.4611816403632567, 12.35878304481958],
                        [-1.4611816403632567, 12.361465965167433],
                        [-1.4639282223940357, 12.361465965167433],
                        [-1.4639282223940357, 12.35878304481958]
                    ]
                ]
            ]
        },
        "type": "Feature",
        "id": 53,
        "properties": {
            "y": 70071,
            "x": 65003,
            "state": 0,
            "locked": null,
            "zoom": 17
        }
    }, {
        [...]
    }]
}
```

Notes:
 
 - x, y and zoom: the position of the task is in a mercator grid. May not be available if the task is an arbitrary polygon.
 - state: the current state of the task.
  - 0: ready, not worked on yet,
  - 1: invalidated,
  - 2: done,
  - 3: validated,
  - -1: removed.
 - locked: tells whether the task is currently locked or not.

## ~~Task details~~

**GET** `/project/{project}/task/{task}.json`

Returns the details informations about a task.

Response:

```json
{
    "geometry": {
        "type": "MultiPolygon",
        "coordinates": [
            [
                [
                    [-1.4639282223940357, 12.35878304481958],
                    [-1.4611816403632567, 12.35878304481958],
                    [-1.4611816403632567, 12.361465965167433],
                    [-1.4639282223940357, 12.361465965167433],
                    [-1.4639282223940357, 12.35878304481958]
                ]
            ]
        ]
    },
    "type": "Feature",
    "id": 53,
    "properties": {
        "y": 70071,
        "x": 65003,
        "state": 0,
        "locked": null,
        "zoom": 17
    }
}
```

## ~~Validate~~

**PUT** `/project/{project}/task/{task}/validate`

Params:

 - Comment

Response:

```json
{
    "msg": "Task validated",
    "success": true
}
```

Note:

The task MUST be locked.

## ~~Invalidate~~

**PUT** `/project/{project}/task/{task}/invalidate`

Params:
 
 - Comment

Response:

```json
{
    "msg": "Task invalidated",
    "success": true
}
```

Note:

The task MUST be locked.

## ~~Lock~~

**PUT** `/project/{project}/task/{task}/lock`

Locks the given task. Required prior to mark as done or validate. Other contributors will not be able to change the task state if task is locked.
A task may be automatically unlocked after a given amount of time (2 hours).

Response:

```json
{
    "msg": "Task locked",
    "success": true
}
```

## ~~Unlock~~

**PUT** `/project/{project}/task/{task}/unlock`

Unlocks the given task.

Response:

```json
{
    "msg": "Task unlocked",
    "success": true
}
```

## ~~Create a task~~

**POST** `/project/{project}/task`

Creates a new task in the given project.

Params:

 - x, y, z: The position (column, row, and zoom) in the web mercator grid. Only valid if the project is in a "grid mode".
 - geom: a GeoJSON encoded polygon geometry to create the task with. Only valid if the project is in a "arbitrary geometries mode".

Response:

```json
{
    "msg": "Task created",
    "task": {
        "id": 24
    },
    "success": true
}
```