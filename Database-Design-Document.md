# PeakNote Database Design Document

## Overview
This document provides a comprehensive database design specification for the PeakNote application, which manages Microsoft Teams meeting events, attendees, transcripts, and user subscriptions.

## Database Schema

### 1. Users Table
**Table Name:** `users`  
**Entity:** `TeamsUser`

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| `oid` | VARCHAR | PRIMARY KEY | Object ID (unique identifier for Teams user) |
| `email` | VARCHAR | NOT NULL, UNIQUE | User's email address |

**Purpose:** Stores Microsoft Teams user information for authentication and user management.

**Sample Data:**
```sql
INSERT INTO users (oid, email) VALUES 
('12345678-1234-1234-1234-123456789012', 'john.doe@company.com'),
('87654321-4321-4321-4321-210987654321', 'jane.smith@company.com');
```

---

### 2. Meeting Event Table
**Table Name:** `meeting_event`  
**Entity:** `MeetingEvent`

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| `event_id` | VARCHAR | PRIMARY KEY | Unique event identifier from Microsoft Graph |
| `series_master_id` | VARCHAR | NULL | Series master ID for recurring meetings |
| `user_id` | VARCHAR | NULL | User ID who created the meeting |
| `subject` | VARCHAR | NULL | Meeting subject/title |
| `start_time` | TIMESTAMP | NULL | Meeting start time |
| `end_time` | TIMESTAMP | NULL | Meeting end time |
| `join_url` | VARCHAR | NULL | Meeting join URL |
| `meeting_id` | VARCHAR | NULL | Microsoft Teams meeting ID |
| `last_notified_at` | TIMESTAMP | NULL | Last notification timestamp |
| `transcript_status` | VARCHAR | DEFAULT 'none' | Transcript subscription status |

**Purpose:** Central table storing meeting event information from Microsoft Teams.

**Transcript Status Values:**
- `none` - No transcript subscription
- `subscribed` - Transcript subscription active
- `processing` - Transcript being processed
- `completed` - Transcript processing completed

**Sample Data:**
```sql
INSERT INTO meeting_event (event_id, subject, start_time, end_time, join_url, transcript_status) VALUES 
('event-123', 'Weekly Team Meeting', '2024-01-15 10:00:00', '2024-01-15 11:00:00', 'https://teams.microsoft.com/l/meetup-join/...', 'subscribed');
```

---

### 3. Meeting Attendee Table
**Table Name:** `meeting_attendee`  
**Entity:** `MeetingAttendee`

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| `id` | UUID | PRIMARY KEY, AUTO GENERATED | Unique identifier |
| `meeting_event_event_id` | VARCHAR | FOREIGN KEY | Reference to meeting_event.event_id |
| `display_name` | VARCHAR | NULL | Attendee's display name |
| `user_email` | VARCHAR | NULL | Attendee's email address |

**Foreign Key Relationships:**
- `meeting_event_event_id` → `meeting_event.event_id`

**Purpose:** Stores attendee information for each meeting event.

**Sample Data:**
```sql
INSERT INTO meeting_attendee (id, meeting_event_event_id, display_name, user_email) VALUES 
(gen_random_uuid(), 'event-123', 'John Doe', 'john.doe@company.com'),
(gen_random_uuid(), 'event-123', 'Jane Smith', 'jane.smith@company.com');
```

---

### 4. Meeting Transcript Table
**Table Name:** `meeting_transcript`  
**Entity:** `MeetingTranscript`

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| `id` | UUID | PRIMARY KEY, AUTO GENERATED | Unique identifier |
| `meeting_event_event_id` | VARCHAR | FOREIGN KEY | Reference to meeting_event.event_id |
| `content_text` | TEXT | NULL | Transcript content (Lob type) |
| `download_url` | VARCHAR | NULL | URL to download transcript |
| `created_at` | TIMESTAMP | NULL | Creation timestamp |

**Foreign Key Relationships:**
- `meeting_event_event_id` → `meeting_event.event_id`

**Purpose:** Stores meeting transcript content and metadata.

