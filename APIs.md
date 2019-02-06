## APIs documentation:

| type | resource      | description                       |
|:--------------|:--------------|:----------------------------------|
| `GET` | `get-events-list`      | get events for user
| `GET` | `/get-day`      | get events in this day for user
| `GET` | `/get-merge-events`    | get the merge of events with freerooms of povo
| `PUT` | `/put-event`    | put new event in database
| `DELETE` | `/delete-events`    | delete of events in this day for the logged user
| `DELETE` | `/delete-day`    | delete the previous merge day if already exist in database


### `/put-event` required parameters

The object sended must be a json with the following parameters

| Field parameter | Description |
|-----------------------|-------------|
| `googleId` | ID google of logged user |
| `title` | A string with the name of event |
| `date` | Date in the format `dd-mm-yyyy` |
| `start_time` | Time in the format `hh:mm` |
| `end_time` | Time in the format `hh:mm` |

### `/delete-events` required parameters

The object sended must be a json with the following parameters

| Field parameter | Description |
|-----------------------|-------------|
| `googleId` | ID google of logged user |
