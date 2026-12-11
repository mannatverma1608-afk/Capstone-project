# Capstone-project
SeatDesk: A Secured Seat-Booking Desk for Intercity Bus Travel — Capstone Project
seatdesk/
├── .env.example
├── .gitignore
├── requirements.txt
├── seed_data.py
├── mock_llm.py
├── advisories.py
├── db.py
├── models.py
├── load_seed.py
├── schemas.py
├── security.py
├── algo.py
├── llm_client.py
├── main.py
├── sql/
│   └── reports.sql
├── web/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── api.js
│       └── app.js
└── README.md
```[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)

---

### Configuration & Dependency Files

#### `.gitignore`
```gitignore
.env
*.db
notifications.log
__pycache__/
.venv/
venv/
seed.json
```[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)

#### `.env.example`
```env
DATABASE_URL=sqlite:///./seatdesk.db
JWT_SECRET=seatdesk-dev-secret-key-at-least-32-chars-long
JWT_EXPIRE_MINUTES=60
LLM_MODE=mock
GEMINI_API_KEY=
```[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)

#### `requirements.txt`
```txt
fastapi==0.165.0
uvicorn==0.54.0
SQLAlchemy==2.1.9
pydantic==2.14.4
python-dotenv==1.2.4
bcrypt==5.0.0
PyJWT==2.15.1
httpx==0.28.1
```[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)

---

### Supplied Unmodified Files

#### `seed_data.py`
```python
"""SeatDesk deterministic seed data. Usage: python seed_data.py -> writes seed.json"""
import json
import random
from datetime import datetime, timedelta

FMT = "%Y-%m-%d %H:%M:%S"
DESK_NOW = "2026-12-01 09:00:00"          # the desk's fixed "current time"
DEMO_PASSWORD = "SeatDesk@2026"           # every seeded user logs in with this

ROUTES = [  # (origin, destination, distance_km)
    ("Bengaluru", "Chennai", 346), ("Chennai", "Bengaluru", 346),
    ("Bengaluru", "Hyderabad", 570), ("Hyderabad", "Bengaluru", 570),
    ("Pune", "Mumbai", 150), ("Mumbai", "Pune", 150),
    ("Mumbai", "Goa", 590), ("Goa", "Mumbai", 590),
    ("Pune", "Goa", 450), ("Hyderabad", "Pune", 560),
]
OPERATORS = ["Coastline Express", "Highway Kings"]
BUS_TYPES = {  # bus_type: (fare in paise per km, total seats)
    "AC Sleeper": (260, 30), "AC Seater": (190, 40), "Non-AC Seater": (130, 44),
}
# (day offset from DESK_NOW's date, departure time): 1 past trip + 4 future trips per route
SLOTS = [(-1, "20:30"), (0, "18:00"), (1, "06:15"), (1, "21:45"), (2, "10:00")]
NAMES = ["Aarav", "Diya", "Kabir", "Meera", "Rohan", "Isha", "Vivaan", "Anaya",
         "Arjun", "Saanvi", "Dev", "Tara", "Ishaan", "Riya", "Nikhil", "Pooja"]


def build():
    rng = random.Random(2026)
    now = datetime.strptime(DESK_NOW, FMT)
    users = [
        {"id": 1, "email": "ops.manager@seatdesk.test", "full_name": "Ops Manager", "role": "operator"},
        {"id": 2, "email": "ops.lead@seatdesk.test", "full_name": "Ops Lead", "role": "operator"},
        {"id": 3, "email": "conductor.one@seatdesk.test", "full_name": "Conductor One", "role": "conductor"},
        {"id": 4, "email": "conductor.two@seatdesk.test", "full_name": "Conductor Two", "role": "conductor"},
    ]
    for i, name in enumerate(NAMES):
        users.append({"id": 5 + i, "email": f"{name.lower()}@mail.test",
                      "full_name": f"{name} Rao", "role": "passenger"})
    passenger_ids = [u["id"] for u in users if u["role"] == "passenger"]

    routes = [{"id": i + 1, "origin": o, "destination": d, "distance_km": km}
              for i, (o, d, km) in enumerate(ROUTES)]
    trips = []
    for r in routes:
        for k, (day, hhmm) in enumerate(SLOTS):
            bus_type = rng.choice(list(BUS_TYPES))
            paise_per_km, seats = BUS_TYPES[bus_type]
            fare = r["distance_km"] * paise_per_km // 100 // 10 * 10 + 10 * rng.randint(0, 3)
            date = (now + timedelta(days=day)).strftime("%Y-%m-%d")
            trips.append({"id": len(trips) + 1, "route_id": r["id"],
                          "operator": OPERATORS[k % 2], "departure_at": f"{date} {hhmm}:00",
                          "bus_type": bus_type, "fare_inr": fare, "total_seats": seats})

    bookings, ledger = [], []
    left = {t["id"]: t["total_seats"] for t in trips}
    for _ in range(110):
        trip = trips[rng.randint(0, len(trips) - 2)]   # the last trip never gets a booking
        seats = rng.randint(1, 4)
        if seats > left[trip["id"]]:
            continue
        left[trip["id"]] -= seats
        roll, paid = rng.random(), rng.random() < 0.5
        if trip["departure_at"] < DESK_NOW:             # already departed
            status = "completed" if roll < 0.85 else "cancelled"
        else:
            status = "held" if roll < 0.20 else ("confirmed" if roll < 0.80 else "cancelled")
        age = rng.randint(1, 60) if status == "held" else rng.randint(1, 2880)  # minutes
        bid = len(bookings) + 1
        amount = seats * trip["fare_inr"]
        bookings.append({"id": bid, "trip_id": trip["id"], "passenger_id": rng.choice(passenger_ids),
                         "seats": seats, "amount_inr": amount, "status": status,
                         "created_at": (now - timedelta(minutes=age)).strftime(FMT)})
        if status in ("confirmed", "completed") or (status == "cancelled" and paid):
            ledger.append({"booking_id": bid, "entry_type": "charge", "amount_inr": amount})
        if status == "cancelled" and paid:
            ledger.append({"booking_id": bid, "entry_type": "refund", "amount_inr": amount})
    return {"desk_now": DESK_NOW, "demo_password": DEMO_PASSWORD, "users": users,
            "routes": routes, "trips": trips, "bookings": bookings, "ledger": ledger}


if __name__ == "__main__":
    data = build()
    with open("seed.json", "w") as f:
        json.dump(data, f, indent=1, sort_keys=True)
    print({k: len(v) for k, v in data.items() if isinstance(v, list)})


"""Offline, deterministic stand-ins for an LLM and an embedding model. No key, no network."""
import json
import re
import zlib

KNOWN_CITIES = ["Bengaluru", "Chennai", "Hyderabad", "Pune", "Mumbai", "Goa"]


