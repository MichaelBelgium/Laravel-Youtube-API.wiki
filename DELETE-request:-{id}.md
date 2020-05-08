Deletes downloaded mp3 and mp4 files for a youtube id

## Request parameters:

| Parameter		| Required	| Type | Description |
|-----------|----------|-------------|-------------|
| id	| Yes	| string |  The youtube identifier of which the files have to be removed |

## Response

| Parameter |  Type | Description |
|-----------|-------------|-------------|
| error	| boolean, false |  Always false on this route  |
| message | string | A message saying which files has been removed and which have not |