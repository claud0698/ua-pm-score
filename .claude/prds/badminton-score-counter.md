---
name: badminton-score-counter
description: Simple web-based badminton score counter with session tracking using JSON storage
status: backlog
created: 2025-09-15T15:51:58Z
---

# PRD: badminton-score-counter

## Executive Summary

A simple web-based badminton score counter for 21-point games. Just click buttons to track scores during a match - no registration, no history, just pure scoring functionality.

## Problem Statement

**What problem are we solving?**
Need a simple digital scoreboard for badminton matches instead of using pen and paper.

**Why is this important now?**
- Manual scoring is error-prone
- Need something faster than writing on paper

## User Stories

### Primary User Personas

**Player**
- Anyone playing badminton
- Just wants to track score during match

### Detailed User Journeys

**As a Player:**
- I want to click buttons to add points
- I want to see who wins when game ends
- I want to reset for new game

### Pain Points Being Addressed
- Manual score tracking errors
- Need something digital and simple

## Requirements

### Functional Requirements

**Core Features:**
1. **Score Display**
   - Show current scores (Team A vs Team B)
   - Large, clear numbers

2. **Score Controls**
   - +1 buttons for each team
   - Reset button for new game

3. **Game End**
   - Show winner when someone reaches 21 (with 2-point lead)
   - Handle deuce (first to 30 if tied 29-29)

### Non-Functional Requirements

**Usability:**
- Works on mobile browsers
- Big buttons for easy clicking
- Clear score display

**Technical:**
- Just needs to work in web browser
- No database needed (no data persistence)

## Success Criteria

### Measurable Outcomes
1. **Basic Functionality:** Score counting works correctly
2. **Usability:** Can complete a full game without confusion
3. **Performance:** Buttons respond immediately when clicked

## Constraints & Assumptions

### Technical Limitations
- Python backend with JSON file storage only
- No database system
- Single server deployment

### Timeline Constraints
- MVP delivery target: 3-5 days
- Session management + scoring functionality

### Assumptions
- Users know badminton scoring rules
- Basic web browser sufficient
- JSON files adequate for data storage

## Out of Scope

### Explicitly NOT Building
- User accounts/login
- Dashboard/analytics (next PRD)
- Tournament bracket features
- Mobile app
- Advanced statistics
- Database system
- Multiple game formats
- Multi-session management

## Dependencies

### External Dependencies
- Web hosting with Python support
- File system write permissions

### Technical Dependencies
- Python web framework (Flask/FastAPI)
- HTML/CSS/JavaScript frontend
- JSON file handling
- No external database

## Implementation

### Phase 1: Session Setup (Days 1-2)
- Session creation form (date, venue)
- Player management (add/remove players)
- Partnership formation for doubles
- JSON file structure design

### Phase 2: Scoring & Recording (Days 3-4)
- Score display with player names
- +1 buttons and game logic
- Match completion and winner detection
- Save match results to JSON

### Phase 3: Session View (Day 5)
- Display current session info
- List completed matches in session
- Simple responsive CSS