def mock_parse_trip_request(text):
    """Return a JSON *string* with keys origin, destination, max_fare_inr, bus_type
    (null when absent), or "" (an empty reply) when nothing useful can be extracted."""
    lowered = text.lower()
    found = sorted(((lowered.find(c.lower()), c) for c in KNOWN_CITIES if c.lower() in lowered))
    cities = [c for _, c in found]
    origin = destination = None
    if len(cities) >= 2:
        origin, destination = cities[0], cities[1]
    elif len(cities) == 1:
        if re.search(r"\bto\s+" + cities[0].lower(), lowered):
            destination = cities[0]
        else:
            origin = cities[0]
    fare = re.search(r"(?:under|below|within|upto|up to|max)\s*(?:inr|rs\.?|rupees)?\s*(\d[\d,]*)", lowered)
    max_fare = int(fare.group(1).replace(",", "")) if fare else None
    bus_type = None
    if re.search(r"non[- ]?ac", lowered):
        bus_type = "Non-AC Seater"
    elif "sleeper" in lowered:
        bus_type = "AC Sleeper"
    elif re.search(r"\bac\b", lowered):
        bus_type = "AC Seater"
    if not cities and re.search(r"\bto\b", lowered):   # a route between places we do not serve
        return ""
    if origin is None and destination is None and max_fare is None and bus_type is None:
        return ""
    return json.dumps({"origin": origin, "destination": destination,
                       "max_fare_inr": max_fare, "bus_type": bus_type})


STOP_WORDS = {"a", "an", "the", "i", "if", "is", "are", "of", "to", "in", "for", "and", "or", "at",
              "it", "my", "you", "can", "be", "on", "this", "that", "with", "than", "each", "may"}


def mock_embed(text, dim=256):
    """Hashed bag-of-words embedding: one count per word bucket (crc32 is stable across runs)."""
    vec = [0.0] * dim
    for word in re.findall(r"[a-z0-9]+", text.lower()):
        if word not in STOP_WORDS:
            vec[zlib.crc32(word.encode()) % dim] += 1.0
    return vec
```[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span)

#### `advisories.py`
```python
"""Eight short passenger advisories used by the policy search in Part C."""

ADVISORIES = [
    {"id": 1, "title": "Cancellation and refund policy",
     "text": "Cancel a confirmed ticket at least 24 hours before departure for a 90 percent refund. Between 12 and 24 hours before departure the refund is 50 percent. Within 12 hours of departure or after departure no refund is given."},
    {"id": 2, "title": "Luggage allowance",
     "text": "Each passenger may carry one suitcase up to 20 kg in the luggage hold and one small bag in the cabin. Extra bags are charged at INR 100 per piece at boarding."},
    {"id": 3, "title": "Boarding time",
     "text": "Reach the boarding point 15 minutes before departure. The conductor checks the ticket and marks each passenger as boarded."},
    {"id": 4, "title": "Sleeper berth rules",
     "text": "Sleeper berths are single or double. Solo travellers are placed in single berths. Shoes must be left in the rack near the door."},
    {"id": 5, "title": "Seat hold timer",
     "text": "A held seat is released automatically if payment is not completed within 15 minutes. Pay quickly to keep the reservation."},
    {"id": 6, "title": "Rest stops",
     "text": "Long routes stop for a meal break of 20 minutes at a highway restaurant. Drivers change at the midpoint of journeys over 500 km."},
    {"id": 7, "title": "Child fares",
     "text": "Children under 5 travel free without a seat. A child above 5 years needs a full ticket and a seat of their own."},
    {"id": 8, "title": "Delayed departure",
     "text": "If a bus departs more than 2 hours late the passenger can cancel and receive a full refund of the ticket amount."},
]


# PART A - DATABASE, MODELS, SEED LOADER & SQL REPORTS


import os
from dotenv import load_dotenv
from sqlalchemy import create_engine, event
from sqlalchemy.orm import DeclarativeBase, sessionmaker

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./seatdesk.db")

connect_args = {"check_same_thread": False} if DATABASE_URL.startswith("sqlite") else {}
engine = create_engine(DATABASE_URL, connect_args=connect_args)

if DATABASE_URL.startswith("sqlite"):
    @event.listens_for(engine, "connect")
    def _set_sqlite_pragma(dbapi_connection, _connection_record):
        cursor = dbapi_connection.cursor()
        cursor.execute("PRAGMA foreign_keys=ON;")
        cursor.close()

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


class Base(DeclarativeBase):
    pass


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```[span_32](start_span)[span_32](end_span)

#### `models.py`
```python
from sqlalchemy import CheckConstraint, ForeignKey, Integer, String
from sqlalchemy.orm import Mapped, mapped_column, relationship
from db import Base


class User(Base):
    __tablename__ = "users"
    __table_args__ = (
        CheckConstraint("role IN ('passenger', 'operator', 'conductor')", name="ck_users_role"),
    )

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, nullable=False)
    password_hash: Mapped[str] = mapped_column(String(255), nullable=False)
    full_name: Mapped[str] = mapped_column(String(100), nullable=False)
    role: Mapped[str] = mapped_column(String(20), nullable=False, default="passenger")


class Route(Base):
    __tablename__ = "routes"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    origin: Mapped[str] = mapped_column(String(50), nullable=False)
    destination: Mapped[str] = mapped_column(String(50), nullable=False)
    distance_km: Mapped[int] = mapped_column(Integer, nullable=False)

    trips: Mapped[list["Trip"]] = relationship("Trip", back_populates="route")


class Trip(Base):
    __tablename__ = "trips"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    route_id: Mapped[int] = mapped_column(Integer, ForeignKey("routes.id"), nullable=False)
    operator: Mapped[str] = mapped_column(String(50), nullable=False)
    departure_at: Mapped[str] = mapped_column(String(19), nullable=False)
    bus_type: Mapped[str] = mapped_column(String(20), nullable=False)
    fare_inr: Mapped[int] = mapped_column(Integer, nullable=False)
    total_seats: Mapped[int] = mapped_column(Integer, nullable=False)

    route: Mapped["Route"] = relationship("Route", back_populates="trips")
    bookings: Mapped[list["Booking"]] = relationship("Booking", back_populates="trip")


class Booking(Base):
    __tablename__ = "bookings"
    __table_args__ = (
        CheckConstraint(
            "status IN ('held', 'confirmed', 'boarded', 'completed', 'cancelled')",
            name="ck_bookings_status",
        ),
    )

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    trip_id: Mapped[int] = mapped_column(Integer, ForeignKey("trips.id"), nullable=False)
    passenger_id: Mapped[int] = mapped_column(Integer, ForeignKey("users.id"), nullable=False)
    seats: Mapped[int] = mapped_column(Integer, nullable=False)
    amount_inr: Mapped[int] = mapped_column(Integer, nullable=False)
    status: Mapped[str] = mapped_column(String(20), nullable=False, default="held")
    created_at: Mapped[str] = mapped_column(String(19), nullable=False)

    trip: Mapped["Trip"] = relationship("Trip", back_populates="bookings")


class LedgerEntry(Base):
    __tablename__ = "ledger"
    __table_args__ = (
        CheckConstraint("entry_type IN ('charge', 'refund')", name="ck_ledger_entry_type"),
    )

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    booking_id: Mapped[int] = mapped_column(Integer, ForeignKey("bookings.id"), nullable=False)
    entry_type: Mapped[str] = mapped_column(String(10), nullable=False)
    amount_inr: Mapped[int] = mapped_column(Integer, nullable=False)
```[span_33](start_span)[span_33](end_span)[span_34](start_span)[span_34](end_span)

#### `load_seed.py`
```python
import bcrypt
from sqlalchemy import text
from db import Base, SessionLocal, engine
from models import Booking, LedgerEntry, Route, Trip, User
from seed_data import build