**Sample Data:**
```sql
INSERT INTO meeting_transcript (id, meeting_event_event_id, content_text, created_at) VALUES 
(gen_random_uuid(), 'event-123', 'Meeting started at 10:00 AM. John: Hello everyone...', '2024-01-15 11:30:00');
```

---

### 5. Meeting URL Access Table
**Table Name:** `meeting_url_access`  
**Entity:** `MeetingUrlAccess`

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| `id` | UUID | PRIMARY KEY, AUTO GENERATED | Unique identifier |
| `owner_oid` | VARCHAR | FOREIGN KEY, NOT NULL | Reference to users.oid (owner) |
| `shared_with_oid` | VARCHAR | FOREIGN KEY, NOT NULL | Reference to users.oid (shared with) |
| `join_url` | VARCHAR | NOT NULL | Meeting join URL |
| `created_at` | TIMESTAMP | NULL | Access creation timestamp |

**Foreign Key Relationships:**
- `owner_oid` → `users.oid`
- `shared_with_oid` → `users.oid`

**Purpose:** Manages meeting URL sharing permissions between users.

**Sample Data:**
```sql
INSERT INTO meeting_url_access (id, owner_oid, shared_with_oid, join_url, created_at) VALUES 
(gen_random_uuid(), '12345678-1234-1234-1234-123456789012', '87654321-4321-4321-4321-210987654321', 'https://teams.microsoft.com/l/meetup-join/...', '2024-01-15 09:00:00');
```

---

### 6. Graph Subscription Table
**Table Name:** `graph_subscription`  
**Entity:** `GraphUserSubscription`

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| `id` | VARCHAR | PRIMARY KEY | Subscription ID from Microsoft Graph |
| `expiration_date_time` | TIMESTAMP WITH TIME ZONE | NULL | Subscription expiration date/time |

**Purpose:** Tracks Microsoft Graph API subscriptions for webhook notifications.

**Sample Data:**
```sql
INSERT INTO graph_subscription (id, expiration_date_time) VALUES 
('sub-123456', '2024-02-15 10:00:00+00:00');
```

---

## Entity Relationships

### Relationship Diagram
```
users (TeamsUser)
├── 1:N meeting_url_access (owner)
└── 1:N meeting_url_access (shared_with)

meeting_event (MeetingEvent)
├── 1:N meeting_attendee (MeetingAttendee)
└── 1:N meeting_transcript (MeetingTranscript)

graph_subscription (GraphUserSubscription)
└── Independent table
```

### Detailed Relationships

1. **Users → Meeting URL Access (Owner)**
   - One user can own multiple meeting URL access records
   - Foreign key: `meeting_url_access.owner_oid` → `users.oid`

2. **Users → Meeting URL Access (Shared With)**
   - One user can be shared with multiple meeting URL access records
   - Foreign key: `meeting_url_access.shared_with_oid` → `users.oid`

3. **Meeting Event → Meeting Attendees**
   - One meeting event can have multiple attendees
   - Foreign key: `meeting_attendee.meeting_event_event_id` → `meeting_event.event_id`

4. **Meeting Event → Meeting Transcripts**
   - One meeting event can have multiple transcripts (versions)
   - Foreign key: `meeting_transcript.meeting_event_event_id` → `meeting_event.event_id`

---

## Indexes and Performance

### Recommended Indexes

```sql
-- Meeting Event indexes
CREATE INDEX idx_meeting_event_user_id ON meeting_event(user_id);
CREATE INDEX idx_meeting_event_meeting_id ON meeting_event(meeting_id);
CREATE INDEX idx_meeting_event_join_url ON meeting_event(join_url);
CREATE INDEX idx_meeting_event_transcript_status ON meeting_event(transcript_status);
CREATE INDEX idx_meeting_event_start_time ON meeting_event(start_time);

-- Meeting Attendee indexes
CREATE INDEX idx_meeting_attendee_event_id ON meeting_attendee(meeting_event_event_id);
CREATE INDEX idx_meeting_attendee_email ON meeting_attendee(user_email);

-- Meeting Transcript indexes
CREATE INDEX idx_meeting_transcript_event_id ON meeting_transcript(meeting_event_event_id);
CREATE INDEX idx_meeting_transcript_created_at ON meeting_transcript(created_at);

-- Meeting URL Access indexes
CREATE INDEX idx_meeting_url_access_owner ON meeting_url_access(owner_oid);
CREATE INDEX idx_meeting_url_access_shared_with ON meeting_url_access(shared_with_oid);
CREATE INDEX idx_meeting_url_access_join_url ON meeting_url_access(join_url);

-- Users indexes
CREATE INDEX idx_users_email ON users(email);
```

