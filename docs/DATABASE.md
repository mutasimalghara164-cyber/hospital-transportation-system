# 🗄️ Database Schema Documentation

## Firestore Database Structure

Hospital Transportation System uses Google Firestore as the primary database with the following collections:

---

## 📋 Collections Overview

### 1. **users** Collection
Stores all user accounts (Employees, Drivers, Admins)

```firestore
users/
├── {userId}/
│   ├── role: "employee" | "driver" | "admin"
│   ├── full_name: string
│   ├── employee_or_driver_number: string
│   ├── phone: string
│   ├── email: string
│   ├── password_hash: string
│   ├── status: "pending" | "active" | "suspended" | "rejected" | "banned"
│   ├── device_id: string
│   ├── avatar_url: string
│   ├── last_login: timestamp
│   ├── created_at: timestamp
│   ├── updated_at: timestamp
│   ├── banned_reason: string (optional)
│   └── banned_devices: [string]
```

**Employee-Specific Fields:**
```
├── department: string
├── job_title: string
├── employee_id: string (unique)
└── manager_id: string (optional)
```

**Driver-Specific Fields:**
```
├── driver_id: string (unique)
├── vehicle_number: string
├── license_number: string
├── license_expiry: date
├── experience_years: number
├── rating: number (0-5)
└── total_trips: number
```

---

### 2. **drivers** Collection
Detailed driver information and statistics

```firestore
drivers/
├── {driverId}/
│   ├── user_id: string (reference to users)
│   ├── driver_number: string
│   ├── full_name: string
│   ├── phone: string
│   ├── vehicle_id: string (reference to vehicles)
│   ├── vehicle_number: string
│   ├── vehicle_type: string
│   ├── total_seats: number
│   ├── license_number: string
│   ├── license_expiry: date
│   ├── license_front_url: string
│   ├── license_back_url: string
│   ├── experience_years: number
│   ├── status: "available" | "on_trip" | "off_duty"
│   ├── current_trip_id: string (reference to trips)
│   ├── rating: number (0-5)
│   ├── total_trips: number
│   ├── completed_trips: number
│   ├── cancelled_trips: number
│   ├── no_show_trips: number
│   ├── average_rating: number
│   ├── working_hours_start: string (HH:MM)
│   ├── working_hours_end: string (HH:MM)
│   ├── created_at: timestamp
│   └── updated_at: timestamp
```

---

### 3. **vehicles** Collection
Vehicle inventory and details

```firestore
vehicles/
├── {vehicleId}/
│   ├── vehicle_number: string (unique)
│   ├── vehicle_type: string ("Bus" | "Van" | "Minibus")
│   ├── registration_number: string
│   ├── registration_date: date
│   ├── total_seats: number
│   ├── wheelchair_seats: number
│   ├── fuel_type: string
│   ├── transmission: string ("Manual" | "Automatic")
│   ├── color: string
│   ├── year_manufactured: number
│   ├── status: "active" | "maintenance" | "retired"
│   ├── assigned_driver_id: string (reference to drivers)
│   ├── insurance_provider: string
│   ├── insurance_expiry: date
│   ├── last_maintenance_date: date
│   ├── next_maintenance_date: date
│   ├── maintenance_history: array
│   │   ├── date: date
│   │   ├── description: string
│   │   └── cost: number
│   ├── inspection_date: date
│   ├── gps_device_id: string
│   ├── created_at: timestamp
│   └── updated_at: timestamp
```

---

### 4. **trips** Collection
Trip schedules and information

```firestore
trips/
├── {tripId}/
│   ├── trip_name: string
│   ├── driver_id: string (reference to drivers)
│   ├── vehicle_id: string (reference to vehicles)
│   ├── route_name: string
│   ├── departure_time: string (HH:MM)
│   ├── arrival_time: string (HH:MM)
│   ├── trip_type: "morning" | "afternoon" | "evening"
│   ├── total_seats: number
│   ├── available_seats: number
│   ├── booked_seats: number
│   ├── pickup_points: array
│   │   ├── location_name: string
│   │   ├── latitude: number
│   │   ├── longitude: number
│   │   └── sequence: number
│   ├── drop_points: array
│   │   ├── location_name: string
│   │   ├── latitude: number
│   │   ├── longitude: number
│   │   └── sequence: number
│   ├── status: "scheduled" | "in_progress" | "completed" | "cancelled"
│   ├── scheduled_date: date
│   ├── start_time: timestamp (actual)
│   ├── end_time: timestamp (actual)
│   ├── distance_km: number
│   ├── duration_minutes: number
│   ├── recurring: boolean
│   ├── recurring_days: [string] ("Monday" | "Tuesday" | ... | "Sunday")
│   ├── created_at: timestamp
│   └── updated_at: timestamp
```

