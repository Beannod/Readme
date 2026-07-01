# Property Posting & Request Workflow Enhancements

## Summary
This document describes two major enhancements to the property management system:
1. **Historical Property Posting** - Each post/unpost action creates a new record
2. **Property Request Workflow** - Multi-step progression before lease invitations

---

## Feature 1: Historical Property Posting

### What Changed
Previously, posting/unposting a property would UPDATE the same record in `property_explore_posts`. Now, each action creates a NEW record with a unique ID, providing full audit trail.

### Database Changes

**Table: `property_explore_posts`**
- ✓ Removed `UNIQUE` constraint on `property_id` (allows multiple records per property)
- ✓ Added index `IX_property_explore_posts_property_active` for efficient querying

**Stored Procedures Updated:**

1. **`sp_SetOwnerPropertyExplorePost`**
   - Now ALWAYS inserts a new record (never updates)
   - Each post/unpost gets its own unique `id`
   - Returns the newly created record

2. **`sp_GetOwnerPropertyExplorePosts`**
   - Uses `ROW_NUMBER()` to get latest record per property
   - Shows most recent posting status for each property

3. **`sp_GetPublicPostedProperties`**
   - Filters to show only currently active posts (latest record with `is_active = 1`)

### API Endpoints (No Changes)
- `POST /api/properties/{id}/explore-post` - Post property (creates new record)
- `DELETE /api/properties/{id}/explore-post` - Unpost property (creates new inactive record)
- `GET /api/properties/explore-posts` - Get owner's posted properties (latest status)

### Example Usage
```
Property ID 123:
1. Owner posts → Record 1 created: id=1, property_id=123, is_active=1
2. Owner unposts → Record 2 created: id=2, property_id=123, is_active=0
3. Owner posts again → Record 3 created: id=3, property_id=123, is_active=1

All 3 records exist in the database for audit trail.
Frontend shows: Property 123 is currently POSTED (most recent record)
Explore page shows: Property 123 (is_active=1 from latest record)
```

---

## Feature 2: Property Request Workflow

### What Changed
Property requests now follow a structured workflow with defined steps. Lease invitations can only be created after reaching the "lease_ready" step.

### Database Changes

**Table: `property_requests` - New Columns Added:**
- `workflow_step` NVARCHAR(50) - Current workflow stage
- `contact_shared_at` DATETIME2 - Timestamp when contact shared
- `visit_requested_at` DATETIME2 - Timestamp when visit requested
- `viewing_scheduled_at` DATETIME2 - Timestamp when viewing scheduled
- `visited_at` DATETIME2 - Timestamp when property visited
- `lease_discussion_at` DATETIME2 - Timestamp when lease discussion started
- `lease_ready_at` DATETIME2 - Timestamp when marked lease-ready

**Workflow Steps (in order):**
1. `contact_request` - Initial request from renter (default for new requests)
2. `contact_shared` - Owner shared contact information with renter
3. `visit_request` - Renter requested to visit the property
4. `viewing_scheduled` - Property viewing scheduled with date/time
5. `visited` - Property viewing completed
6. `lease_discussion` - Owner and renter discussing lease terms
7. `lease_ready` - All steps complete, ready for lease invitation
8. `lease_invited` - Lease invitation has been sent
9. `rejected` - Request rejected at any step

**New Stored Procedures:**

1. **`sp_UpdatePropertyRequestWorkflow`**
   ```sql
   EXEC sp_UpdatePropertyRequestWorkflow 
       @RequestId = 123,
       @NewWorkflowStep = 'contact_shared',
       @PerformedByUserId = 456,
       @PerformedByEmail = 'owner@example.com',
       @Notes = 'Shared phone number and email'
   ```
   - Updates workflow step
   - Sets corresponding timestamp
   - Logs change in audit log
   - Returns updated request record

2. **`sp_CanCreateLeaseInvitation`**
   ```sql
   EXEC sp_CanCreateLeaseInvitation @RequestId = 123
   ```
   - Returns: `can_create` (bit), `reason` (string), `workflow_step` (string)
   - Only returns `can_create = 1` when `workflow_step IN ('lease_ready', 'lease_invited')`
   - Checks if invitation already exists
   - Checks if request is rejected

3. **`sp_GetPropertyRequestWorkflowHistory`**
   ```sql
   EXEC sp_GetPropertyRequestWorkflowHistory @RequestId = 123
   ```
   - Returns all workflow changes from audit log
   - Shows: `old_step`, `new_step`, `detail`, `performed_by_email`, `created_at`

### New API Endpoints

**Base path:** `/api/property-requests`

1. **`PATCH /{request_id}/workflow`**
   - Update workflow step for a request
   - Body: `{ "new_step": "contact_shared", "notes": "Optional notes" }`
   - Validates step is one of the allowed values
   - Logs change with user info
   - Returns updated request

