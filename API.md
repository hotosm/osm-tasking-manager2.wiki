**/!\ work in progress
The ~~strikethrough~~ items are not implemented yet.
**

This page describe the API for the Tasking Manager.

# General Information

This API is based on the ideas of the RESTful API.

## Projects

~~### Read: GET /project.json~~

Returns the list of projects.

#### Response

...

### Read: ~~GET /project/{id}.json~~

Return the properties for a project for the given id.

#### Parameters

**id**: The id of the project

#### Response

...

### Read: GET /project/{id}/tasks.json

Returns the list of tasks for a project.

#### Parameters

**id**: The id of the project

#### Response

``` javascript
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
}
```

#### Notes
 
 - x, y and zoom: the position of the task is in a mercator grid. May not be available if the task is an arbitrary polygon.
 - state: the current state of the task.
  - 0: ready, not worked on yet,
  - 1: invalidated,
  - 2: done,
  - 3: validated,
  - -1: removed.
 - locked: tells whether the task is currently locked or not.