---

### 5. **reservations** Collection
Trip reservations and bookings

```firestore
reservations/
├── {reservationId}/
│   ├── employee_id: string (reference to users)
│   ├── employee_number: string
│   ├── employee_name: string
│   ├── employee_phone: string
│   ├── driver_id: string (reference to drivers)
│   ├── driver_name: string
│   ├── trip_id: string (reference to trips)
│   ├── vehicle_id: string (reference to vehicles)
│   ├── vehicle_number: string
│   ├── pickup_location_name: string
│   ├── pickup_latitude: number
│   ├── pickup_longitude: number
│   ├── drop_location_name: string (optional)
│   ├── drop_latitude: number (optional)
│   ├── drop_longitude: number (optional)
│   ├── reservation_date: date
│   ├── reservation_time: string (HH:MM)
│   ├── trip_type: "going" | "return"
│   ├── seat_number: string (optional)
│   ├── status: "pending" | "accepted" | "completed" | "cancelled" | "no_show"
│   ├── created_at: timestamp
│   ├── accepted_at: timestamp (optional)
│   ├── completed_at: timestamp (optional)
│   ├── cancelled_at: timestamp (optional)
│   ├── cancellation_reason: string (optional)
│   ├── notes: string (optional)
│   └── feedback: object (optional)
│       ├── driver_rating: number (1-5)
│       ├── vehicle_rating: number (1-5)
│       ├── comments: string
│       └── date: timestamp
```

---

### 6. **notifications** Collection
System notifications and messages

```firestore
notifications/
├── {notificationId}/
│   ├── user_id: string (reference to users)
│   ├── title: string
│   ├── message: string
│   ├── type: "reservation" | "trip" | "system" | "announcement"
│   ├── related_entity: object
│   │   ├── entity_type: string
│   │   └── entity_id: string
│   ├── action_url: string (optional)
│   ├── image_url: string (optional)
│   ├── priority: "low" | "normal" | "high"
│   ├── read: boolean
│   ├── read_at: timestamp (optional)
│   ├── sent_at: timestamp
│   ├── delivery_status: "pending" | "sent" | "failed"
│   └── created_at: timestamp
```

---

### 7. **locations** Collection
Predefined pickup/drop locations

```firestore
locations/
├── {locationId}/
│   ├── location_name: string
│   ├── location_name_ar: string
│   ├── latitude: number
│   ├── longitude: number
│   ├── address: string
│   ├── building: string (optional)
│   ├── floor: string (optional)
│   ├── is_active: boolean
│   ├── type: "pickup" | "drop" | "both"
│   ├── category: "hospital_gate" | "department" | "street" | "parking"
│   ├── created_at: timestamp
│   └── updated_at: timestamp
```

---

### 8. **schedules** Collection
Trip schedules and recurring patterns

```firestore
schedules/
├── {scheduleId}/
│   ├── schedule_name: string
│   ├── driver_id: string (reference to drivers)
│   ├── vehicle_id: string (reference to vehicles)
│   ├── trips: array
│   │   ├── trip_name: string
│   │   ├── departure_time: string (HH:MM)
│   │   ├── arrival_time: string (HH:MM)
│   │   ├── route: string
│   │   └── trip_type: string
│   ├── recurring_days: [string]
│   ├── start_date: date
│   ├── end_date: date (optional)
│   ├── status: "active" | "inactive" | "archived"
│   ├── created_by: string (admin_id)
│   ├── created_at: timestamp
│   └── updated_at: timestamp
```

---

### 9. **announcements** Collection
System-wide announcements

```firestore
announcements/
├── {announcementId}/
│   ├── title: string
│   ├── message: string
│   ├── author_id: string (reference to admin)
│   ├── target_roles: [string] (["employee", "driver", "admin"])
│   ├── target_users: [string] (optional - specific users)
│   ├── image_url: string (optional)
│   ├── priority: "low" | "normal" | "high"
│   ├── status: "draft" | "published" | "archived"
│   ├── published_at: timestamp (optional)
│   ├── expiry_date: date (optional)
│   ├── created_at: timestamp
│   └── updated_at: timestamp
```