def load():
    Base.metadata.drop_all(bind=engine)
    Base.metadata.create_all(bind=engine)

    data = build()
    hashed_pw = bcrypt.hashpw(
        data["demo_password"].encode("utf-8"), bcrypt.gensalt()
    ).decode("utf-8")

    db = SessionLocal()
    try:
        for u in data["users"]:
            db.add(
                User(
                    id=u["id"],
                    email=u["email"],
                    password_hash=hashed_pw,
                    full_name=u["full_name"],
                    role=u["role"],
                )
            )
        db.flush()

        for r in data["routes"]:
            db.add(
                Route(
                    id=r["id"],
                    origin=r["origin"],
                    destination=r["destination"],
                    distance_km=r["distance_km"],
                )
            )
        db.flush()

        for t in data["trips"]:
            db.add(
                Trip(
                    id=t["id"],
                    route_id=t["route_id"],
                    operator=t["operator"],
                    departure_at=t["departure_at"],
                    bus_type=t["bus_type"],
                    fare_inr=t["fare_inr"],
                    total_seats=t["total_seats"],
                )
            )
        db.flush()

        for b in data["bookings"]:
            db.add(
                Booking(
                    id=b["id"],
                    trip_id=b["trip_id"],
                    passenger_id=b["passenger_id"],
                    seats=b["seats"],
                    amount_inr=b["amount_inr"],
                    status=b["status"],
                    created_at=b["created_at"],
                )
            )
        db.flush()

        for idx, entry in enumerate(data["ledger"], start=1):
            db.add(
                LedgerEntry(
                    id=idx,
                    booking_id=entry["booking_id"],
                    entry_type=entry["entry_type"],
                    amount_inr=entry["amount_inr"],
                )
            )

        db.commit()

        if engine.dialect.name == "postgresql":
            for tbl in ("users", "routes", "trips", "bookings", "ledger"):
                db.execute(
                    text(
                        f"SELECT setval(pg_get_serial_sequence('{tbl}', 'id'), "
                        f"(SELECT COALESCE(MAX(id), 1) FROM {tbl}));"
                    )
                )
            db.commit()
    finally:
        db.close()

    print(
        f"loaded: users={len(data['users'])} routes={len(data['routes'])} "
        f"trips={len(data['trips'])} bookings={len(data['bookings'])} "
        f"ledger={len(data['ledger'])}"
    )


if __name__ == "__main__":
    load()
```[span_35](start_span)[span_35](end_span)[span_36](start_span)[span_36](end_span)

#### `sql/reports.sql`
```sql
-- R1
SELECT
    r.origin,
    r.destination,
    COUNT(b.id) AS bookings,
    SUM(b.seats) AS seats,
    SUM(b.amount_inr) AS amount_inr
FROM bookings b
JOIN trips t ON b.trip_id = t.id
JOIN routes r ON t.route_id = r.id
WHERE b.status != 'cancelled'
GROUP BY r.id, r.origin, r.destination;

-- R2
SELECT
    t.bus_type,
    SUM(b.amount_inr) AS amount_inr
FROM bookings b
JOIN trips t ON b.trip_id = t.id
WHERE b.status != 'cancelled'
GROUP BY t.bus_type
HAVING SUM(b.amount_inr) > 60000;

-- R3
SELECT
    t.id,
    r.origin,
    r.destination,
    COUNT(b.id) AS bookings
FROM trips t
JOIN routes r ON t.route_id = r.id
LEFT JOIN bookings b ON b.trip_id = t.id
GROUP BY t.id, r.origin, r.destination
HAVING COUNT(b.id) = 0;

-- R4
SELECT
    id,
    created_at
FROM bookings
WHERE status = 'held'
  AND created_at < '2026-12-01 08:45:00';

-- R5
SELECT
    entry_type,
    COUNT(*) AS entries,
    SUM(amount_inr) AS amount_inr
FROM ledger
GROUP BY entry_type;
```[span_37](start_span)[span_37](end_span)[span_38](start_span)[span_38](end_span)

---

### Part B & Part C — Security, Schemas, Algorithms, LLM Client & FastAPI App

#### `security.py`
```python
import os
from datetime import datetime, timedelta, timezone
import bcrypt
import jwt
from dotenv import load_dotenv
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from sqlalchemy.orm import Session
from db import get_db
from models import User

load_dotenv()

JWT_SECRET = os.getenv("JWT_SECRET", "seatdesk-dev-secret-key-at-least-32-chars-long")
JWT_EXPIRE_MINUTES = int(os.getenv("JWT_EXPIRE_MINUTES", "60"))
JWT_ALGORITHM = "HS256"

bearer_scheme = HTTPBearer(auto_error=False)


def hash_password(plain_password: str) -> str:
    return bcrypt.hashpw(plain_password.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")


def verify_password(plain_password: str, password_hash: str) -> bool:
    pw_bytes = plain_password.encode("utf-8")
    if len(pw_bytes) > 72:
        return False
    return bcrypt.checkpw(pw_bytes, password_hash.encode("utf-8"))


def create_access_token(user_id: int, role: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(minutes=JWT_EXPIRE_MINUTES)
    payload = {
        "sub": str(user_id),
        "role": role,
        "exp": expire,
    }
    return jwt.encode(payload, JWT_SECRET, algorithm=JWT_ALGORITHM)


def get_current_user(
    credentials: HTTPAuthorizationCredentials | None = Depends(bearer_scheme),
    db: Session = Depends(get_db),
) -> User:
    if credentials is None or credentials.scheme.lower() != "bearer":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Not authenticated",
        )
    token = credentials.credentials
    try:
        payload = jwt.decode(token, JWT_SECRET, algorithms=[JWT_ALGORITHM])
        sub = payload.get("sub")
        if sub is None:
            raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid token")
        user_id = int(sub)
    except (jwt.PyJWTError, ValueError, TypeError):
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid or expired token")

    user = db.get(User, user_id)
    if user is None:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="User not found")
    return user


def require_roles(*allowed_roles: str):
    def _checker(current_user: User = Depends(get_current_user)) -> User:
        if current_user.role not in allowed_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions",
            )
        return current_user

    return _checker
```[span_39](start_span)[span_39](end_span)[span_40](start_span)[span_40](end_span)[span_41](start_span)[span_41](end_span)[span_42](start_span)[span_42](end_span)

#### `schemas.py`
```python
from typing import Literal
from pydantic import BaseModel, Field, field_validator


class RegisterRequest(BaseModel):
    email: str
    password: str
    full_name: str

    @field_validator("password")
    @classmethod
    def validate_password_length(cls, v: str) -> str:
        if len(v) < 8 or len(v.encode("utf-8")) > 72:
            raise ValueError("Password must be at least 8 characters and at most 72 bytes")
        return v


class LoginRequest(BaseModel):
    email: str
    password: str


class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"


class UserOut(BaseModel):
    id: int
    email: str
    full_name: str
    role: str


class TripOut(BaseModel):
    id: int
    origin: str
    destination: str
    operator: str
    departure_at: str
    bus_type: str
    fare_inr: int
    seats_left: int


class TripPage(BaseModel):
    items: list[TripOut]
    total: int
    page: int
    limit: int


