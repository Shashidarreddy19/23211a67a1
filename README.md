# Campus Evaluation Notification System

A notification app for campus evaluation with a React frontend and an Express backend. The backend proxies notification data from an evaluation server and exposes a paginated, filtered API. The frontend displays notifications with filtering, pagination, and simple read/unread styling.

## Repository Structure

- `notification-app-be/` — Backend service
- `notification-app-fe/` — Frontend application
- `logging-middleware/` — Example request logging middleware
- `notification-system-design.md` — Design notes

---

## Backend (`notification-app-be`)

### What it does

- Serves `/notifications` by fetching notifications from the evaluation API
- Normalizes and sorts notifications by priority
- Supports:
  - `page`
  - `limit`
  - `notification_type`

### Requirements

- Node.js
- npm

### Install

```bash
cd notification-app-be
npm install