---

### 10. **reports** Collection
Generated reports and analytics

```firestore
reports/
├── {reportId}/
│   ├── report_type: "daily" | "weekly" | "monthly"
│   ├── period_start: date
│   ├── period_end: date
│   ├── statistics: object
│   │   ├── total_trips: number
│   │   ├── completed_trips: number
│   │   ├── cancelled_trips: number
│   │   ├── total_passengers: number
│   │   ├── average_occupancy_rate: number
│   │   ├── vehicle_utilization_rate: number
│   │   ├── cancellation_rate: number
│   │   └── most_active_driver: object
│   ├── trip_details: array
│   │   ├── trip_id: string
│   │   ├── passengers: number
│   │   └── status: string
│   ├── generated_at: timestamp
│   ├── generated_by: string (admin_id)
│   └── created_at: timestamp
```

---

### 11. **audit_logs** Collection
System audit trail

```firestore
audit_logs/
├── {logId}/
│   ├── user_id: string (reference to users)
│   ├── action: string
│   ├── entity_type: string
│   ├── entity_id: string
│   ├── changes: object
│   │   ├── before: object
│   │   └── after: object
│   ├── ip_address: string
│   ├── device_id: string
│   ├── status: "success" | "failed"
│   ├── timestamp: timestamp
│   └── details: string (optional)
```

---

### 12. **settings** Collection
System configuration

```firestore
settings/
├── general/
│   ├── app_name: string
│   ├── hospital_name: string
│   ├── support_email: string
│   ├── support_phone: string
│   ├── timezone: string
│   ├── default_language: string ("ar")
│   ├── enable_notifications: boolean
│   ├── max_reservation_advance_days: number
│   ├── cancellation_deadline_hours: number
│   └── updated_at: timestamp
├── notification_settings/
│   ├── enable_email: boolean
│   ├── enable_sms: boolean
│   ├── enable_push: boolean
│   └── quiet_hours: object
│       ├── start: string (HH:MM)
│       └── end: string (HH:MM)
└── payment_settings/ (for future)
    ├── enable_payments: boolean
    └── payment_gateway: string
```

---

## 🔗 Relationships Diagram

```
users (1) ──→ (N) reservations (M) ──→ (1) trips
              │
              └──→ (1) drivers

drivers (1) ──→ (1) vehicles
              ├──→ (N) trips
              └──→ (N) schedules

vehicles (1) ──→ (N) trips

trips (1) ──→ (N) reservations
          ├──→ (N) pickup_points
          └──→ (N) drop_points

locations (1) ──→ (N) reservations
             └──→ (N) trips

notifications (N) ──→ (1) users
                    └──→ (1) reservations/trips

announcements (1) ──→ (N) users

schedules (1) ──→ (1) drivers
             ├──→ (1) vehicles
             └──→ (N) trips

audit_logs (N) ──→ (1) users
```

---

## 🔐 Firestore Security Rules

### Collections Access Control

**users** - Private, only own data accessible
```
allow read: if request.auth.uid == resource.data.user_id
allow write: if request.auth.uid == resource.data.user_id && !request.resource.data.role
```

**drivers** - Public read, admin write
```
allow read: if true
allow write: if hasRole("admin")
```

**reservations** - User-specific access
```
allow read: if request.auth.uid == resource.data.employee_id || hasRole("admin") || hasRole("driver")
allow write: if request.auth.uid == resource.data.employee_id || hasRole("admin")
```

**notifications** - Private
```
allow read: if request.auth.uid == resource.data.user_id
allow write: if hasRole("admin")
```

---

## 📊 Indexes Required

### Composite Indexes
- `drivers` (status, created_at)
- `reservations` (employee_id, reservation_date)
- `reservations` (trip_id, status)
- `trips` (driver_id, scheduled_date)
- `notifications` (user_id, created_at)
- `audit_logs` (user_id, timestamp)

---

## 🗃️ Data Backup Strategy

- **Automatic Backups:** Daily
- **Backup Location:** Google Cloud Storage
- **Retention:** 30 days
- **Manual Backups:** Before major updates

---

**Last Updated:** May 31, 2026