class BookingCreateRequest(BaseModel):
    trip_id: int
    seats: int = Field(..., ge=1, le=6)


class BookingOut(BaseModel):
    id: int
    trip_id: int
    passenger_id: int
    seats: int
    amount_inr: int
    status: str
    created_at: str


class BookingPage(BaseModel):
    items: list[BookingOut]
    total: int
    page: int
    limit: int


class BookingStatusUpdateRequest(BaseModel):
    status: Literal["boarded", "completed"]


class CancelResponse(BaseModel):
    id: int
    status: str
    refund_inr: int


class OperatorSummaryOut(BaseModel):
    revenue_inr: int
    bookings_by_status: dict[str, int]
    busiest_route: str | None
    busiest_route_seats: int


class ReleaseStaleResponse(BaseModel):
    released: int
    booking_ids: list[int]


class TimetableItem(BaseModel):
    trip_id: int
    operator: str
    departure_at: str


class TripQuery(BaseModel):
    origin: str | None = None
    destination: str | None = None
    max_fare_inr: int | None = None
    bus_type: str | None = None


class AISearchRequest(BaseModel):
    query: str


class AISearchResponse(BaseModel):
    parsed: TripQuery
    total: int
    trips: list[TripOut]


class AdvisorySearchItem(BaseModel):
    id: int
    title: str
    score: float
```[span_43](start_span)[span_43](end_span)[span_44](start_span)[span_44](end_span)[span_45](start_span)[span_45](end_span)[span_46](start_span)[span_46](end_span)[span_47](start_span)[span_47](end_span)[span_48](start_span)[span_48](end_span)[span_49](start_span)[span_49](end_span)

#### `algo.py`
```python
import math


def merge_sorted(a, b, key=lambda x: x):
    result = []
    i, j = 0, 0
    len_a, len_b = len(a), len(b)
    while i < len_a and j < len_b:
        if key(a[i]) <= key(b[j]):
            result.append(a[i])
            i += 1
        else:
            result.append(b[j])
            j += 1
    while i < len_a:
        result.append(a[i])
        i += 1
    while j < len_b:
        result.append(b[j])
        j += 1
    return result


def second_highest_fare(fares):
    largest = None
    second = None
    for fare in fares:
        if largest is None or fare > largest:
            second = largest
            largest = fare
        elif fare < largest and (second is None or fare > second):
            second = fare
    return second


def duplicate_bookings(bookings):
    counts = {}
    for b in bookings:
        pair = (b["passenger_id"], b["trip_id"])
        counts[pair] = counts.get(pair, 0) + 1
    return sorted(pair for pair, count in counts.items() if count > 1)


def pairs_for_budget_nested(fares, budget):
    pairs = []
    comparisons = 0
    n = len(fares)
    for i in range(n):
        for j in range(i + 1, n):
            comparisons += 1
            if fares[i] + fares[j] == budget:
                pairs.append((i, j))
    return pairs, comparisons


def pairs_for_budget_hashed(fares, budget):
    pairs = []
    lookups = 0
    seen = {}
    for j, fare in enumerate(fares):
        complement = budget - fare
        lookups += 1
        if complement in seen:
            for i in seen[complement]:
                pairs.append((i, j))
        if fare not in seen:
            seen[fare] = []
        seen[fare].append(j)
    pairs.sort()
    return pairs, lookups


def cosine_similarity(a, b):
    dot = 0.0
    mag_a_sq = 0.0
    mag_b_sq = 0.0
    for x, y in zip(a, b):
        dot += x * y
        mag_a_sq += x * x
        mag_b_sq += y * y
    if mag_a_sq == 0.0 or mag_b_sq == 0.0:
        return 0.0
    return dot / (math.sqrt(mag_a_sq) * math.sqrt(mag_b_sq))
```[span_50](start_span)[span_50](end_span)[span_51](start_span)[span_51](end_span)[span_52](start_span)[span_52](end_span)

#### `llm_client.py`
```python
import os
from dotenv import load_dotenv
from pydantic import ValidationError
from mock_llm import mock_parse_trip_request
from schemas import TripQuery

load_dotenv()


def extract_trip_query(text: str) -> TripQuery:
    mode = os.getenv("LLM_MODE", "mock").strip().lower()
    if mode == "gemini":
        from google import genai
        from google.genai import types

        api_key = os.getenv("GEMINI_API_KEY")
        if not api_key:
            raise ValueError("GEMINI_API_KEY is missing")
        client = genai.Client(api_key=api_key)
        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=text,
            config=types.GenerateContentConfig(
                response_mime_type="application/json",
                response_schema=TripQuery,
                system_instruction=(
                    "Extract origin, destination, max_fare_inr, and bus_type from the user's "
                    "intercity bus search query. Use null for missing fields."
                ),
            ),
        )
        raw_json = response.text or ""
    else:
        raw_json = mock_parse_trip_request(text)

    if not raw_json or not raw_json.strip():
        raise ValueError("Empty model response")

    try:
        parsed = TripQuery.model_validate_json(raw_json)
    except ValidationError as exc:
        raise ValueError("Invalid model JSON") from exc

    if (
        parsed.origin is None
        and parsed.destination is None
        and parsed.max_fare_inr is None
        and parsed.bus_type is None
    ):
        raise ValueError("No search criteria extracted")

    return parsed
```[span_53](start_span)[span_53](end_span)[span_54](start_span)[span_54](end_span)

#### `main.py`
```python
import logging
import time
from datetime import datetime
from fastapi import BackgroundTasks, Depends, FastAPI, HTTPException, Query, Request, status
from fastapi.middleware.cors import CORSMiddleware
from sqlalchemy import func
from sqlalchemy.orm import Session
from advisories import ADVISORIES
from algo import cosine_similarity, merge_sorted
from db import get_db
from llm_client import extract_trip_query
from mock_llm import mock_embed
from models import Booking, LedgerEntry, Route, Trip, User
from schemas import (
    AdvisorySearchItem,
    AISearchRequest,
    AISearchResponse,
    BookingCreateRequest,
    BookingOut,
    BookingPage,
    BookingStatusUpdateRequest,
    CancelResponse,
    LoginRequest,
    OperatorSummaryOut,
    RegisterRequest,
    ReleaseStaleResponse,
    TimetableItem,
    TokenResponse,
    TripOut,
    TripPage,
    UserOut,
)
from security import (
    create_access_token,
    get_current_user,
    hash_password,
    require_roles,
    verify_password,
)
from seed_data import DESK_NOW, FMT

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("seatdesk")

app = FastAPI(title="SeatDesk API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5500"],
    allow_credentials=False,
    allow_methods=["*"],
    allow_headers=["*"],
)


