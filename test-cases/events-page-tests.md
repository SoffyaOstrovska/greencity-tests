# Test Cases for GreenCity Events Page

## Test Case 1: Viewing Events List

### Preconditions
- User is on the events page: https://www.greencity.cx.ua/#/greenCity/events
- Browser is loaded

### Test Steps

| Step | Action | Data | Expected Result |
|------|--------|------|-----------------|
| 1 | Open the events page in browser | URL: https://www.greencity.cx.ua/#/greenCity/events | Page loads, events list is displayed |
| 2 | Scroll through the events | None | Events are shown with title, date, location, type, status |
| 3 | Check if filters are visible | None | Filter options: Event time, Location, Status, Type, Date range, Reset all |

## Test Case 2: Filtering Events

### Preconditions
- User is on the events page

### Test Steps

| Step | Action | Data | Expected Result |
|------|--------|------|-----------------|
| 1 | Select a type filter | Type: ECONOMIC | Only economic events are displayed |
| 2 | Apply date range | Date range: from today to next month | Events within the date range are shown |
| 3 | Click Reset all | None | All filters are cleared, all events shown |

## Test Case 3: Joining an Event

### Preconditions
- User is logged in to the system
- An open event is available

### Test Steps

| Step | Action | Data | Expected Result |
|------|--------|------|-----------------|
| 1 | Click on "Join event" button for an open event | None | User is registered for the event, confirmation shown |
| 2 | Check user's profile or events | None | The event appears in user's joined events |