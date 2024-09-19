# Database Documentation

This document provides an overview of the databases used in our various services.

## User Service Database

### Table: Users - Implements UserDetails

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary Key, Auto-increment |
| username | VARCHAR(50) | Unique username |
| email | VARCHAR(100) | User's email address |
| password_hash | VARCHAR(256) | Hashed password |
| created_at | TIMESTAMP | Account creation time |
| updated_at | TIMESTAMP | Last update time |

### Table: UserProfiles

| Column | Type | Description |
|--------|------|-------------|
| user_id | INT | Foreign Key to Users.id |
| first_name | VARCHAR(100) | User's first name |
| last_name | VARCHAR(100) | User's last name |
| bio | TEXT | User's biography |
| avatar_url | VARCHAR(255) | URL to user's avatar image |

## Message Service Database

### Table: Messages

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary Key, Auto-increment |
| sender_id | INT | Foreign Key to Users.id |
| channel_id | INT | Foreign Key to Channels.id |
| content | TEXT | Message content |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Last update time |

### Table: Attachments

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary Key, Auto-increment |
| message_id | INT | Foreign Key to Messages.id |
| file_url | VARCHAR(255) | URL to attached file |
| file_type | VARCHAR(50) | Type of attached file |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Last update time |

## Workspace/Channel Service Database

### Table: Workspaces

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary Key, Auto-increment |
| name | VARCHAR(100) | Workspace name |
| owner_id | INT | Foreign Key to Users.id |
| created_at | TIMESTAMP | Workspace creation time |
| updated_at | TIMESTAMP | Last update time |

### Table: Channels

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary Key, Auto-increment |
| workspace_id | INT | Foreign Key to Workspaces.id |
| name | VARCHAR(100) | Channel name |
| description | TEXT | Channel description |
| created_at | TIMESTAMP | Channel creation time |
| updated_at | TIMESTAMP | Last update time |

### Table: WorkspaceMembers

| Column | Type | Description |
|--------|------|-------------|
| workspace_id | INT | Foreign Key to Workspaces.id |
| user_id | INT | Foreign Key to Users.id |
| role | VARCHAR(50) | User role (e.g., 'admin', 'member') |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Last update time |
