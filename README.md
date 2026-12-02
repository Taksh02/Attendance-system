# Employee Attendance System

REST backend to manage employees and track daily check-in/check-out, built with
**FastAPI + SQLAlchemy + SQLite**.

## Features
- Employee CRUD (unique employee code + email)
- Check-in / check-out with auto timestamps and hours worked
- Attendance history per employee with date-range filter
- Daily attendance report for all employees
- Input validation + proper HTTP errors (404 / 409 / 400 / 422)
- One record per employee per day (DB unique constraint)

## Run
```bash
pip install -r requirements.txt
uvicorn main:app --reload
```
Open http://127.0.0.1:8000/docs for interactive Swagger UI.

## API
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /employees | Add employee |
| GET | /employees | List (optional `?department=`) |
| GET/PUT/DELETE | /employees/{emp_code} | Read / update / delete |
| POST | /attendance/check-in | `{"emp_code": "E001"}` |
| POST | /attendance/check-out | `{"emp_code": "E001"}` |
| GET | /employees/{emp_code}/attendance | History (`?start=&end=`) |
| GET | /attendance?day=YYYY-MM-DD | Daily report |

## Example
```bash
curl -X POST localhost:8000/employees -H "Content-Type: application/json" \
 -d '{"emp_code":"E001","name":"Ravi Patel","email":"ravi@x.com","department":"IT"}'
curl -X POST localhost:8000/attendance/check-in -H "Content-Type: application/json" -d '{"emp_code":"E001"}'
```

## Database design
- `employees(id, emp_code UNIQUE, name, email UNIQUE, department, created_at)`
- `attendance(id, employee_id FK, work_date, check_in, check_out)` — UNIQUE(employee_id, work_date)
