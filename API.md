Chrome100 offers an API for anyone to use.

# Request a recovery image

| Method | Endpoint                                    |
| ------ | ------------------------------------------- |
| `GET`  | [/api/download](https://chrome100.dev/api/download) |

Search Query:

| Parameter | Type     | Description                                     |
| --------- | -------- | ----------------------------------------------- |
| Board     | `String`   | The board the recovery image will be used on  |
| Release   | `Integer`  | The version of Chrome in the recovery image   |

Response Headers:

A 302 Redirect to the requested recovery image `.zip` file

# List of boards and versions

Returns a JSON object containing pairs of board names and arrays of chrome versions the board is compatible with. 

| Method | Endpoint                            |
| ------ | ----------------------------------- |
| `GET`  | [/api/data](https://chrome100.dev/api/data) |

Response Headers:

```
Content-Type: application/json
```

Response Body:

```json
{
	"reks": ["48","51","52","53","56","57","58","59","60","61","62","65","66","68","69","70","71","72","73","74","75","76","78","79","80","81","83","84","85","86","87","88","89","90","91"]
}
```