2. **`GET /{request_id}/workflow/can-create-lease`**
   - Check if lease invitation can be created
   - Returns validation result: `{ "can_create": true/false, "reason": "...", "workflow_step": "..." }`

3. **`GET /{request_id}/workflow/history`**
   - Get complete workflow history
   - Returns: `{ "request_id": 123, "history": [ ... ] }`

### Example Workflow

```
Renter submits property request
  → workflow_step = 'contact_request'
  ↓
Owner reviews and shares contact:
  PATCH /api/property-requests/123/workflow { "new_step": "contact_shared" }
  → workflow_step = 'contact_shared', contact_shared_at = now
  ↓
Renter requests visit:
  PATCH /api/property-requests/123/workflow { "new_step": "visit_request" }
  → workflow_step = 'visit_request', visit_requested_at = now
  ↓
Owner schedules viewing:
  PATCH /api/property-requests/123/workflow { "new_step": "viewing_scheduled" }
  → workflow_step = 'viewing_scheduled', viewing_scheduled_at = now
  ↓
Property visit completed:
  PATCH /api/property-requests/123/workflow { "new_step": "visited" }
  → workflow_step = 'visited', visited_at = now
  ↓
Lease terms discussion:
  PATCH /api/property-requests/123/workflow { "new_step": "lease_discussion" }
  → workflow_step = 'lease_discussion', lease_discussion_at = now
  ↓
Ready to create lease:
  PATCH /api/property-requests/123/workflow { "new_step": "lease_ready" }
  → workflow_step = 'lease_ready', lease_ready_at = now
  ↓
Check if can create lease:
  GET /api/property-requests/123/workflow/can-create-lease
  → { "can_create": true, "reason": "Request is ready for lease invitation" }
  ↓
Create lease invitation (existing endpoint):
  POST /api/notifications/property-requests/123/create-lease-invitation
  → workflow_step automatically set to 'lease_invited'
```

### Integration Notes

**For Frontend Developers:**
- Add workflow step selector in property requests UI
- Show progress indicator (1/9 steps, etc.)
- Disable "Create Lease Invitation" button until `can_create = true`
- Display workflow history timeline
- Show timestamps for each completed step

**For Backend Developers:**
- Existing request creation works unchanged (defaults to `contact_request`)
- Existing `create-lease-invitation` endpoint should check workflow step
- Consider adding validation to reject creating lease if `workflow_step ≠ 'lease_ready'`

---

## Migration Status

Both features have been successfully deployed: ✓ Database schema updated
✓ Stored procedures created/updated
✓ API endpoints implemented and tested
✓ Backend server restarted with new routes

### Remaining Work

**Frontend Implementation Needed:**
- [ ] Update property posting UI to show posting history (optional)
- [ ] Add workflow step selector in property requests page
- [ ] Show workflow progress indicator
- [ ] Add workflow history timeline view
- [ ] Integrate `can-create-lease` check before showing "Send Lease Invitation" button
- [ ] Add workflow step descriptions/tooltips for users

---

## Testing

### Test Property Posting History
```bash
# Login as owner
POST /api/login { "email": "owner", "password": "owner" }

# Post a property
POST /api/properties/1/explore-post

# Unpost it
DELETE /api/properties/1/explore-post

# Post again (creates 3rd record)
POST /api/properties/1/explore-post

# Check all records exist in database
SELECT * FROM property_explore_posts WHERE property_id = 1
# Should see 3 records with different IDs
```

### Test Request Workflow
```bash
# Get a property request ID (creates with workflow_step = 'contact_request')

# Progress through workflow
PATCH /api/property-requests/{id}/workflow
{ "new_step": "contact_shared", "notes": "Shared phone" }

PATCH /api/property-requests/{id}/workflow
{ "new_step": "visit_request" }

PATCH /api/property-requests/{id}/workflow
{ "new_step": "viewing_scheduled", "notes": "Wednesday 2pm" }

PATCH /api/property-requests/{id}/workflow
{ "new_step": "visited" }

PATCH /api/property-requests/{id}/workflow
{ "new_step": "lease_ready" }

# Check if can create lease (should return true now)
GET /api/property-requests/{id}/workflow/can-create-lease

# View history
GET /api/property-requests/{id}/workflow/history
```

---

## Database Backup Recommendation

Before deploying to production:
1. Backup current `property_explore_posts` table
2. Backup current `property_requests` table
3. Test migration on staging environment
4. Verify existing data migrated correctly (old requests set to appropriate workflow step)

---

## Support

For questions or issues:
- Backend: Check [backend/app/routers/property_request_workflow.py](file://d:/Re-Own/backend/app/routers/property_request_workflow.py)
- Database: Check [backend/database/property_posting_workflow_updates.sql](file://d:/Re-Own/backend/database/property_posting_workflow_updates.sql)
- Database: Check [backend/database/property_request_workflow.sql](file://d:/Re-Own/backend/database/property_request_workflow.sql)
