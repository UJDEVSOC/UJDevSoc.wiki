# UJDevSoc Website

> User management and event management platform for the University of Johannesburg Developer Society

***

## Project Snapshot
**Team:** Technical Development Team

**Project Domain:** User management, event management

**Tech Stack:** React, Node.js, Express.js, PostgreSQL

***
## Introduction
The UJDevSoc platform is a new system established to better manage society members and event attendance and registration. The project is aimed at assisting future executives in decision making and completing administrative tasks more efficiently, while providing a dashboard with data driven analytics.

***

## Problem statement
The University of Johannesburg Developer Society currently has no unified platform for society members or managing events, relying on outdated methods such as manual google forms for user registration and external platforms for events handling.

***

## Proposed Solution
The proposed system is a user and event management system, which will allow society members to register and enable executives to manage users, create events and get insights into user activity for informed decision making. The system will allow members to register, view and manage their profiles, view upcoming events, sign up or RSVP for them, allow executives to create  and manage events and coding challenges, and have access toa web-based dashboard for analytics.

***

## Current system and procedures used

**User registration and management:** Currently done using a google form, no permanent user profile, no admin management

**Event Registration:** Currently done using a google form, or external event management sites.

**Insights or analytics:** None

***
## MVP Scope
**Included in MVP:**
* User and Profile Management Subsystem
* Web Dashboard (Executive Interface)
* Event Management Subsystem
* Newsletter Creation and Publication Subsystem

**Excluded from MVP (future work):**
* Daily Streak system
* Built in Coding Challenge Integration
* Leaderboard for coding challenges
* Achievement Badges

***
## Functional Requirements
- **User Registration and Login**
   - The system must allow society members and executives to create 
    accounts and log in.
   - The system must allow memeber profiles to be created and managed
   - The System must allow the user to log out
- **User Profile Management**
   - The system must support multiple roles (member, executive, administrator) 
   - The system must allow profile management for each member
   - The system must track each individual profile's activity data
   - The system must allow user accounts to be deleted.
- **Event Creation and Selection**
   - The system must allow members to choose events to attend, or favourite for later
   - The system must allow executives to create events
   - The system must allow executives to edit events
   - The system must allow executives to delete events
   - The system must allow executives to categorize events by event type
- **Executive/Admin Dashboard**
   - The system must allow executives to view member progress and engagement metrics
   - The system must allow executives to monitor membership counts, event capacity and attendance rates
- **Event library**
   - The system must have a central database of user created events
   - The system must allow members to view available events
   - The system must allow members to save events for future use
   - The system must allow executives to track attendance for events
- **Event Feedback System**
   - The system must allow members to provide feedback after events.

***
## Non-Functional Requirements
- **Performance**
  - The system should load events and profiles within 2–3 seconds.
  - The system should handle multiple users at the same time without lag.
- **Usability**
  - The interface must be simple and intuitive
  - The system should use visual cues over text where possible.
  - Navigation should require minimal technical knowledge.
- **Security**
  - The system must protect user data.
  - The system must implement secure authentication.
  - The system must comply with data privacy standards.
- **Scalability**
  - The system should support increasing numbers of members, events and interactive metrics.
- **Reliability**
  - The system should have 99.9% availability.
  - The system must ensure data consistency and no loss of progress.
- **Maintainability**
  - The system should be modular.
  - Code should be easy to update and extend.
- **Portability**
  - The system should run on at least 95% of android devices
  - The web application should run on all modern web browsers