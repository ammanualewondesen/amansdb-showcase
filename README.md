# AmanSDB — Infrastructure Monitoring Dashboard

A Python-based infrastructure management and monitoring
application developed as part of a Virginia Tech
software engineering project and extended with live
monitoring capabilities.

## Overview

AmanSDB provides a centralized interface for organizing
servers, managing applications, analyzing infrastructure
statistics and collecting system metrics.

## Engineering Features

- Server and application inventory management.
- Persistent SQLite database.
- Infrastructure analytics and visualization.
- Login and logout functionality.
- SSH connection configuration and validation.
- Windows, WSL and Docker monitoring components.
- Automated system metrics collection.
- Monitoring API and dashboard.
- Responsive web interface.
- Containerized application deployment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend and metrics collection |
| Flask | Web application and API |
| SQLite | Persistent storage |
| Chart.js | Infrastructure visualization |
| HTML/CSS | User interface |
| SSH | Remote infrastructure connectivity |
| Docker | Application deployment |
| Git | Development and version control |

## Application Architecture

    Browser
       |
    Flask Web Application
       |
       +-- Authentication
       +-- Server Management
       +-- Application Management
       +-- Infrastructure Analytics
       +-- Monitoring API
       |
    SQLite Database
       |
    Metrics Collection Components
       |
       +-- Windows
       +-- Linux / WSL
       +-- Docker

## Development Milestones

### Initial Application

Server registration, application management,
persistent storage and manual status tracking.

### Infrastructure Analytics

Dashboard statistics, health indicators and
interactive infrastructure visualizations.

### Live Monitoring Extension

Authentication, remote connection configuration,
system metrics collection and monitoring interfaces.

## Testing

Seven automated tests passed on October 30, 2026,
covering the earlier application and analytics milestone.

The latest monitoring extension requires additional
end-to-end qualification.

## Academic Context

Originally developed for Virginia Tech CS 2104.

AI-assisted development was used and disclosed
in the original project documentation.

## Source Code

Source code and private infrastructure configuration
are not included in this public showcase.

## Project Status

Experimental infrastructure management application.
Not represented as a production-qualified monitoring
or security platform.