@app.middleware("http")
async def process_time_middleware(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    elapsed = time.perf_counter() - start
    response.headers["X-Process-Time"] = f"{elapsed:.6f}"
    logger.info("%s %s -> %s (%.4fs)", request.method, request.url.path, response.status_code, elapsed)
    return response


def hours_until(departure_at: str, now: str) -> float:
    return (datetime.strptime(departure_at, FMT) - datetime.strptime(now, FMT)).total_seconds() / 3600


def compute_seats_left(db: Session, trip: Trip) -> int:
    occupied = (
        db.query(func.coalesce(func.sum(Booking.seats), 0))
        .filter(
            Booking.trip_id == trip.id,
            Booking.status.in_(["held", "confirmed", "boarded", "completed"]),
        )
        .scalar()
    )
    return trip.total_seats - int(occupied or 0)


def trip_to_out(db: Session, trip: Trip) -> TripOut:
    return TripOut(
        id=trip.id,
        origin=trip.route.origin,
        destination=trip.route.destination,
        operator=trip.operator,
        departure_at=trip.departure_at,
        bus_type=trip.bus_type,
        fare_inr=trip.fare_inr,
        seats_left=compute_seats_left(db, trip),
    )


def write_booking_notification(booking_id: int, trip_id: int, passenger_id: int, seats: int, amount_inr: int):
    with open("notifications.log", "a", encoding="utf-8") as f:
        f.write(
            f"booking {booking_id}: trip={trip_id} passenger={passenger_id} "
            f"seats={seats} amount_inr={amount_inr}\n"
        )


def query_filtered_trips(
    db: Session,
    origin: str | None = None,
    destination: str | None = None,
    bus_type: str | None = None,
    max_fare: int | None = None,
) -> list[Trip]:
    q = db.query(Trip).join(Route).filter(Trip.departure_at >= DESK_NOW)
    if origin:
        q = q.filter(func.lower(Route.origin) == origin.strip().lower())
    if destination:
        q = q.filter(func.lower(Route.destination) == destination.strip().lower())
    if bus_type:
        q = q.filter(func.lower(Trip.bus_type) == bus_type.strip().lower())
    if max_fare is not None:
        q = q.filter(Trip.fare_inr <= max_fare)
    return q.order_by(Trip.id.asc()).all()


@app.get("/health")
def health():
    return {"status": "ok"}


@app.post("/auth/register", response_model=TokenResponse, status_code=status.HTTP_201_CREATED)
def register(body: RegisterRequest, db: Session = Depends(get_db)):
    existing = db.query(User).filter(func.lower(User.email) == body.email.strip().lower()).first()
    if existing:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Email already registered")

    user = User(
        email=body.email.strip(),
        password_hash=hash_password(body.password),
        full_name=body.full_name.strip(),
        role="passenger",
    )
    db.add(user)
    db.commit()
    db.refresh(user)
    token = create_access_token(user.id, user.role)
    return TokenResponse(access_token=token)


@app.post("/auth/login", response_model=TokenResponse)
def login(body: LoginRequest, db: Session = Depends(get_db)):
    user = db.query(User).filter(func.lower(User.email) == body.email.strip().lower()).first()
    if not user or not verify_password(body.password, user.password_hash):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Wrong email or password",
        )
    token = create_access_token(user.id, user.role)
    return TokenResponse(access_token=token)


@app.get("/auth/me", response_model=UserOut)
def auth_me(current_user: User = Depends(get_current_user)):
    return UserOut(
        id=current_user.id,
        email=current_user.email,
        full_name=current_user.full_name,
        role=current_user.role,
    )


@app.get("/trips", response_model=TripPage)
def list_trips(
    origin: str | None = None,
    destination: str | None = None,
    bus_type: str | None = None,
    max_fare: int | None = Query(default=None, gt=0),
    page: int = Query(default=1, ge=1),
    limit: int = Query(default=10, ge=1, le=50),
    db: Session = Depends(get_db),
):
    matches = query_filtered_trips(db, origin=origin, destination=destination, bus_type=bus_type, max_fare=max_fare)
    total = len(matches)
    start = (page - 1) * limit
    sliced = matches[start : start + limit]
    return TripPage(
        items=[trip_to_out(db, t) for t in sliced],
        total=total,
        page=page,
        limit=limit,
    )


@app.get("/trips/{trip_id}", response_model=TripOut)
def get_trip(trip_id: int, db: Session = Depends(get_db)):
    trip = db.get(Trip, trip_id)
    if not trip:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Trip not found")
    return trip_to_out(db, trip)


@app.post("/bookings", response_model=BookingOut, status_code=status.HTTP_201_CREATED)
def create_booking(
    body: BookingCreateRequest,
    background_tasks: BackgroundTasks,
    current_user: User = Depends(require_roles("passenger")),
    db: Session = Depends(get_db),
):
    trip = db.get(Trip, body.trip_id)
    if not trip:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Trip not found")

    if trip.departure_at < DESK_NOW:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Trip has already departed")

    seats_left = compute_seats_left(db, trip)
    if body.seats > seats_left:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=f"Not enough seats available ({seats_left} seats left)",
        )

    booking = Booking(
        trip_id=trip.id,
        passenger_id=current_user.id,
        seats=body.seats,
        amount_inr=body.seats * trip.fare_inr,
        status="held",
        created_at=DESK_NOW,
    )
    db.add(booking)
    db.commit()
    db.refresh(booking)

    background_tasks.add_task(
        write_booking_notification,
        booking.id,
        booking.trip_id,
        booking.passenger_id,
        booking.seats,
        booking.amount_inr,
    )

    return BookingOut(
        id=booking.id,
        trip_id=booking.trip_id,
        passenger_id=booking.passenger_id,
        seats=booking.seats,
        amount_inr=booking.amount_inr,
        status=booking.status,
        created_at=booking.created_at,
    )


@app.get("/bookings", response_model=BookingPage)
def list_bookings(
    status_filter: str | None = Query(default=None, alias="status"),
    page: int = Query(default=1, ge=1),
    limit: int = Query(default=10, ge=1, le=50),
    current_user: User = Depends(require_roles("passenger", "operator")),
    db: Session = Depends(get_db),
):
    q = db.query(Booking)
    if current_user.role == "passenger":
        q = q.filter(Booking.passenger_id == current_user.id)
    if status_filter:
        q = q.filter(Booking.status == status_filter)
    matches = q.order_by(Booking.id.asc()).all()
    total = len(matches)
    start = (page - 1) * limit
    sliced = matches[start : start + limit]
    return BookingPage(
        items=[
            BookingOut(
                id=b.id,
                trip_id=b.trip_id,
                passenger_id=b.passenger_id,
                seats=b.seats,
                amount_inr=b.amount_inr,
                status=b.status,
                created_at=b.created_at,
            )
            for b in sliced
        ],
        total=total,
        page=page,
        limit=limit,
    )


@app.post("/bookings/{booking_id}/pay", response_model=BookingOut)
def pay_booking(
    booking_id: int,
    current_user: User = Depends(require_roles("passenger")),
    db: Session = Depends(get_db),
):
    booking = db.get(Booking, booking_id)
    if not booking:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Booking not found")
    if booking.passenger_id != current_user.id:
        raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="Not your booking")
    if booking.status != "held":
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Only held bookings can be paid")

    booking.status = "confirmed"
    db.add(LedgerEntry(booking_id=booking.id, entry_type="charge", amount_inr=booking.amount_inr))
    db.commit()
    db.refresh(booking)

    return BookingOut(
        id=booking.id,
        trip_id=booking.trip_id,
        passenger_id=booking.passenger_id,
        seats=booking.seats,
        amount_inr=booking.amount_inr,
        status=booking.status,
        created_at=booking.created_at,
    )


