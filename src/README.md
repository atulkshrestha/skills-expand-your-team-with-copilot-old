# Mergington High School Activities

A super simple website application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Sign up for activities
- Filter activities by difficulty

Activities may have an optional `difficulty` field: `Beginner`, `Intermediate`,
or `Advanced`. Leave it out for activities suitable for all levels. The
difficulty filter starts at "Any level" to show every activity; "All levels"
shows only activities without a specified difficulty. Activity records are
stored in MongoDB, and sample records are defined in `backend/database.py`.

## Development Guide

For detailed setup and development instructions, please refer to our [Development Guide](../docs/how-to-develop.md).
