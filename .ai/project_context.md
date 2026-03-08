Project: WorkTrack Personal Work Tracker

Backend Framework:
NestJS

Database:
Supabase PostgreSQL

Main Table:
work_logs

Fields:
title
app
status
tag
duration
log_date

Purpose:
Track daily work logs of developers and generate reports.

Backend APIs:

POST /logs
GET /logs
GET /logs/month
DELETE /logs/:id

Architecture Rules:

- Keep database simple (single table work_logs)
- Backend logic inside logs service
- Controller only handles request/response