@app.patch("/bookings/{booking_id}/status", response_model=BookingOut)
def update_booking_status(
    booking_id: int,
    body: BookingStatusUpdateRequest,
    current_user: User = Depends(require_roles("operator", "conductor")),
    db: Session = Depends(get_db),
):
    booking = db.get(Booking, booking_id)
    if not booking:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Booking not found")

    valid_transitions = {
        ("confirmed", "boarded"),
        ("boarded", "completed"),
    }
    if (booking.status, body.status) not in valid_transitions:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Invalid status transition")

    booking.status = body.status
    db.commit()
    db.refresh(booking)

    return BookingOut(
        id=booking.id,
        trip_id=booking.trip_id,
        passenger_id=booking.passenger_id,
        seats=booking.seats,
        amount_inr=booking.amount_inr,
        status=booking.status,
        created_at=booking.created_at,
    )


@app.post("/bookings/{booking_id}/cancel", response_model=CancelResponse)
def cancel_booking(
    booking_id: int,
    current_user: User = Depends(require_roles("passenger")),
    db: Session = Depends(get_db),
):
    booking = db.get(Booking, booking_id)
    if not booking:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Booking not found")
    if booking.passenger_id != current_user.id:
        raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="Not your booking")
    if booking.status not in ("held", "confirmed"):
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="Booking cannot be cancelled")

    refund_inr = 0
    if booking.status == "confirmed":
        h = hours_until(booking.trip.departure_at, DESK_NOW)
        if h >= 24:
            pct = 90
        elif 12 <= h < 24:
            pct = 50
        else:
            pct = 0
        refund_inr = (booking.amount_inr * pct) // 100
        if refund_inr > 0:
            db.add(LedgerEntry(booking_id=booking.id, entry_type="refund", amount_inr=refund_inr))

    booking.status = "cancelled"
    db.commit()

    return CancelResponse(id=booking.id, status=booking.status, refund_inr=refund_inr)


@app.get("/operator/summary", response_model=OperatorSummaryOut)
def operator_summary(
    current_user: User = Depends(require_roles("operator")),
    db: Session = Depends(get_db),
):
    charges = (
        db.query(func.coalesce(func.sum(LedgerEntry.amount_inr), 0))
        .filter(LedgerEntry.entry_type == "charge")
        .scalar()
    )
    refunds = (
        db.query(func.coalesce(func.sum(LedgerEntry.amount_inr), 0))
        .filter(LedgerEntry.entry_type == "refund")
        .scalar()
    )
    revenue_inr = int(charges or 0) - int(refunds or 0)

    status_rows = (
        db.query(Booking.status, func.count(Booking.id))
        .group_by(Booking.status)
        .all()
    )
    bookings_by_status = {st: int(cnt) for st, cnt in status_rows if cnt > 0}

    busiest_row = (
        db.query(
            Route.id,
            Route.origin,
            Route.destination,
            func.coalesce(func.sum(Booking.seats), 0).label("total_seats"),
        )
        .join(Trip, Trip.route_id == Route.id)
        .join(Booking, Booking.trip_id == Trip.id)
        .filter(Booking.status != "cancelled")
        .group_by(Route.id, Route.origin, Route.destination)
        .order_by(func.sum(Booking.seats).desc(), Route.id.asc())
        .first()
    )

    if busiest_row:
        busiest_route = f"{busiest_row.origin} to {busiest_row.destination}"
        busiest_route_seats = int(busiest_row.total_seats)
    else:
        busiest_route = None
        busiest_route_seats = 0

    return OperatorSummaryOut(
        revenue_inr=revenue_inr,
        bookings_by_status=bookings_by_status,
        busiest_route=busiest_route,
        busiest_route_seats=busiest_route_seats,
    )


@app.post("/operator/release-stale-holds", response_model=ReleaseStaleResponse)
def release_stale_holds(
    current_user: User = Depends(require_roles("operator")),
    db: Session = Depends(get_db),
):
    held_bookings = (
        db.query(Booking)
        .filter(Booking.status == "held")
        .order_by(Booking.id.asc())
        .all()
    )
    now_dt = datetime.strptime(DESK_NOW, FMT)
    released_ids = []
    for b in held_bookings:
        created_dt = datetime.strptime(b.created_at, FMT)
        age_minutes = (now_dt - created_dt).total_seconds() / 60.0
        if age_minutes > 15:
            b.status = "cancelled"
            released_ids.append(b.id)

    db.commit()
    return ReleaseStaleResponse(released=len(released_ids), booking_ids=released_ids)


@app.get("/routes/{route_id}/timetable", response_model=list[TimetableItem])
def route_timetable(
    route_id: int,
    operator_a: str = Query(...),
    operator_b: str = Query(...),
    db: Session = Depends(get_db),
):
    route = db.get(Route, route_id)
    if not route:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Route not found")

    trips_a = (
        db.query(Trip)
        .filter(
            Trip.route_id == route_id,
            Trip.departure_at >= DESK_NOW,
            Trip.operator == operator_a,
        )
        .order_by(Trip.departure_at.asc(), Trip.id.asc())
        .all()
    )
    trips_b = (
        db.query(Trip)
        .filter(
            Trip.route_id == route_id,
            Trip.departure_at >= DESK_NOW,
            Trip.operator == operator_b,
        )
        .order_by(Trip.departure_at.asc(), Trip.id.asc())
        .all()
    )

    list_a = [
        TimetableItem(trip_id=t.id, operator=t.operator, departure_at=t.departure_at)
        for t in trips_a
    ]
    list_b = [
        TimetableItem(trip_id=t.id, operator=t.operator, departure_at=t.departure_at)
        for t in trips_b
    ]

    return merge_sorted(list_a, list_b, key=lambda item: item.departure_at)


@app.post("/ai/search", response_model=AISearchResponse)
def ai_search(body: AISearchRequest, db: Session = Depends(get_db)):
    try:
        parsed = extract_trip_query(body.query)
    except ValueError as exc:
        raise HTTPException(status_code=status.HTTP_502_BAD_GATEWAY, detail=str(exc))

    matches = query_filtered_trips(
        db,
        origin=parsed.origin,
        destination=parsed.destination,
        bus_type=parsed.bus_type,
        max_fare=parsed.max_fare_inr,
    )
    return AISearchResponse(
        parsed=parsed,
        total=len(matches),
        trips=[trip_to_out(db, t) for t in matches[:5]],
    )


@app.get("/advisories/search", response_model=list[AdvisorySearchItem])
def advisories_search(
    q: str = Query(..., min_length=3),
    top_k: int = Query(default=3, ge=1, le=8),
):
    q_vec = mock_embed(q)
    scored = []
    for adv in ADVISORIES:
        doc_text = f"{adv['title']} {adv['text']}"
        score = cosine_similarity(q_vec, mock_embed(doc_text))
        scored.append((score, adv["id"], adv["title"]))

    scored.sort(key=lambda item: (-item[0], item[1]))
    return [
        AdvisorySearchItem(id=adv_id, title=title, score=round(score, 4))
        for score, adv_id, title in scored[:top_k]
    ]
