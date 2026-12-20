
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

# Postman Screenshots:
<img width="1032" height="758" alt="Screenshot 2026-12-20 215912" src="https://github.com/user-attachments/assets/bfeeed48-abb3-4607-9ee4-f89f1c222c5b" />
# OverBooking
<img width="1036" height="742" alt="Screenshot 2026-12-20 220710" src="https://github.com/user-attachments/assets/75cc246e-9f56-4e7a-9c53-f511a46ad15d" />
## Successful cancellation
<img width="1077" height="837" alt="Screenshot 2026-12-20 221131" src="https://github.com/user-attachments/assets/c6449b7f-bbd1-4464-ac7a-734d03576628" />
<img width="1056" height="835" alt="Screenshot 2026-12-20 221221" src="https://github.com/user-attachments/assets/182522a8-6703-4d79-aa3a-2b1f76e95dba" />