---

## Data Types and Constraints

### UUID Generation
- Primary keys for `meeting_attendee`, `meeting_transcript`, and `meeting_url_access` use UUID with auto-generation
- Ensures globally unique identifiers across distributed systems

### Timestamp Handling
- `start_time`, `end_time`, `last_notified_at`, `created_at` use `TIMESTAMP` type
- `expiration_date_time` uses `TIMESTAMP WITH TIME ZONE` for timezone awareness

### Text Storage
- `content_text` uses `TEXT` type (Lob) for large transcript content
- Other string fields use `VARCHAR` with appropriate lengths

---

## Business Rules

### Meeting Event Management
1. Each meeting event must have a unique `event_id`
2. `transcript_status` defaults to 'none' for new events
3. `start_time` and `end_time` should be in chronological order

### Attendee Management
1. Each attendee record must be associated with a valid meeting event
2. Attendee email addresses should be unique within a meeting (business rule)

### Transcript Management
1. Multiple transcript versions can exist for a single meeting event
2. Transcript content is stored as large text objects
3. Transcripts are created after meeting completion

### URL Access Control
1. Meeting URL access requires both owner and shared_with users to exist
2. Access records are created when meetings are shared
3. Join URLs should be unique and valid Microsoft Teams URLs

### Subscription Management
1. Graph subscriptions have expiration dates that must be monitored
2. Subscription IDs must be unique across the system

---

## Data Integrity Constraints

### Foreign Key Constraints
```sql
ALTER TABLE meeting_attendee 
ADD CONSTRAINT fk_meeting_attendee_event 
FOREIGN KEY (meeting_event_event_id) REFERENCES meeting_event(event_id);

ALTER TABLE meeting_transcript 
ADD CONSTRAINT fk_meeting_transcript_event 
FOREIGN KEY (meeting_event_event_id) REFERENCES meeting_event(event_id);

ALTER TABLE meeting_url_access 
ADD CONSTRAINT fk_meeting_url_access_owner 
FOREIGN KEY (owner_oid) REFERENCES users(oid);

ALTER TABLE meeting_url_access 
ADD CONSTRAINT fk_meeting_url_access_shared_with 
FOREIGN KEY (shared_with_oid) REFERENCES users(oid);
```

### Check Constraints
```sql
ALTER TABLE meeting_event 
ADD CONSTRAINT chk_transcript_status 
CHECK (transcript_status IN ('none', 'subscribed', 'processing', 'completed'));

ALTER TABLE meeting_event 
ADD CONSTRAINT chk_time_order 
CHECK (start_time <= end_time);
```

---

## Security Considerations

### Data Protection
1. User emails and meeting URLs contain sensitive information
2. Transcript content may contain confidential meeting discussions
3. Access control is managed through the `meeting_url_access` table

### Audit Trail
1. `created_at` timestamps provide audit trail for data creation
2. `last_notified_at` tracks notification history
3. Multiple transcript versions preserve content history

---

## Scalability Considerations

### Partitioning Strategy
- Consider partitioning `meeting_event` by date range for large datasets
- `meeting_transcript` table may require partitioning for content storage

### Caching Strategy
- Implement Redis caching for frequently accessed meeting data
- Cache transcript content to reduce database load

### Archival Strategy
- Implement data archival for old meeting events and transcripts
- Maintain referential integrity during archival processes

---

## Version Information

- **Database Version:** 1.0
- **Last Updated:** Current
- **Framework:** Spring Boot with JPA/Hibernate
- **Database:** PostgreSQL (recommended) 