```[span_55](start_span)[span_55](end_span)[span_56](start_span)[span_56](end_span)[span_57](start_span)[span_57](end_span)[span_58](start_span)[span_58](end_span)[span_59](start_span)[span_59](end_span)[span_60](start_span)[span_60](end_span)[span_61](start_span)[span_61](end_span)[span_62](start_span)[span_62](end_span)[span_63](start_span)[span_63](end_span)

---
### Part D — Browser Client (`web/`)

#### `web/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SeatDesk — Intercity Bus Booking</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header class="navbar">
    <div class="brand">
      <h1>SeatDesk</h1>
      <span class="subtitle">Corridor Operations &amp; Booking Desk</span>
    </div>
    <form id="login-form" class="login-form">
      <input id="email" type="email" placeholder="Email" required />
      <input id="password" type="password" placeholder="Password" required />
      <button type="submit">Sign In</button>
    </form>
  </header>

  <main class="container">
    <section class="search-panel">
      <form id="search-form" class="search-form">
        <input id="origin" type="text" placeholder="Origin (e.g. Pune)" />
        <input id="destination" type="text" placeholder="Destination (e.g. Goa)" />
        <input id="max-fare" type="text" placeholder="Max Fare (INR)" />
        <button type="submit">Search Trips</button>
      </form>
      <p id="message" class="message"></p>
    </section>

    <section id="trip-list" class="trip-grid"></section>
  </main>

  <script src="js/api.js"></script>
  <script src="js/app.js"></script>
</body>
</html>
```[span_64](start_span)[span_64](end_span)[span_65](start_span)[span_65](end_span)

#### `web/css/style.css`
```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background-color: #f4f6f9;
  color: #1f2937;
  line-height: 1.5;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1rem 2rem;
  background-color: #1e293b;
  color: #ffffff;
}

.brand h1 {
  font-size: 1.4rem;
  font-weight: 700;
}

.subtitle {
  font-size: 0.85rem;
  color: #cbd5e1;
}

.login-form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.login-form input,
.search-form input {
  padding: 0.5rem 0.75rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 0.95rem;
}

button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 6px;
  background-color: #dc2626;
  color: #ffffff;
  font-weight: 600;
  cursor: pointer;
}

button:hover {
  background-color: #b91c1c;
}

.container {
  max-width: 1100px;
  margin: 1.5rem auto;
  padding: 0 1rem;
}

.search-panel {
  background-color: #ffffff;
  padding: 1.25rem;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  margin-bottom: 1.5rem;
}

.search-form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.search-form input {
  flex: 1 1 180px;
}

.message {
  margin-top: 0.75rem;
  font-weight: 600;
  color: #0f172a;
  min-height: 1.4rem;
}

#trip-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

.trip-card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

.trip-card h3 {
  font-size: 1.05rem;
  color: #0f172a;
}

.trip-card p {
  font-size: 0.9rem;
  color: #475569;
}

.trip-card .book-btn {
  margin-top: auto;
  width: 100%;
}

.empty {
  grid-column: 1 / -1;
  text-align: center;
  padding: 2rem;
  background-color: #ffffff;
  border-radius: 8px;
  color: #64748b;
}
```[span_66](start_span)[span_66](end_span)[span_67](start_span)[span_67](end_span)[span_68](start_span)[span_68](end_span)

#### `web/js/api.js`
```javascript
const API_BASE = "http://127.0.0.1:8000";

function fetchTrips(params) {
  const queryParts = [];
  if (params.origin) {
    queryParts.push("origin=" + encodeURIComponent(params.origin));
  }
  if (params.destination) {
    queryParts.push("destination=" + encodeURIComponent(params.destination));
  }
  if (params.max_fare) {
    queryParts.push("max_fare=" + encodeURIComponent(params.max_fare));
  }
  const url = queryParts.length > 0
    ? `${API_BASE}/trips?${queryParts.join("&")}`
    : `${API_BASE}/trips`;

  return fetch(url).then((res) => {
    if (!res.ok) {
      throw new Error(`HTTP ${res.status}`);
    }
    return res.json();
  });
}

function loginUser(email, password) {
  return fetch(`${API_BASE}/auth/login`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ email, password }),
  }).then((res) =>
    res.json().then((data) => ({
      ok: res.ok,
      status: res.status,
      data,
    }))
  );
}

function createBooking(tripId, seats, token) {
  return fetch(`${API_BASE}/bookings`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${token}`,
    },
    body: JSON.stringify({ trip_id: tripId, seats }),
  }).then((res) =>
    res.json().then((data) => ({
      ok: res.ok,
      status: res.status,
      data,
    }))
  );
}
```[span_69](start_span)[span_69](end_span)[span_70](start_span)[span_70](end_span)[span_71](start_span)[span_71](end_span)

#### `web/js/app.js`
```javascript
const loginForm = document.getElementById("login-form");
const emailInput = document.getElementById("email");
const passwordInput = document.getElementById("password");

const searchForm = document.getElementById("search-form");
const originInput = document.getElementById("origin");
const destinationInput = document.getElementById("destination");
const maxFareInput = document.getElementById("max-fare");

const messageEl = document.getElementById("message");
const tripListEl = document.getElementById("trip-list");

let lastSearchParams = { origin: "", destination: "", max_fare: "" };

function renderTrips(items) {
  tripListEl.innerHTML = "";
  if (!items || items.length === 0) {
    const emptyP = document.createElement("p");
    emptyP.className = "empty";
    emptyP.textContent = "No trips found";
    tripListEl.appendChild(emptyP);
    return;
  }

  items.forEach((trip) => {
    const card = document.createElement("article");
    card.className = "trip-card";

    const title = document.createElement("h3");
    title.textContent = `${trip.origin} to ${trip.destination}`;

    const opP = document.createElement("p");
    opP.textContent = `${trip.operator} - ${trip.bus_type}`;

    const depP = document.createElement("p");
    depP.textContent = trip.departure_at;

    const fareP = document.createElement("p");
    fareP.textContent = `INR ${trip.fare_inr}`;

    const seatsP = document.createElement("p");
    seatsP.textContent = `${trip.seats_left} seats left`;

    const bookBtn = document.createElement("button");
    bookBtn.className = "book-btn";
    bookBtn.type = "button";
    bookBtn.dataset.tripId = String(trip.id);
    bookBtn.textContent = "Book 1 Seat";

    card.appendChild(title);
    card.appendChild(opP);
    card.appendChild(depP);
    card.appendChild(fareP);
    card.appendChild(seatsP);
    card.appendChild(bookBtn);

    tripListEl.appendChild(card);
  });
}

function loadTrips(params, updateMessage) {
  fetchTrips(params)
    .then((data) => {
      renderTrips(data.items);
      if (updateMessage) {
        messageEl.textContent = `${data.total} trips found`;
      }
    })
    .catch(() => {
      messageEl.textContent = "Could not reach SeatDesk";
    });
}

searchForm.addEventListener("submit", (event) => {
  event.preventDefault();
  const origin = originInput.value.trim();
  const destination = destinationInput.value.trim();
  const maxFareRaw = maxFareInput.value.trim();

  if (maxFareRaw !== "" && !/^[1-9]\d*$/.test(maxFareRaw)) {
    messageEl.textContent = "Max fare must be a positive whole number";
    return;
  }

  lastSearchParams = { origin, destination, max_fare: maxFareRaw };
  loadTrips(lastSearchParams, true);
});

loginForm.addEventListener("submit", (event) => {
  event.preventDefault();
  const email = emailInput.value.trim();
  const password = passwordInput.value;

  loginUser(email, password)
    .then(({ ok, data }) => {
      if (ok && data.access_token) {
        localStorage.setItem("seatdesk_token", data.access_token);
        messageEl.textContent = `Logged in as ${email}`;
      } else {
        messageEl.textContent = typeof data.detail === "string" ? data.detail : "Login failed";
      }
    })
    .catch(() => {
      messageEl.textContent = "Could not reach SeatDesk";
    });
});

tripListEl.addEventListener("click", (event) => {
  if (!event.target.classList.contains("book-btn")) {
    return;
  }

  const token = localStorage.getItem("seatdesk_token");
  if (!token) {
    messageEl.textContent = "Please log in first";
    return;
  }

  const tripId = Number(event.target.dataset.tripId);
  createBooking(tripId, 1, token)
    .then(({ ok, data }) => {
      if (ok) {
        messageEl.textContent = `Seat held: booking #${data.id}, INR ${data.amount_inr}`;
        loadTrips(lastSearchParams, false);
      } else if (typeof data.detail === "string") {
        messageEl.textContent = data.detail;
      }
    })
    .catch(() => {
      messageEl.textContent = "Could not reach SeatDesk";
    });
});

