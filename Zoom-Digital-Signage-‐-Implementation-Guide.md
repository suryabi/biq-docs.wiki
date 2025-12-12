# Zoom Digital Signage - Implementation Guide

## Overview

This document provides detailed implementation steps for integrating Zoom Digital Signage functionality into the BIQ-EIQ application. The implementation covers both backend (Java/Spring) and frontend (Angular) components, including master data management, scheduler integration, and admin portal UI.

---

## Table of Contents

1. [Data Flow Diagram](#data-flow-diagram)
2. [Architecture Overview](#architecture-overview)
3. [Backend Implementation](#backend-implementation)
4. [Frontend Implementation](#frontend-implementation)
5. [API Endpoints](#api-endpoints)

---

## Data Flow Diagram

The following diagram illustrates the complete data flow for Zoom Digital Signage implementation:

```mermaid
flowchart TD
    Start([User Action]) --> Upload[Upload/Select Content]
    Upload --> Schedule[Assign Scheduling Parameters<br/>Start Time, End Time, Priority]
    
    Schedule --> StoreSchedule[Store Content Schedule in DB]
    
    StoreSchedule --> TemplateCheck{Content Uses<br/>Template?}
    
    TemplateCheck -->|Yes| LoadTemplate[Load Template<br/>Resource Type/Resource/Zoom Room Master]
    TemplateCheck -->|No| StaticContent[Static Content Ready]
    
    LoadTemplate --> LoadData[Load Data from DB<br/>Using Spring Expressions]
    LoadData --> ProcessTemplate[Process Template with SpEL<br/>Generate Dynamic Content]
    ProcessTemplate --> CacheContent[Cache Prepared Content]
    
    StaticContent --> CacheContent
    
    CacheContent --> PrePublish[Content Ready Before<br/>Publish Scheduler]
    
    PrePublish --> SchedulerStart[Publish Scheduler Starts]
    
    SchedulerStart --> ForEachRoom[For Each Zoom Room]
    
    ForEachRoom --> CheckSchedules[Check Active Schedules<br/>Current Time within Start/End]
    
    CheckSchedules --> HasActive{Active<br/>Schedules?}
    
    HasActive -->|Yes| SortPriority[Sort by Priority<br/>Highest First]
    HasActive -->|No| CheckDefault[Check Default Content]
    
    SortPriority --> SelectTop[Select Top Priority Content]
    SelectTop --> GetContent[Get Pre-generated Content]
    
    CheckDefault --> CheckZoomMaster{Zoom Room Master<br/>Has Default?}
    
    CheckZoomMaster -->|Yes| UseZoomMaster[Use Zoom Room Master<br/>Default Content]
    CheckZoomMaster -->|No| CheckResource{Resource<br/>Has Default?}
    
    CheckResource -->|Yes| UseResource[Use Resource<br/>Default Content]
    CheckResource -->|No| UseResourceType[Use Resource Type<br/>Default Content]
    
    UseZoomMaster --> GetContent
    UseResource --> GetContent
    UseResourceType --> GetContent
    
    GetContent --> PublishZoom[Publish to Zoom API<br/>PUT /api/masters/zoomrooms/{id}/digital-signage]
    
    PublishZoom --> End([Content Published])
    
    style Start fill:#4a90e2,stroke:#2c5aa0,stroke-width:2px
    style End fill:#52c41a,stroke:#389e0d,stroke-width:2px
    style Upload fill:#fa8c16,stroke:#d46b08,stroke-width:2px
    style Schedule fill:#fa8c16,stroke:#d46b08,stroke-width:2px
    style LoadTemplate fill:#722ed1,stroke:#531dab,stroke-width:2px
    style ProcessTemplate fill:#722ed1,stroke:#531dab,stroke-width:2px
    style CacheContent fill:#13c2c2,stroke:#08979c,stroke-width:2px
    style SchedulerStart fill:#eb2f96,stroke:#c41d7f,stroke-width:2px
    style PublishZoom fill:#1890ff,stroke:#096dd9,stroke-width:2px
```

### Content Upload and Scheduling Flow

```mermaid
sequenceDiagram
    participant User
    participant AdminPortal
    participant Backend
    participant Database
    participant TemplateEngine
    participant ContentCache
    participant ZoomAPI

    rect rgb(74, 144, 226)
        User->>AdminPortal: Upload/Select Content
        User->>AdminPortal: Set Start Time, End Time, Priority
    end
    
    rect rgb(250, 140, 22)
        AdminPortal->>Backend: POST /api/zoom/content/upload
        Backend->>Database: Store Content Schedule
    end
    
    alt Content Uses Template
        rect rgb(114, 46, 209)
            Backend->>Database: Load Template (Resource Type/Resource/Zoom Room Master)
            Backend->>Database: Load Data using Spring Expressions
            Backend->>TemplateEngine: Process Template with SpEL
            TemplateEngine->>Backend: Generated Dynamic Content
        end
        rect rgb(19, 194, 194)
            Backend->>ContentCache: Cache Prepared Content
        end
    else Static Content
        rect rgb(19, 194, 194)
            Backend->>ContentCache: Cache Static Content
        end
    end
    
    Note over ContentCache: Content Ready Before Scheduler
    
    rect rgb(235, 47, 150)
        Backend->>Backend: Publish Scheduler Executes
        Backend->>Database: Get Active Schedules (Current Time within Start/End)
        Backend->>Backend: Sort by Priority (Highest First)
        Backend->>ContentCache: Get Pre-generated Content
    end
    
    alt No Active Schedules
        rect rgb(19, 194, 194)
            Backend->>Database: Get Default Content (Zoom Master → Resource → Resource Type)
            Backend->>ContentCache: Get Default Content
        end
    end
    
    rect rgb(24, 144, 255)
        Backend->>ZoomAPI: PUT /api/masters/zoomrooms/{id}/digital-signage
        ZoomAPI-->>Backend: Success Response
    end
```

### Default Content Resolution Flow

```mermaid
flowchart TD
    Start([Content Resolution Request]) --> CheckSchedule{Active<br/>Schedule<br/>Exists?}
    
    CheckSchedule -->|Yes| GetSchedule[Get Active Schedules]
    GetSchedule --> SortPriority[Sort by Priority<br/>Highest First]
    SortPriority --> SelectContent[Select Top Priority Content]
    SelectContent --> Publish[Publish to Zoom]
    
    CheckSchedule -->|No| CheckZoomMaster{Zoom Room Master<br/>Has Default<br/>Content?}
    
    CheckZoomMaster -->|Yes| UseZoomMaster[Use Zoom Room Master<br/>Default Content]
    UseZoomMaster --> Publish
    
    CheckZoomMaster -->|No| CheckResource{Resource<br/>Has Default<br/>Content?}
    
    CheckResource -->|Yes| UseResource[Use Resource<br/>Default Content]
    UseResource --> Publish
    
    CheckResource -->|No| UseResourceType[Use Resource Type<br/>Default Content]
    UseResourceType --> Publish
    
    Publish --> End([Content Published to Zoom])
    
    style Start fill:#4a90e2,stroke:#2c5aa0,stroke-width:2px
    style End fill:#52c41a,stroke:#389e0d,stroke-width:2px
    style CheckSchedule fill:#fa8c16,stroke:#d46b08,stroke-width:2px
    style CheckZoomMaster fill:#722ed1,stroke:#531dab,stroke-width:2px
    style CheckResource fill:#722ed1,stroke:#531dab,stroke-width:2px
    style UseResourceType fill:#13c2c2,stroke:#08979c,stroke-width:2px
    style Publish fill:#1890ff,stroke:#096dd9,stroke-width:2px
```

### Dynamic Content Generation Flow

```mermaid
flowchart LR
    Start([Schedule Created]) --> IdentifyTemplate[Identify Template Level<br/>Resource Type/Resource/Zoom Room Master]
    
    IdentifyTemplate --> LoadTemplate[Load Template from Storage]
    LoadTemplate --> LoadData[Load Data from DB<br/>Using Spring Expressions]
    
    LoadData --> DataContext[Prepare Data Context<br/>Resource, Master, Related Entities]
    
    DataContext --> ProcessSpEL[Process SpEL Expressions<br/>in Template]
    
    ProcessSpEL --> ReplacePlaceholders[Replace Placeholders<br/>with Actual Values]
    
    ReplacePlaceholders --> GenerateContent[Generate Final Content<br/>HTML/JSON/etc]
    
    GenerateContent --> Validate[Validate Generated Content]
    
    Validate --> Cache[Cache Prepared Content]
    
    Cache --> Ready[Content Ready for Publishing]
    
    Ready --> Scheduler[Publish Scheduler<br/>Retrieves Cached Content]
    
    style Start fill:#4a90e2,stroke:#2c5aa0,stroke-width:2px
    style Ready fill:#52c41a,stroke:#389e0d,stroke-width:2px
    style LoadTemplate fill:#fa8c16,stroke:#d46b08,stroke-width:2px
    style ProcessSpEL fill:#722ed1,stroke:#531dab,stroke-width:2px
    style Cache fill:#13c2c2,stroke:#08979c,stroke-width:2px
    style Scheduler fill:#eb2f96,stroke:#c41d7f,stroke-width:2px
```

---

## Architecture Overview

### Current System Structure

The BIQ-EIQ application maintains:

- **Resources**: Rooms, Floors, Buildings are maintained as resources
  - Differentiated by `resource_type` (ResourceTypeEntity)
  - Stored in `M_TENANT_RESOURCE` table
  - Managed through Resource Management UI

- **Masters**: Configuration data maintained as masters
  - Differentiated by `master_type` (MasterTypeEntity)
  - Stored in master tables
  - Managed through Master Management UI

### New Requirements

- **Zoom Rooms**: Should be maintained as **masters** (not resources)
  - Master Type: `ZOOM_ROOM`
  - Contains Zoom Room ID, Name, Location mapping, etc.

- **Device Configurations**: Should be maintained as **masters**
  - Master Type: `ZOOM_DEVICE_CONFIG`
  - Contains device-specific configurations

- **Scheduler**: Background job to sync Zoom Rooms information from Zoom API
  - Periodically fetch Zoom Rooms from Zoom API
  - Sync with local master data
  - Handle updates, additions, deletions

---

## Backend Implementation

### Step 1: Register Master Types in Database

Register the new master types in the `M_MASTER_TYPE` table to enable Zoom Room and Device Configuration management through the existing master management system.

**Master Types to Register:**
1. **ZOOM_ROOM** - For managing Zoom Room information
2. **ZOOM_DEVICE_CONFIG** - For managing device configurations

**Configuration Requirements:**
- Set appropriate `MASTER_TYPE_HANDLER` for each type
- Configure `FORM_TEMPLATE` with field definitions
- Set `ADDITIONAL_CONFIG` for UI display configuration
- Define `SEARCH_DISPLAY_TEXT` for search functionality

**Integration Points:**
- Master types will be accessible through the existing Master Management UI
- Follow the same patterns as other master types in the system
- Ensure proper permissions and access control

### Step 2: Scheduler Configuration

Configure the scheduler to periodically sync Zoom Rooms information from the Zoom API.

**Scheduler Requirements:**
- Enable scheduling in Spring Boot application (`@EnableScheduling`)
- Create scheduler service to fetch Zoom Rooms from Zoom API
- Implement sync logic to update local master data
- Handle errors and logging appropriately

**Scheduler Behavior:**
- Periodically fetch Zoom Rooms from Zoom API
- Compare with existing master data
- Create new master records for new Zoom Rooms
- Update existing master records with latest information
- Handle deletions and status changes

**Configuration:**
- Set appropriate sync frequency (e.g., every 6 hours)
- Configure daily full sync for comprehensive updates
- Implement error handling and retry logic
- Log sync activities for monitoring

### Step 3: Default Content Management

Default content for digital signage can be maintained at multiple levels with a hierarchical priority system.

#### 3.1 Default Content Storage Levels

Default content can be configured at the following levels:

1. **Resource Type Level** (`M_RESOURCE_TYPE`)
   - Default content stored at resource type level
   - Applies to all resources of that type
   - Example: All "Conference Room" type resources inherit this default content

2. **Resource Level** (`M_TENANT_RESOURCE`)
   - Default content stored at individual resource level
   - Overrides resource type default content
   - Example: Specific room has its own default content

3. **Zoom Room Master Level** (`ZOOM_ROOM` master)
   - Default content stored at Zoom Room master level
   - Highest priority in the hierarchy
   - Example: Specific Zoom Room master has its own default content

#### 3.2 Default Content Priority Behavior

The system follows a hierarchical priority when determining which default content to use. Default content can be maintained at each resource_type, resource, and Zoom Room master level.

**Priority Order (Highest to Lowest):**

1. **Zoom Room Master Default Content** (Highest Priority)
   - If Zoom Room master has any default content available, it will be considered as default content
   - This takes precedence over all other levels
   - Check Zoom Room master level first

2. **Resource Default Content** (Medium Priority)
   - If no default content is available at Zoom Room master level, then resource default content will be considered as default content
   - Only checked when Zoom Room master level content is not present
   - Check the mapped resource's default content

3. **Resource Type Default Content** (Lowest Priority)
   - If no default content is present at resource level, then resource type default content will be considered as default content
   - Acts as final fallback/default for all resources of that type
   - Only used when both Zoom Room master and resource levels have no default content

**Content Resolution Flow:**
```
Step 1: Check Zoom Room Master level
  → If default content exists → Use it (STOP)
  → If no default content → Continue to Step 2

Step 2: Check Resource level
  → If default content exists → Use it (STOP)
  → If no default content → Continue to Step 3

Step 3: Check Resource Type level
  → Use resource type default content (FINAL FALLBACK)
```

**Example Scenarios:**

**Scenario 1: Zoom Room Master has default content**
```
Resource Type: "Conference Room" → Has default content: "Welcome Image A"
Resource: "Room 101" → Has default content: "Welcome Image B"
Zoom Room Master: "Zoom-Room-101" → Has default content: "Welcome Image C"

Result: "Welcome Image C" will be used (Zoom Room Master level - Highest Priority)
```

**Scenario 2: Zoom Room Master has no default content, Resource has default content**
```
Resource Type: "Conference Room" → Has default content: "Welcome Image A"
Resource: "Room 101" → Has default content: "Welcome Image B"
Zoom Room Master: "Zoom-Room-101" → No default content

Result: "Welcome Image B" will be used (Resource level - Medium Priority)
```

**Scenario 3: Neither Zoom Room Master nor Resource has default content**
```
Resource Type: "Conference Room" → Has default content: "Welcome Image A"
Resource: "Room 101" → No default content
Zoom Room Master: "Zoom-Room-101" → No default content

Result: "Welcome Image A" will be used (Resource Type level - Lowest Priority/Fallback)
```

#### 3.3 Default Content Configuration in Admin Portal

Users can have an option to change this default content behavior from the admin portal.

**Configuration Options:**
- **Resource Type Level**: Admin can set default content for each resource type
- **Resource Level**: Admin can set default content for individual resources
- **Zoom Room Master Level**: Admin can set default content for each Zoom Room master

**Admin Portal Features:**
- View current default content at each level
- Upload/configure default content at any level
- Override default content at any level
- Preview default content before applying
- View content hierarchy and priority
- Change default content behavior settings
- Enable/disable default content inheritance
- Configure content resolution preferences

**TODO: Need to Discuss How to Activate This**
- Need to discuss implementation approach for changing default content behavior
- Consider options for:
  - How to activate/override default content behavior from admin portal
  - User interface design for behavior configuration
  - Settings storage and persistence
  - Impact on existing content resolution logic
  - Integration with scheduled content
- Determine configuration options:
  - Enable/disable default content inheritance
  - Override priority order
  - Per-room behavior customization
  - Time-based behavior changes
- Define rules for when scheduled content should override default content

#### 3.4 Implementation Considerations

**Data Storage:**
- Store default content references at each level (resource_type, resource, zoom_room_master)
- Maintain content metadata (file IDs, URLs, display settings)
- Track content hierarchy and inheritance

**Content Resolution Logic:**
- Implement service method to resolve default content based on priority
- Check Zoom Room master level first
- Fall back to resource level if not found
- Fall back to resource type level as final option
- Return resolved content configuration

**Integration with Scheduling:**
- Default content should be used when no active schedules are present
- Scheduled content should override default content when active
- Consider priority between scheduled content and default content

### Step 4: Content Scheduling and Publishing

While uploading or selecting content, users will assign start time, end time, and priority. Based on these parameters, active content will be published to Zoom Rooms for digital signage.

#### 4.1 Content Upload and Selection with Scheduling Parameters

**Content Upload/Selection Process:**
1. User uploads or selects content from the content library
2. User assigns scheduling parameters:
   - **Start Time**: When the content should become active
   - **End Time**: When the content should stop being displayed
   - **Priority**: Priority level for content selection (higher priority takes precedence)

**Scheduling Parameters:**
- **Start Time**: Date and time when content becomes active (ISO 8601 format)
- **End Time**: Date and time when content expires (ISO 8601 format)
- **Priority**: Integer value indicating priority level (higher number = higher priority)

#### 4.2 Active Content Resolution and Publishing

**Content Resolution Logic:**
1. System evaluates all content schedules for a Zoom Room
2. Filters content based on current time:
   - Current time must be between start_time and end_time
   - Only active schedules are considered
3. Sorts by priority (highest priority first)
4. Selects the highest priority active content
5. Publishes selected content to Zoom Room via Zoom API

**Publishing Flow:**
```
For each Zoom Room:
  1. Get all content schedules for the room
  2. Filter active schedules (current time within start_time and end_time)
  3. If active schedules exist:
     → Sort by priority (highest first)
     → Select top priority content
     → Publish to Zoom API
  4. If no active schedules:
     → Use default content (based on priority: Zoom Room Master → Resource → Resource Type)
     → Publish default content to Zoom API
```

**Content Evaluation:**
- System periodically checks all content schedules (e.g., every minute)
- Determines which content should be active for each room
- Compares priorities when multiple schedules overlap
- Publishes appropriate content to Zoom Rooms

**Priority Resolution:**
- When multiple content schedules are active simultaneously:
  - Content with higher priority value is selected
  - If priorities are equal, additional logic may be applied (e.g., most recent schedule)
- Priority values: Typically 1-10 or 1-100, where higher numbers indicate higher priority

#### 4.3 Admin Portal Content Management

**Content Upload Interface:**
- Upload content to Zoom Content Library
- Assign content to Zoom Rooms
- Set start time and end time for content display
- Set priority level for content
- Preview content before publishing

**Content Schedule Management:**
- View all content schedules for a Zoom Room
- Create new content schedules
- Edit existing schedules (start time, end time, priority)
- Delete schedules
- View active content for each room
- Monitor content publishing status

**Content Selection Options:**
- Select from uploaded content library
- Assign to single Zoom Room or multiple rooms
- Set scheduling parameters during assignment
- Bulk assignment with same scheduling parameters

### Step 5: Dynamic Content Generation

The application supports dynamic content generation using templates and Spring expressions. Templates are available for each level (resource_type, resource, zoom room master), and the backend prepares content before the publish scheduler executes.

#### 5.1 Template-Based Content Generation

**Template Levels:**
- **Resource Type Level Templates**: Templates defined at resource type level
- **Resource Level Templates**: Templates defined at individual resource level
- **Zoom Room Master Level Templates**: Templates defined at Zoom Room master level

**Template Structure:**
- Templates contain placeholders and Spring Expression Language (SpEL) expressions
- Templates can reference data from database entities
- Templates support conditional logic and data formatting
- Templates can be HTML, JSON, or other content formats

#### 5.2 Content Preparation Process

**Data Loading:**
1. Backend identifies the template to use based on content level (resource_type, resource, or zoom room master)
2. Backend loads required data from database using Spring expressions
3. Data is fetched from relevant entities (resources, masters, related tables)
4. Data is prepared in a context object for template processing

**Content Generation:**
1. Template engine processes the template with loaded data
2. Spring expressions are evaluated against the data context
3. Placeholders are replaced with actual values
4. Final content is generated and ready for publishing

**Content Preparation Timing:**
- Content is prepared **before** the publish scheduler starts executing
- Pre-generated content ensures faster publishing
- Content is cached and ready when scheduler runs
- Reduces processing time during scheduled publishing

#### 5.3 Spring Expression Language (SpEL) Integration

**SpEL Usage:**
- Use SpEL expressions in templates to access database data
- Expressions can navigate object properties
- Support for method calls and operators
- Conditional expressions for dynamic content

**Example SpEL Expressions:**
```
${resource.name} - Access resource name
${resource.location.building} - Navigate nested properties
${master.zoomRoomId} - Access master data
${#dates.format(resource.createdDate, 'yyyy-MM-dd')} - Date formatting
${resource.status == 'ACTIVE' ? 'Active' : 'Inactive'} - Conditional
```

**Data Context:**
- Spring expressions have access to:
  - Resource data (if mapped)
  - Resource type data
  - Zoom Room master data
  - Related entities and collections
  - System properties and utilities

#### 5.4 Template Management

**Template Storage:**
- Templates stored in database or file system
- Templates associated with content levels
- Version control for template updates
- Template validation and testing

**Template Configuration:**
- Define templates at each level (resource_type, resource, zoom_room_master)
- Associate templates with content types
- Configure template processing parameters
- Set template caching and refresh policies

**Template Processing:**
- Template engine evaluates SpEL expressions
- Replaces placeholders with actual data
- Generates final content (HTML, JSON, etc.)
- Validates generated content before publishing

#### 5.5 Integration with Publishing Scheduler

**Pre-Publishing Content Preparation:**
1. Scheduler identifies content schedules that will become active
2. For each scheduled content:
   - If content uses template → Generate dynamic content
   - Load required data from database
   - Process template with Spring expressions
   - Prepare final content
3. Store prepared content for publishing
4. When scheduler executes, use pre-generated content

**Content Generation Flow:**
```
Before Publish Scheduler Execution:
  1. Identify upcoming active schedules
  2. For each schedule with template:
     → Load template for appropriate level
     → Load data from DB using SpEL expressions
     → Process template with data context
     → Generate final content
     → Cache prepared content
  3. Content ready for publishing

During Publish Scheduler Execution:
  1. Retrieve pre-generated content
  2. Publish to Zoom API
  3. No template processing needed (already done)
```

**Benefits:**
- Faster publishing (content pre-generated)
- Reduced database load during scheduler execution
- Better performance and scalability
- Content ready when scheduler runs

---

## Frontend Implementation

### Step 1: Master Type Configuration

Configure the frontend to recognize and display the new Zoom master types in the admin portal.

#### 1.1 Add Master Type Configuration

Update the master type configuration in the frontend to include Zoom Room and Device Configuration types:

```typescript
// In data-share.service.ts or configuration file
export const ZOOM_MASTER_TYPES = {
  ZOOM_ROOM: {
    formTemplate: {
      fields: [
        {
          name: 'zoomRoomId',
          label: 'Zoom Room ID',
          type: 'text',
          required: true,
          readonly: true
        },
        {
          name: 'roomName',
          label: 'Room Name',
          type: 'text',
          required: true
        },
        {
          name: 'roomType',
          label: 'Room Type',
          type: 'select',
          options: ['Conference', 'Huddle', 'Training']
        },
        {
          name: 'location',
          label: 'Location',
          type: 'text'
        },
        {
          name: 'resourceId',
          label: 'Map to Resource',
          type: 'resource-select',
          resourceType: 'ROOM'
        },
        {
          name: 'status',
          label: 'Status',
          type: 'select',
          options: ['ACTIVE', 'INACTIVE', 'SYNC_PENDING']
        }
      ]
    },
    tableConfig: {
      columns: [
        { field: 'roomName', header: 'Room Name', width: 200 },
        { field: 'zoomRoomId', header: 'Zoom Room ID', width: 150 },
        { field: 'roomType', header: 'Room Type', width: 120 },
        { field: 'location', header: 'Location', width: 150 },
        { field: 'status', header: 'Status', width: 100 },
        { field: 'lastSyncDate', header: 'Last Sync', width: 150 }
      ]
    }
  },
  ZOOM_DEVICE_CONFIG: {
    formTemplate: {
      fields: [
        {
          name: 'zoomRoomId',
          label: 'Zoom Room',
          type: 'master-select',
          masterType: 'ZOOM_ROOM',
          required: true
        },
        {
          name: 'deviceName',
          label: 'Device Name',
          type: 'text',
          required: true
        },
        {
          name: 'deviceType',
          label: 'Device Type',
          type: 'select',
          options: ['DISPLAY', 'CAMERA', 'MICROPHONE', 'SPEAKER']
        },
        {
          name: 'isEnabled',
          label: 'Enabled',
          type: 'checkbox'
        }
      ]
    }
  }
};
```

**Configuration Details:**
- **Form Template**: Defines the fields and their types for the master data entry form
- **Table Config**: Defines columns and display settings for the master data listing
- **Field Types**: Use appropriate field types (text, select, resource-select, master-select, checkbox)
- **Validation**: Set required fields and readonly properties as needed

**Integration:**
- The existing Master Management component will automatically use this configuration
- No additional UI components needed - leverages existing master management infrastructure
- Forms and tables will be dynamically generated based on this configuration

### Step 2: Default Content Configuration

The admin portal should provide options to configure default content at different levels.

#### 2.1 Default Content Management Interface

**Resource Type Level Configuration:**
- Add default content configuration section in Resource Type management
- Allow admins to upload/select default content for each resource type
- Display current default content and allow updates

**Resource Level Configuration:**
- Add default content configuration in Resource management UI
- Show inherited default content from resource type
- Allow override with resource-specific default content
- Display content priority and inheritance chain

**Zoom Room Master Level Configuration:**
- Add default content configuration in Zoom Room master management
- Show inherited default content from mapped resource and resource type
- Allow setting Zoom Room master-specific default content
- Display current content hierarchy and priority

#### 2.2 Default Content Behavior Configuration

**Admin Portal Options:**
- Provide UI to view default content at all levels
- Show content priority hierarchy
- Allow users to change default content behavior from admin portal
- Enable/disable default content inheritance
- Preview default content before applying
- Configure content resolution preferences

**TODO: Need to Discuss How to Activate This**
- Need to discuss implementation approach for:
  - How to activate/change default content behavior from admin portal
  - User interface design for behavior configuration
  - Settings storage and persistence mechanism
  - Options for manual override per room
  - Integration with scheduled content
  - Impact on existing content resolution logic

---

## API Endpoints

### Zoom Room Management

The following endpoints should be implemented for managing Zoom Rooms:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/masters/zoomrooms` | Get all Zoom Rooms |
| GET | `/api/masters/zoomrooms/{id}` | Get Zoom Room by ID |
| POST | `/api/masters/zoomrooms` | Create new Zoom Room |
| PUT | `/api/masters/zoomrooms/{id}` | Update Zoom Room |
| DELETE | `/api/masters/zoomrooms/{id}` | Delete Zoom Room |
| POST | `/api/masters/zoomrooms/{id}/sync` | Sync Zoom Room from Zoom API |
| POST | `/api/masters/zoomrooms/{id}/map-resource` | Map Zoom Room to Resource |

### Digital Signage

The following endpoints should be implemented for digital signage management:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/masters/zoomrooms/{zoomRoomId}/digital-signage` | Get digital signage config |
| PUT | `/api/masters/zoomrooms/{zoomRoomId}/digital-signage` | Update digital signage |
| POST | `/api/zoom/content/upload` | Upload content to Zoom library |

**Note**: These endpoints should integrate with the existing master management API structure where applicable.

