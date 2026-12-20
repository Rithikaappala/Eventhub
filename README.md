
## Run locally

From the project directory in PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe manage.py migrate
.\venv\Scripts\python.exe manage.py runserver
```

## API endpoints

All API routes start with `/api/` and use a trailing slash. Replace `<id>`
with the relevant event or reservation ID.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/` | List the registered API routes. |
| GET | `/api/events/` | List events. Filter with `?status=upcoming` and/or `?venue=London`; the venue filter is case-insensitive and matches part of the name. |
| POST | `/api/events/` | Create an event. |
| GET | `/api/events/<id>/` | Retrieve an event, including its number of confirmed reservations. |
| PUT | `/api/events/<id>/` | Update an event with a complete representation. |
| PATCH | `/api/events/<id>/` | Partially update an event. |
| DELETE | `/api/events/<id>/` | Delete an event and its reservations. |
| GET | `/api/reservations/` | List reservations. Filter by event with `?event_id=<id>`. |
| POST | `/api/reservations/` | Create a reservation and deduct its seats from the event's available seats. |
| GET | `/api/reservations/<id>/` | Retrieve a reservation. |
| POST | `/api/reservations/<id>/cancel/` | Cancel a reservation and return its seats to the event. |

## Design decision

Reservations allow only GET and POST requests. PUT, PATCH, and DELETE are
disabled because direct updates or deletion do not adjust available seats.
The POST cancellation endpoint returns the reserved seats to the event.