document.addEventListener("DOMContentLoaded", () => {
  loadTrips(lastSearchParams, true);
});
```[span_72](start_span)[span_72](end_span)[span_73](start_span)[span_73](end_span)[span_74](start_span)[span_74](end_span)

---

### `README.md` Template (With Required 5 Sections in Order)

```markdown
# SeatDesk — Secured Seat-Booking Desk for Intercity Bus Travel

## Run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python load_seed.py
uvicorn main:app --port 8000

In a second terminal, serve the browser client on port 5500:

python -m http.server 5500 --directory web



OPEN http://localhost:5500 in your browser.

# CONFIGURATION
Environment Variable              Default                                          Description
DATABASE_URL                      sqlite:///./seatdesk.db                          Relational database connection URL
JWT_SECRET                        seatdesk-dev-secret-key-at-least-32-chars-long   HS256 signing secret (minimum 32 characters)
JWT_EXPIRE_MINUTES                60                                               Access token lifetime in minutes
LLM_MODE                          mock                                             mock for offline deterministic parsing or gemini for hosted Gemini API
GEMINI_API_KEY                    (blank)                                          Optional API key used only when LLM_MODE=gemini


# Switching to hosted PostgreSQL: Set DATABASE_URL=postgresql+psycopg://... in .env and run python load_seed.py. Because load_seed.py inserts explicit id values, it executes SELECT setval(pg_get_serial_sequence('<table>', 'id'), (SELECT COALESCE(MAX(id), 1) FROM <table>)); on all five tables after loading so subsequent API inserts do not trigger duplicate primary-key errors.
# Switching to hosted Gemini model: Install google-genai, set LLM_MODE=gemini and GEMINI_API_KEY=<your-key> in .env, and restart uvicorn.


# ENDPOINT TABLE
Method & Path                          Allowed Roles                       Success Status             Failure Statuses
GET /health                            Anyone                              200                        —
POST /auth/register                    Anyone                              201                        400, 422
POST /auth/login                       Anyone                              200                        401, 422
GET /auth/me                           Any signed-in user                  200                        401
GET /trips                             Anyone                              200                        422
GET /trips/{trip_id}                   Anyone                              200                        404
POST /bookings                         passenger                           201                        400, 401, 403, 404, 422
GET /bookings                          passenger (own), operator (all)     200                        401, 403
POST /bookings/{booking_id}/pay        passenger (owner)                   200                        400, 401, 403, 404
PATCH /bookings/{booking_id}/status    operator, conductor                 200                        400, 401, 403, 404, 422
POST /bookings/{booking_id}/cancel     passenger (owner)                   200                        400, 401, 403, 404
GET /operator/summary                  operator                            200                        401, 403
POST /operator/release-stale-holds     operator                            200                        401, 403
GET /routes/{route_id}/timetable       Anyone                              200                        404, 422
POST /ai/search                        Anyone                              200                        422, 502
GET /advisories/search                 Anyone                              200                        422


# ALGORITHMS

Function                                Time Complexity                              Measured Count (50 Trips)
merge_sorted(a, b, key)                 O(n + m)                                     —
second_highest_fare(fares)              O(n)                                         —
duplicate_bookings(bookings)            O(n \log k) (pass O(n), sort k duplicates)   —
pairs_for_budget_nested(fares, budget)  O(n^2)                                       1225 comparisons
pairs_for_budget_hashed(fares, budget)  O(n) average pass (+ output sort)            50 lookups


A Python dictionary uses a hash table to map keys directly to memory slots in O(1) average time, so checking whether a complement fare has already been seen takes constant time regardless of how many fares are in the list.
Verification Log
Part A — SQL Reports (R1–R5) and R3 Interpretation
(Paste the exact terminal outputs of R1–R5 here after running sql/reports.sql against seatdesk.db.)
R3 Interpretation:
An INNER JOIN between trips and bookings would return only the 46 trips that have at least one booking, excluding the 4 empty trips. Using COUNT(*) instead of COUNT(b.id) in R3 would report 1 for each of those 4 empty trips because the LEFT JOIN still produces one row padded with NULLs on the booking side, and COUNT(*) counts rows rather than non-null booking IDs.
Part B — Walkthrough (W01–W28), Tampered JWT & CORS Evidence
(Run python load_seed.py, start uvicorn, and paste the observed status codes and JSON outputs for W01–W28, a 401 response from a tampered JWT, and OPTIONS /bookings preflight responses for http://localhost:5500 and http://evil.test.)
Part C — Checkpoints (C1–C4)
(Paste your observed outputs for algo.py, GET /routes/1/timetable, POST /ai/search, cosine_similarity, and GET /advisories/search.)
Part D — Browser Client Checkpoints (F1–F10)
(Reset the database with python load_seed.py, open http://localhost:5500, run steps F1–F10 in order, and paste what you observed for each step.)


---

### Quick Verification & Commit Checklist

1. **Copy the three supplied files verbatim** from the LMS (`seed_data.py`, `mock_llm.py`, `advisories.py`) so no line endings or truncated strings differ from the grader's copies[span_89](start_span)[span_89](end_span)[span_90](start_span)[span_90](end_span).
2. **Test Part A:** Run `python load_seed.py` twice in a row and confirm it prints `loaded: users=20 routes=10 trips=50 bookings=110 ledger=102` both times[span_91](start_span)[span_91](end_span)[span_92](start_span)[span_92](end_span).
3. **Run & record all logs:** Run `W01–W28` on a freshly seeded DB, re-seed (`python load_seed.py`), then run `F1–F10` in the browser so booking `#111` matches the expected state[span_93](start_span)[span_93](end_span)[span_94](start_span)[span_94](end_span)[span_95](start_span)[span_95](end_span)[span_96](start_span)[span_96](end_span).
4. **Commit hygiene:** Make at least **10 small, meaningful commits** on `main` (each commit message $\ge 3$ words) and verify `git status` shows no `.env`, `*.db`, `seed.json`, or `notifications.log` tracked[span_97](start_span)[span_97](end_span)[span_98](start_span)[span_98](end_span)[span_99](start_span)[span_99](end_span).


