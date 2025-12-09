# Zoom Digital Signage - Design and Scope (zoom <--> biq)

## Overview

This document outlines the design and scope for implementing Zoom Digital Signage functionality, including content format management, Java application integration, and content scheduling capabilities for Zoom Room Players.

### ⚠️ Important API Limitation

**You CANNOT specify start_time, end_time, or priority directly to Zoom's API.**

Zoom's digital_signage API endpoint (`PUT /v2/rooms/{roomId}/digital_signage`) does **NOT support**:
- ❌ Start time / end time scheduling
- ❌ Priority levels (content priority is NOT possible via API)
- ❌ Native scheduling functionality
- ❌ Pulling data from external applications (no webhooks or callbacks)
- ❌ Configuring Zoom to fetch content from your application automatically

**Direct Answer to "How to specify timings to Zoom (not in application)":**

**Option 1: Zoom Web Portal (UI Only - NOT via API)**
- Go to Zoom web portal → Zoom Rooms → Digital Signage
- Create Content Lists
- Schedule Content Lists with start/end dates and times
- Set priority levels for content lists
- **Limitation**: This is only available through the web UI, NOT via API

**Option 2: Application-Level Scheduling (API-Based Solution)**
- Store schedule metadata (start_time, end_time, priority) in your application/database
- Periodically evaluate which schedules should be active
- Send appropriate content to Zoom API when schedules become active
- This is the only way to achieve scheduling when using the API

**There is NO API endpoint that accepts start_time, end_time, or priority fields.**

**Important: Zoom Cannot Pull Data from Your Application**
- ❌ Zoom does NOT support webhooks or callbacks for digital signage
- ❌ Zoom cannot be configured to automatically fetch/pull content from your application
- ❌ Zoom does NOT support polling your application for content updates
- ✅ You MUST push content to Zoom API (your application → Zoom)
- ✅ Your application must actively send content updates to Zoom when schedules are active

**Communication Model:**
- **Push Model (Supported)**: Your application → Zoom API (you send content when needed)
- **Pull Model (NOT Supported)**: Zoom → Your application (Zoom cannot fetch from you)

This document focuses on the application-level approach for API-based implementations.

---

## 📋 Key Points to Remember

> **⚠️ CRITICAL: API Limitation for Time-Based Scheduling**
> 
> **Zoom's API is NOT available to schedule content with time-based parameters (start_time, end_time, priority).**
> 
> **What the API CANNOT do:**
> - ❌ Accept `start_time` or `end_time` fields in the request
> - ❌ Accept `priority` field in the request (**Content priority is NOT possible via API**)
> - ❌ Store or execute schedules natively
> - ❌ Automatically switch content based on time
> - ❌ Pull or fetch content from your application (no webhooks, callbacks, or polling)
> - ❌ Configure Zoom to automatically retrieve content from external systems
> 
> **What you MUST do instead:**
> - ✅ Implement all scheduling logic in your application
> - ✅ Store schedule metadata in your database
> - ✅ Periodically check schedules and **push** content to Zoom API when active
> - ✅ Handle priority resolution in your application
> - ✅ Your application must actively send (push) content - Zoom cannot pull from you
> 
> **Communication Model:**
> - **Push Model (Only Option)**: Your Application → Zoom API (you send content when needed)
> - **Pull Model (NOT Supported)**: Zoom → Your Application (Zoom cannot fetch from you)
> 
> **Alternative**: Use Zoom Web Portal UI for scheduling (manual configuration, not via API)

---

## 1. Content Formats and Resolution Management

### 1.1 Supported Content Formats

Zoom Room Players support the following content formats for digital signage:

#### Image Formats
- **JPEG** (.jpg, .jpeg)
  - Recommended resolution: 1920x1080 (Full HD) or higher
  - Maximum file size: 10 MB
  - Color space: RGB or sRGB
  
- **PNG** (.png)
  - Recommended resolution: 1920x1080 (Full HD) or higher
  - Maximum file size: 10 MB
  - Supports transparency (alpha channel)
  
- **GIF** (.gif)
  - Recommended resolution: 1920x1080 (Full HD)
  - Maximum file size: 10 MB
  - Supports animation (looped)

#### Video Formats
- **MP4** (.mp4)
  - Codec: H.264 video codec
  - Audio: AAC audio codec (optional)
  - Recommended resolution: 1920x1080 (Full HD)
  - Maximum file size: 500 MB
  - Frame rate: 30 fps or 60 fps
  - Bitrate: 5-10 Mbps recommended

- **MOV** (.mov)
  - Codec: H.264 video codec
  - Audio: AAC audio codec (optional)
  - Recommended resolution: 1920x1080 (Full HD)
  - Maximum file size: 500 MB

#### Web Content
- **HTML5** (.html)
  - Must be self-contained or reference external resources via HTTPS
  - JavaScript support: Limited (no external API calls)
  - CSS: Supported
  - Maximum file size: 5 MB

- **URLs**
  - Must be HTTPS
  - Content must be publicly accessible
  - Responsive design recommended

### 1.2 Resolution Management

#### Standard Resolutions
Zoom Room Players typically support the following resolutions:

| Resolution | Aspect Ratio | Use Case |
|------------|--------------|----------|
| 1920x1080 | 16:9 | Standard Full HD (Recommended) |
| 3840x2160 | 16:9 | 4K Ultra HD |
| 1280x720 | 16:9 | HD (Minimum recommended) |
| 1024x768 | 4:3 | Legacy displays |

#### Resolution Best Practices

1. **Content Preparation**
   - Always create content at the target resolution or higher
   - Use 16:9 aspect ratio for modern displays
   - Maintain aspect ratio when scaling

2. **Resolution Detection**
   - Use Zoom API endpoint: `GET /rooms/{roomId}/settings`
   - Response includes display resolution information
   - Query room settings to determine optimal content resolution

3. **Content Scaling**
   - Zoom Room Players automatically scale content to fit the display
   - For best results, match content resolution to display resolution
   - Avoid upscaling low-resolution content

4. **Multi-Display Support**
   - Each Zoom Room can have multiple displays
   - Content can be configured per display or mirrored across displays
   - Resolution should match the lowest common resolution for mirrored content

#### Resolution Configuration

**Note**: Resolution is determined from the uploaded file itself. When uploading content to Zoom's Content Library, ensure files are created at the target resolution. The API request does not include resolution fields - Zoom automatically detects resolution from the uploaded file.

**Example**: Upload a 1920x1080 image file, and Zoom will use that resolution for display.

---

## 2. Sending Data to Zoom Room Players from Java Application

> **📌 REMEMBER: API Limitation for Time-Based Scheduling**
> 
> **Zoom's API does NOT support time-based scheduling (start_time, end_time, priority) directly in the API request.**
> 
> - ❌ You **CANNOT** send `start_time`, `end_time`, or `priority` fields to Zoom's digital_signage API endpoint
> - ✅ You **MUST** implement scheduling logic in your application
> - ✅ Your application should evaluate schedules and send content to Zoom API when schedules are active
> - ✅ The only way to schedule with time-based parameters via API is through application-level scheduling
> 
> **Alternative**: Use Zoom Web Portal UI for scheduling (not available via API)

### 2.1 Prerequisites

#### Authentication Setup
- OAuth 2.0 Server-to-Server credentials
- Account ID, Client ID, and Client Secret
- Access token with appropriate scopes:
  - `room:write:admin` - For managing room settings
  - `room:read:admin` - For reading room information

### 2.2 Zoom API Endpoints for Digital Signage

#### Key Endpoints

1. **Upload Content to Library**
   ```
   POST https://fileapi.zoom.us/v2/zrdigitalsignage/files
   ```

2. **Update Room Digital Signage**
   ```
   PUT https://api.zoom.us/v2/rooms/{roomId}/digital_signage
   ```
   **⚠️ Important**: This endpoint only supports **immediate content updates**. It does **NOT** support:
   - ❌ Scheduling with start_time and end_time
   - ❌ Priority levels
   - ❌ Time-based content switching

3. **Get Room Digital Signage**
   ```
   GET https://api.zoom.us/v2/rooms/{roomId}/digital_signage
   ```

4. **List Rooms**
   ```
   GET https://api.zoom.us/v2/rooms
   ```

#### API Limitations for Scheduling

**What the API CANNOT Do:**
- ❌ Schedule content with start_time and end_time directly in the request
- ❌ Set priority levels in the API request
- ❌ Automatically switch content based on time
- ❌ Store schedule information in Zoom's system

**What You MUST Do Instead:**
- ✅ Implement scheduling logic in your application
- ✅ Store schedule metadata (start_time, end_time, priority) in your database
- ✅ Periodically check schedules and update Zoom API when schedules become active
- ✅ Handle priority resolution in your application logic

**Alternative: Use Zoom Web Portal**
- The Zoom web portal UI supports scheduling with start/end times and priority
- However, this is **NOT available via API** - it must be configured manually through the web interface
- If you need native scheduling, you must use the web portal or implement it in your application

### 2.3 Implementation Approach

To send data to Zoom Room Players from a Java application, you need to:

1. **Obtain OAuth Access Token**
   - Use OAuth 2.0 Server-to-Server flow
   - Token endpoint: `https://zoom.us/oauth/token?grant_type=account_credentials&account_id={accountId}`
   - Include Client ID and Client Secret in Basic Authentication header
   - Cache and refresh tokens before expiration

2. **Make API Calls**
   - Include access token in Authorization header: `Bearer {access_token}`
   - Set Content-Type header to `application/json` for PUT/POST requests
   - Handle HTTP status codes appropriately (200, 204 for success)

3. **Content Structure**
   - **First**: Upload content files to Zoom Content Library (`POST /v2/zrdigitalsignage/files`)
   - **Then**: Reference file IDs in room digital signage request
   - Each content item should include: `id` (file ID from library), `name` (optional), `type`, `duration` (optional)
   - Set `enable: true` to activate digital signage
   - Note: Direct URLs are not supported; content must be uploaded to Zoom's library first

4. **Error Handling**
   - Implement retry logic for transient failures
   - Validate room IDs before sending content
   - Handle authentication errors and refresh tokens as needed

### 2.4 Request/Response Examples

#### Standard Zoom API Request Format

**Important**: Zoom's digital signage API requires content to be uploaded to the Zoom Content Library first. You then reference the file IDs in the room digital signage request.

**Step 1: Upload Content to Content Library**
```
POST https://fileapi.zoom.us/v2/zrdigitalsignage/files
Content-Type: multipart/form-data
Authorization: Bearer {access_token}

[File binary data]
```

**Response:**
```json
{
  "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
  "name": "welcome.jpg",
  "type": "image",
  "size": 123456,
  "created_at": "2024-01-15T10:15:52Z"
}
```

**Step 2: Update Room Digital Signage (Standard Format)**
```json
{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Welcome Screen",
      "type": "image",
      "duration": 10
    },
    {
      "id": "fs-5BB94DF062CFECEBG955DEF320932074",
      "name": "Promo Video",
      "type": "video",
      "duration": 30
    }
  ]
}
```

> **📌 REMEMBER**: This API request does **NOT** support `start_time`, `end_time`, or `priority` fields. These must be handled in your application, not sent to Zoom's API.

**Note**: The standard Zoom API format uses:
- `id` (file ID from content library) instead of `url`
- `name` (optional, display name)
- `type` (image, video, etc.)
- `duration` (in seconds, optional for images)
- No `resolution` field in the request (resolution is determined from the uploaded file)
- **No direct support for `start_time`, `end_time`, or `priority` in the API request** - these must be handled at the application level

### 2.3.1 Scheduling with Start Time, End Time, and Priority

**Critical Limitation**: Zoom's digital_signage API endpoint **does NOT support** `start_time`, `end_time`, or `priority` fields directly in the API request. 

**Current API Capabilities:**
- ✅ Upload content to Content Library
- ✅ Set content for rooms (PUT /v2/rooms/{roomId}/digital_signage)
- ✅ Specify content order (array order)
- ✅ Set duration for content items
- ❌ **NO support for start_time/end_time in API**
- ❌ **NO support for priority in API**
- ❌ **NO native scheduling via API**

**Web Portal vs API:**
- **Web Portal**: Supports scheduling with start/end times and priority through the UI
- **API**: Does NOT support scheduling - only immediate content updates

**Workaround Required**: Since the API doesn't support scheduling, you must implement scheduling at the application level by:

1. **Managing schedules in your application** - Store schedule metadata (start_time, end_time, priority) separately
2. **Evaluating schedules** - Check which content should be active based on current time and priority
3. **Updating room digital signage** - Send the appropriate content to Zoom API when schedules become active

#### Application-Level Scheduling Approach

**Schedule Data Structure:**
```json
{
  "scheduleId": "sched-001",
  "roomId": "abc123",
  "startDateTime": "2024-01-15T09:00:00Z",
  "endDateTime": "2024-01-15T17:00:00Z",
  "priority": 5,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Morning Content",
      "type": "image",
      "duration": 15
    }
  ]
}
```

**When to Send to Zoom API:**
- Evaluate schedules periodically (every minute)
- Check if current time is between startDateTime and endDateTime
- Compare priorities of overlapping schedules
- Send highest priority active content to Zoom API

#### Content Ordering as Priority (Alternative Approach)

While Zoom API doesn't support explicit priority, you can use content array ordering:

**Higher Priority Content First:**
```json
{
  "enable": true,
  "contents": [
    {
      "id": "fs-PRIORITY-1-HIGH",
      "name": "High Priority Content",
      "type": "image",
      "duration": 10
    },
    {
      "id": "fs-PRIORITY-2-MEDIUM",
      "name": "Medium Priority Content",
      "type": "image",
      "duration": 15
    },
    {
      "id": "fs-PRIORITY-3-LOW",
      "name": "Low Priority Content",
      "type": "image",
      "duration": 20
    }
  ]
}
```

**Note**: Content is typically displayed in the order specified in the array, with earlier items having implicit higher priority.

#### Time-Based Content Switching

To implement start_time and end_time scheduling:

1. **Store Schedule Metadata:**
```json
{
  "schedules": [
    {
      "scheduleId": "morning-schedule",
      "roomId": "abc123",
      "startTime": "08:00:00",
      "endTime": "12:00:00",
      "priority": 3,
      "contentIds": ["fs-morning-1", "fs-morning-2"]
    },
    {
      "scheduleId": "afternoon-schedule",
      "roomId": "abc123",
      "startTime": "12:00:00",
      "endTime": "18:00:00",
      "priority": 3,
      "contentIds": ["fs-afternoon-1", "fs-afternoon-2"]
    },
    {
      "scheduleId": "event-schedule",
      "roomId": "abc123",
      "startDateTime": "2024-01-15T14:00:00Z",
      "endDateTime": "2024-01-15T16:00:00Z",
      "priority": 10,
      "contentIds": ["fs-event-1"]
    }
  ]
}
```

2. **Application Logic:**
   - Check current time against all schedules for a room
   - Filter active schedules (current time within start/end)
   - Sort by priority (highest first)
   - Select top priority schedule
   - Build digital_signage request with selected content
   - Send to Zoom API

3. **Example: Sending Scheduled Content**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-event-1",
      "name": "Special Event Content",
      "type": "image",
      "duration": 30
    }
  ]
}
```

**Note**: This request is sent when your application determines that the "event-schedule" is currently active (between 14:00-16:00 on 2024-01-15) and has the highest priority.

#### Response (Success)
```
HTTP/1.1 204 No Content
```

#### Error Response
```json
{
  "code": 300,
  "message": "Invalid room ID",
  "errors": []
}
```

### 2.5 Complete Examples for All Supported Formats

#### 2.5.1 JPEG/JPG Image Format

**Upload Request:**
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="welcome.jpg"
Content-Type: image/jpeg

[binary JPEG image data]
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Upload Response:**
```json
{
  "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
  "name": "welcome.jpg",
  "type": "image",
  "size": 245678,
  "created_at": "2024-01-15T10:15:52Z"
}
```

**Room Digital Signage Request:**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Welcome Screen",
      "type": "image",
      "duration": 15
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

---

#### 2.5.2 PNG Image Format

**Upload Request:**
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="logo.png"
Content-Type: image/png

[binary PNG image data]
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Upload Response:**
```json
{
  "id": "fs-5BB94DF062CFECEBG955DEF320932074",
  "name": "logo.png",
  "type": "image",
  "size": 189234,
  "created_at": "2024-01-15T10:20:15Z"
}
```

**Room Digital Signage Request:**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-5BB94DF062CFECEBG955DEF320932074",
      "name": "Company Logo",
      "type": "image",
      "duration": 20
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

---

#### 2.5.3 GIF Image Format (Animated)

**Upload Request:**
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="animation.gif"
Content-Type: image/gif

[binary GIF image data]
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Upload Response:**
```json
{
  "id": "fs-6CC05EF173DGDFDCH066EFG431043185",
  "name": "animation.gif",
  "type": "image",
  "size": 456789,
  "created_at": "2024-01-15T10:25:30Z"
}
```

**Room Digital Signage Request:**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-6CC05EF173DGDFDCH066EFG431043185",
      "name": "Animated Banner",
      "type": "image",
      "duration": 30
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

---

#### 2.5.4 MP4 Video Format

**Upload Request:**
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="promo.mp4"
Content-Type: video/mp4

[binary MP4 video data]
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Upload Response:**
```json
{
  "id": "fs-7DD16FG284EHEGEEDI177FGH542154296",
  "name": "promo.mp4",
  "type": "video",
  "size": 12345678,
  "created_at": "2024-01-15T10:30:45Z"
}
```

**Room Digital Signage Request:**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-7DD16FG284EHEGEEDI177FGH542154296",
      "name": "Promotional Video",
      "type": "video",
      "duration": 60
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

---

#### 2.5.5 MOV Video Format

**Upload Request:**
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="company-intro.mov"
Content-Type: video/quicktime

[binary MOV video data]
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Upload Response:**
```json
{
  "id": "fs-8EE27GH395FIFHFEFJ288GHI653265307",
  "name": "company-intro.mov",
  "type": "video",
  "size": 9876543,
  "created_at": "2024-01-15T10:35:20Z"
}
```

**Room Digital Signage Request:**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-8EE27GH395FIFHFEFJ288GHI653265307",
      "name": "Company Introduction",
      "type": "video",
      "duration": 45
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

---

#### 2.5.6 HTML5 Content Format

**Upload Request:**
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="dashboard.html"
Content-Type: text/html

<!DOCTYPE html>
<html>
<head>
    <title>Digital Signage Dashboard</title>
    <style>
        body { font-family: Arial; background: #000; color: #fff; }
    </style>
</head>
<body>
    <h1>Welcome</h1>
    <p>Current Time: <span id="time"></span></p>
    <script>
        document.getElementById('time').textContent = new Date().toLocaleTimeString();
    </script>
</body>
</html>
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Upload Response:**
```json
{
  "id": "fs-9FF38HI406GJGIGFGK399HIJ764376418",
  "name": "dashboard.html",
  "type": "html",
  "size": 1234,
  "created_at": "2024-01-15T10:40:10Z"
}
```

**Room Digital Signage Request:**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-9FF38HI406GJGIGFGK399HIJ764376418",
      "name": "Interactive Dashboard",
      "type": "html",
      "duration": 0
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

---

#### 2.5.7 URL Content Format

**Note**: For URL-based content, Zoom may support direct URL references in some cases. However, the recommended approach is still to use the content library when possible.

**Room Digital Signage Request (Direct URL - if supported):**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "name": "Live Dashboard",
      "type": "url",
      "url": "https://example.com/dashboard",
      "duration": 0
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

**Alternative: Upload HTML file that references external URL**
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="url-wrapper.html"
Content-Type: text/html

<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="refresh" content="0; url=https://example.com/dashboard">
</head>
<body>
    <iframe src="https://example.com/dashboard" style="width:100%;height:100%;border:none;"></iframe>
</body>
</html>
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

---

#### 2.5.8 Mixed Content Example (Multiple Formats)

**Room Digital Signage Request with Multiple Content Types:**
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Welcome Image",
      "type": "image",
      "duration": 10
    },
    {
      "id": "fs-7DD16FG284EHEGEEDI177FGH542154296",
      "name": "Promotional Video",
      "type": "video",
      "duration": 30
    },
    {
      "id": "fs-9FF38HI406GJGIGFGK399HIJ764376418",
      "name": "Information Dashboard",
      "type": "html",
      "duration": 0
    }
  ]
}
```

**Room Digital Signage Response:**
```
HTTP/1.1 204 No Content
```

---

#### 2.5.9 Error Responses

**Invalid File Format Error:**
```json
{
  "code": 400,
  "message": "Invalid file format. Supported formats: image (jpg, png, gif), video (mp4, mov), html",
  "errors": [
    {
      "field": "file",
      "message": "File type not supported"
    }
  ]
}
```

**File Size Exceeded Error:**
```json
{
  "code": 413,
  "message": "File size exceeds maximum allowed size",
  "errors": [
    {
      "field": "file",
      "message": "Maximum file size: 10 MB for images, 500 MB for videos, 5 MB for HTML"
    }
  ]
}
```

**Invalid Room ID Error:**
```json
{
  "code": 300,
  "message": "Invalid room ID",
  "errors": []
}
```

**Unauthorized Access Error:**
```json
{
  "code": 401,
  "message": "Unauthorized. Invalid or expired access token",
  "errors": []
}
```

**Get Room Digital Signage Response:**
```http
GET /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
```

**Response:**
```json
{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Welcome Screen",
      "type": "image",
      "duration": 15
    },
    {
      "id": "fs-7DD16FG284EHEGEEDI177FGH542154296",
      "name": "Promotional Video",
      "type": "video",
      "duration": 60
    }
  ]
}
```

---

## 3. Scheduling Content to Zoom Room Players

> **📌 REMEMBER: API Does NOT Support Time-Based Scheduling**
> 
> **Zoom's digital_signage API endpoint does NOT accept start_time, end_time, or priority fields.**
> 
> All scheduling with time-based parameters must be implemented at the **application level**, not sent directly to Zoom's API. Your application must:
> - Store schedule metadata (start_time, end_time, priority) in your database
> - Periodically evaluate which schedules should be active
> - Send content to Zoom API only when schedules are active
> 
> **The API only accepts immediate content updates - it does NOT store or execute schedules.**

### 3.1 Scheduling Overview

Content scheduling for Zoom Room Players can be implemented using:

1. **Time-based Scheduling**: Content displayed at specific times
2. **Event-based Scheduling**: Content triggered by events
3. **Recurring Schedules**: Daily, weekly, or custom recurring patterns
4. **Priority-based Scheduling**: Multiple schedules with priority levels

### 3.2 Scheduling Architecture

#### 3.2.1 Schedule Data Model

A schedule should include the following attributes:

- **scheduleId**: Unique identifier for the schedule
- **roomId**: Target Zoom Room ID
- **contents**: List of content items to display
- **type**: Schedule type (ONE_TIME, RECURRING, CONTINUOUS)
- **startDateTime**: When the schedule becomes active
- **endDateTime**: When the schedule expires (optional for continuous)
- **recurrence**: Recurrence pattern (for recurring schedules)
  - **frequency**: DAILY, WEEKLY, or MONTHLY
  - **daysOfWeek**: Array of day numbers (1=Monday, 7=Sunday)
  - **startTime**: Daily start time
  - **endTime**: Daily end time
- **priority**: Priority level (higher number = higher priority)
- **enabled**: Whether the schedule is active

#### 3.2.2 Schedule Management Functions

The scheduling system should provide:

1. **Create Schedule**
   - Accept schedule configuration
   - Generate unique schedule ID
   - Store schedule in persistent storage
   - If schedule is immediately active, apply it to the room

2. **Update Schedule**
   - Modify existing schedule by ID
   - Re-evaluate if schedule should be active
   - Update room content if needed

3. **Delete Schedule**
   - Remove schedule from storage
   - Optionally restore default content to room

4. **Get Active Schedules**
   - Query schedules for a specific room
   - Filter by enabled status and time windows
   - Sort by priority (highest first)
   - Return list of currently active schedules

5. **Schedule Evaluation**
   - Check if current time falls within schedule window
   - For ONE_TIME: Check if now is between start and end datetime
   - For CONTINUOUS: Check if now is after start datetime (and before end if specified)
   - For RECURRING: Check if current day matches pattern and time is within daily window

6. **Schedule Execution**
   - Periodically check all schedules (e.g., every minute)
   - Determine active schedules for each room
   - Select highest priority schedule for each room
   - Send content to Zoom Room via API

#### 3.2.3 Schedule API Endpoints

REST API endpoints for schedule management:

- `POST /api/zoom/signage/schedules` - Create new schedule
- `PUT /api/zoom/signage/schedules/{scheduleId}` - Update existing schedule
- `DELETE /api/zoom/signage/schedules/{scheduleId}` - Delete schedule
- `GET /api/zoom/signage/schedules/rooms/{roomId}/active` - Get active schedules for room

### 3.3 Scheduling Examples with Start Time, End Time, and Priority

#### Example 1: One-Time Schedule with Start/End Time and Priority

Schedule content for a specific event on a single day with explicit start/end times and priority:

```json
{
  "scheduleId": "event-2024-01-15",
  "roomId": "room-123",
  "type": "ONE_TIME",
  "startDateTime": "2024-01-15T09:00:00Z",
  "endDateTime": "2024-01-15T17:00:00Z",
  "priority": 5,
  "enabled": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Event Banner",
      "type": "image",
      "duration": 15
    }
  ]
}
```

**Application Logic:**
- Check if current time is between `2024-01-15T09:00:00Z` and `2024-01-15T17:00:00Z`
- If active and highest priority, send content to Zoom API
- When time window ends, switch to next active schedule or default content

**Zoom API Request (sent when schedule is active):**
```http
PUT /v2/rooms/room-123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Event Banner",
      "type": "image",
      "duration": 15
    }
  ]
}
```

#### Example 2: Daily Recurring Schedule with Time Windows and Priority

Display content every day during specific hours with priority:

```json
{
  "scheduleId": "daily-business-hours",
  "roomId": "room-123",
  "type": "RECURRING",
  "startDateTime": "2024-01-01T00:00:00Z",
  "endDateTime": "2024-12-31T23:59:59Z",
  "priority": 3,
  "enabled": true,
  "recurrence": {
    "frequency": "DAILY",
    "startTime": "08:00:00",
    "endTime": "18:00:00"
  },
  "contents": [
    {
      "id": "fs-5BB94DF062CFECEBG955DEF320932074",
      "name": "Daily Welcome",
      "type": "image",
      "duration": 20
    }
  ]
}
```

**Application Logic:**
- Check if current day matches recurrence pattern
- Check if current time is between `08:00:00` and `18:00:00` (daily)
- Check if current date is between `2024-01-01` and `2024-12-31`
- If all conditions met and highest priority, send content to Zoom API

#### Example 3: Weekly Schedule with Priority Override

Display content Monday through Friday with priority that can be overridden by special events:

```json
{
  "scheduleId": "weekday-business",
  "roomId": "room-123",
  "type": "RECURRING",
  "startDateTime": "2024-01-01T00:00:00Z",
  "endDateTime": "2024-12-31T23:59:59Z",
  "priority": 2,
  "enabled": true,
  "recurrence": {
    "frequency": "WEEKLY",
    "daysOfWeek": [1, 2, 3, 4, 5],
    "startTime": "09:00:00",
    "endTime": "17:00:00"
  },
  "contents": [
    {
      "id": "fs-6CC05EF173DGDFDCH066EFG431043185",
      "name": "Business Hours",
      "type": "video",
      "duration": 60
    }
  ]
}
```

**Priority Override Example:**
```json
{
  "scheduleId": "special-event-override",
  "roomId": "room-123",
  "type": "ONE_TIME",
  "startDateTime": "2024-01-15T14:00:00Z",
  "endDateTime": "2024-01-15T16:00:00Z",
  "priority": 10,
  "enabled": true,
  "contents": [
    {
      "id": "fs-7DD16FG284EHEGEEDI177FGH542154296",
      "name": "Special Event",
      "type": "image",
      "duration": 30
    }
  ]
}
```

**Priority Resolution:**
- At `2024-01-15T14:30:00Z` (Monday, 2:30 PM):
  - Both schedules are active (weekday schedule: 9 AM-5 PM, event: 2 PM-4 PM)
  - Event schedule has priority 10 > weekday priority 2
  - **Result**: Event content (priority 10) is sent to Zoom API

#### Example 4: Multiple Schedules with Different Priorities

Managing overlapping schedules with priority resolution:

```json
{
  "schedules": [
    {
      "scheduleId": "default-content",
      "roomId": "room-123",
      "type": "CONTINUOUS",
      "startDateTime": "2024-01-01T00:00:00Z",
      "priority": 1,
      "enabled": true,
      "contents": [
        {
          "id": "fs-default-1",
          "name": "Default Welcome",
          "type": "image",
          "duration": 30
        }
      ]
    },
    {
      "scheduleId": "morning-content",
      "roomId": "room-123",
      "type": "RECURRING",
      "startDateTime": "2024-01-01T00:00:00Z",
      "priority": 3,
      "enabled": true,
      "recurrence": {
        "frequency": "DAILY",
        "startTime": "08:00:00",
        "endTime": "12:00:00"
      },
      "contents": [
        {
          "id": "fs-morning-1",
          "name": "Morning Content",
          "type": "image",
          "duration": 20
        }
      ]
    },
    {
      "scheduleId": "afternoon-content",
      "roomId": "room-123",
      "type": "RECURRING",
      "startDateTime": "2024-01-01T00:00:00Z",
      "priority": 3,
      "enabled": true,
      "recurrence": {
        "frequency": "DAILY",
        "startTime": "12:00:00",
        "endTime": "18:00:00"
      },
      "contents": [
        {
          "id": "fs-afternoon-1",
          "name": "Afternoon Content",
          "type": "video",
          "duration": 45
        }
      ]
    },
    {
      "scheduleId": "urgent-announcement",
      "roomId": "room-123",
      "type": "ONE_TIME",
      "startDateTime": "2024-01-15T10:00:00Z",
      "endDateTime": "2024-01-15T11:00:00Z",
      "priority": 10,
      "enabled": true,
      "contents": [
        {
          "id": "fs-urgent-1",
          "name": "Urgent Announcement",
          "type": "image",
          "duration": 15
        }
      ]
    }
  ]
}
```

**Priority Resolution Logic:**
- **08:00-12:00**: Morning content (priority 3) overrides default (priority 1)
- **10:00-11:00 on 2024-01-15**: Urgent announcement (priority 10) overrides morning content (priority 3)
- **12:00-18:00**: Afternoon content (priority 3) overrides default (priority 1)
- **18:00-08:00**: Default content (priority 1) is active

#### Example 5: Schedule Request Format with All Fields

Complete schedule creation request including start time, end time, and priority:

```json
{
  "scheduleId": "comprehensive-schedule",
  "roomId": "room-123",
  "type": "ONE_TIME",
  "startDateTime": "2024-01-20T09:00:00Z",
  "endDateTime": "2024-01-20T17:00:00Z",
  "priority": 7,
  "enabled": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Morning Welcome",
      "type": "image",
      "duration": 15
    },
    {
      "id": "fs-7DD16FG284EHEGEEDI177FGH542154296",
      "name": "Promotional Video",
      "type": "video",
      "duration": 30
    }
  ]
}
```

**When this schedule is active, the Zoom API request sent is:**
```http
PUT /v2/rooms/room-123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Morning Welcome",
      "type": "image",
      "duration": 15
    },
    {
      "id": "fs-7DD16FG284EHEGEEDI177FGH542154296",
      "name": "Promotional Video",
      "type": "video",
      "duration": 30
    }
  ]
}
```

**Note**: The `startDateTime`, `endDateTime`, and `priority` fields are managed by your application, not sent to Zoom API. Only the `contents` array is sent to Zoom when the schedule is active.

### 3.4 How to Specify Start Time, End Time, and Priority

#### Summary

**Critical API Limitation**: Zoom's digital_signage API **does NOT support** `start_time`, `end_time`, or `priority` fields directly in the API request. 

**What Zoom API Supports:**
- Content upload to library
- Setting content for rooms (immediate update)
- Content ordering (array position)
- Content duration

**What Zoom API Does NOT Support:**
- ❌ Start time / end time scheduling
- ❌ Priority levels (**Content priority is NOT possible via API**)
- ❌ Native scheduling functionality
- ❌ Time-based content switching
- ❌ Pulling data from external applications (no webhooks, callbacks, or polling)
- ❌ Configuring Zoom to automatically fetch content from your application

**Available Options:**

1. **Web Portal (UI Only)**: 
   - Zoom's web portal supports scheduling with start/end times and priority
   - This is NOT available via API
   - Must be configured manually through the Zoom web interface

2. **Application-Level Scheduling (Recommended for API)**:
   - Implement scheduling logic in your application
   - Store schedule metadata (start_time, end_time, priority) in your database
   - Periodically evaluate schedules and **push** appropriate content to Zoom API
   - This is the only way to achieve scheduling via API
   - **Your application must actively send (push) content to Zoom - Zoom cannot pull from you**

**Communication Model:**
- **Push Model (Only Supported)**: Your Application → Zoom API
  - Your application evaluates schedules
  - Your application sends content to Zoom when schedules are active
  - Zoom receives and displays the content
  
- **Pull Model (NOT Supported)**: Zoom → Your Application
  - ❌ Zoom cannot fetch content from your application
  - ❌ Zoom does not support webhooks or callbacks for digital signage
  - ❌ Zoom cannot be configured to poll your application for content updates
  - ❌ You cannot configure Zoom to automatically retrieve content from your application

**Note**: If you need native API scheduling support or pull-based content delivery, you may need to submit a feature request to Zoom or use the web portal for scheduling configuration.

#### Specifying Start Time and End Time

**For One-Time Schedules:**
```json
{
  "startDateTime": "2024-01-15T09:00:00Z",  // ISO 8601 format
  "endDateTime": "2024-01-15T17:00:00Z"     // ISO 8601 format
}
```

**For Recurring Schedules:**
```json
{
  "startDateTime": "2024-01-01T00:00:00Z",  // Overall schedule start
  "endDateTime": "2024-12-31T23:59:59Z",    // Overall schedule end
  "recurrence": {
    "startTime": "08:00:00",                 // Daily start time (HH:mm:ss)
    "endTime": "18:00:00"                    // Daily end time (HH:mm:ss)
  }
}
```

**Time Format:**
- `startDateTime` / `endDateTime`: Full ISO 8601 datetime with timezone (e.g., `2024-01-15T09:00:00Z`)
- `startTime` / `endTime`: Time only in 24-hour format (e.g., `08:00:00`, `17:30:00`)

#### Specifying Priority

**Priority Field:**
```json
{
  "priority": 5  // Integer value, higher number = higher priority
}
```

**⚠️ Important: Priority is NOT Supported in Zoom API**
- **Content priority is NOT possible via Zoom's API**
- Priority must be handled entirely in your application
- Your application evaluates priorities and sends the appropriate content to Zoom
- Zoom API does not accept or process priority fields

**Priority Rules (Application-Level):**
- Use integer values (typically 1-10 or 1-100)
- Higher numbers = higher priority
- When multiple schedules overlap, your application selects the highest priority schedule
- Your application sends the selected content to Zoom API
- If priorities are equal, use additional logic (e.g., most recent schedule, schedule ID order)

**Priority Examples:**
- `priority: 1` - Lowest priority (default/fallback content)
- `priority: 3` - Normal priority (regular schedules)
- `priority: 5` - Medium-high priority (important events)
- `priority: 10` - Highest priority (urgent/override content)

#### What Gets Sent to Zoom API

**Your Application Stores:**
```json
{
  "scheduleId": "event-001",
  "roomId": "room-123",
  "startDateTime": "2024-01-15T09:00:00Z",
  "endDateTime": "2024-01-15T17:00:00Z",
  "priority": 5,
  "contents": [...]
}
```

**Zoom API Receives (when schedule is active):**
```json
{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Content Name",
      "type": "image",
      "duration": 15
    }
  ]
}
```

**Note**: Only the `contents` array is sent to Zoom. Start time, end time, and priority are used by your application to determine WHEN to send the content.

### 3.5 Schedule Management Best Practices

1. **Priority Management**
   - Use priority levels to handle overlapping schedules
   - Higher priority schedules override lower priority ones
   - Default priority: 1 (lowest)

2. **Time Zone Considerations**
   - Store all times in UTC
   - Convert to local time zone when displaying
   - Consider daylight saving time transitions

3. **Content Validation**
   - Validate content URLs before scheduling
   - Check content format and resolution
   - Verify content accessibility

4. **Error Handling**
   - Implement retry logic for failed content updates
   - Log schedule execution failures
   - Notify administrators of persistent failures

5. **Performance Optimization**
   - Cache active schedules
   - Batch updates when possible
   - Use asynchronous processing for schedule checks

---

## 4. Configuration

### 4.1 Application Properties

```properties
# Zoom OAuth Configuration
zoom.oauth.account-id=your-account-id
zoom.oauth.client-id=your-client-id
zoom.oauth.client-secret=your-client-secret

# Zoom API Configuration
zoom.api.base-url=https://api.zoom.us/v2

# Digital Signage Configuration
zoom.signage.schedule-check-interval=60000
zoom.signage.max-content-size=500
zoom.signage.default-resolution-width=1920
zoom.signage.default-resolution-height=1080
```

### 4.2 Application Configuration

- Enable scheduling functionality in your application framework
- Configure scheduled tasks to check and update schedules periodically (recommended: every minute)
- Set up proper timezone handling for schedule evaluation

---

## 5. Error Handling and Troubleshooting

### 5.1 Common Errors

| Error Code | Description | Solution |
|------------|-------------|----------|
| 300 | Invalid room ID | Verify room ID exists and is accessible |
| 401 | Unauthorized | Check OAuth credentials and token validity |
| 404 | Room not found | Verify room ID and permissions |
| 400 | Invalid content format | Validate content URL and format |
| 413 | Content too large | Reduce content file size |

### 5.2 Logging

Enable detailed logging for debugging:
- Log all API requests and responses
- Log schedule evaluation and execution
- Log authentication token refresh operations
- Include error details and stack traces for failures

---

## 6. Security Considerations

1. **OAuth Token Security**
   - Store credentials securely (use environment variables or secret management)
   - Implement token refresh mechanism
   - Never log tokens or credentials

2. **Content Security**
   - Validate file uploads before sending to Zoom Content Library
   - Verify file types and sizes meet Zoom requirements
   - Implement content validation and scanning
   - Secure file storage and access controls

3. **Access Control**
   - Implement role-based access control for schedule management
   - Audit schedule changes
   - Restrict room access based on user permissions

---

## 7. Future Enhancements

1. **Content Management System Integration**
   - Upload and manage content through the application
   - Content versioning
   - Content approval workflow

2. **Analytics and Reporting**
   - Track content display times
   - Monitor schedule execution
   - Generate usage reports

3. **Multi-Room Management**
   - Bulk operations across multiple rooms
   - Room groups and templates
   - Centralized content distribution

4. **Advanced Scheduling**
   - Calendar integration
   - Event-based triggers
   - Dynamic content based on conditions

---

## Frequently Asked Questions (FAQ)

### Q1: Can I specify content priority in Zoom's API?

**Answer: NO - Content priority is NOT possible via Zoom's API.**

- ❌ Zoom's digital_signage API endpoint does NOT accept a `priority` field
- ❌ You cannot set priority levels for content in the API request
- ✅ Priority must be handled entirely in your application
- ✅ Your application evaluates priorities and sends the appropriate content to Zoom
- ✅ The Zoom web portal UI supports priority, but this is NOT available via API

**How to handle priority:**
1. Store priority in your application/database
2. When multiple schedules overlap, your application selects the highest priority
3. Your application sends the selected content to Zoom API
4. Zoom displays whatever content you send (it doesn't know about priorities)

### Q2: Can I configure Zoom to pull/get data from my application with time-based scheduling?

**Answer: NO - Zoom cannot pull data from your application.**

- ❌ Zoom does NOT support webhooks or callbacks for digital signage
- ❌ Zoom cannot be configured to automatically fetch content from your application
- ❌ Zoom does NOT support polling your application for content updates
- ❌ You cannot configure Zoom to retrieve content from external systems automatically

**Communication Model:**
- **Push Model (Only Supported)**: Your Application → Zoom API
  - Your application evaluates schedules
  - Your application sends content to Zoom when schedules are active
  - Zoom receives and displays the content
  
- **Pull Model (NOT Supported)**: Zoom → Your Application
  - Zoom cannot fetch content from your application
  - Zoom does not support webhooks or callbacks
  - Zoom cannot poll your application

**What you must do:**
1. Implement scheduling logic in your application
2. Store schedule metadata (start_time, end_time, priority) in your database
3. Periodically check schedules (e.g., every minute)
4. When a schedule becomes active, push content to Zoom API
5. Your application must actively send content - Zoom cannot pull from you

### Q3: Is there any way to have Zoom automatically switch content based on time?

**Answer: NO - Not via API. Only through Web Portal UI or application-level scheduling.**

**Options:**
1. **Zoom Web Portal (UI Only)**: 
   - Supports scheduling with start/end times
   - Must be configured manually through web interface
   - NOT available via API

2. **Application-Level Scheduling (API-Based)**:
   - Implement scheduling in your application
   - Your application checks schedules periodically
   - Your application sends content to Zoom when schedules are active
   - This is the only way to achieve time-based switching via API

**Zoom API does NOT:**
- Store schedule information
- Execute schedules automatically
- Switch content based on time
- Accept start_time/end_time in API requests

## References

- [Zoom API Documentation](https://marketplace.zoom.us/docs/api-reference/zoom-api)
- [Zoom Rooms API](https://marketplace.zoom.us/docs/api-reference/zoom-api/rooms/)
- [Zoom Digital Signage Guide](https://support.zoom.us/hc/en-us/articles/360000005883)

---

## Appendix: Complete Request/Response Examples

### A.1 Upload Content to Library (Step 1)
```http
POST /v2/zrdigitalsignage/files HTTP/1.1
Host: fileapi.zoom.us
Authorization: Bearer {access_token}
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="morning.jpg"
Content-Type: image/jpeg

[binary file data]
------WebKitFormBoundary--
```

**Response:**
```json
{
  "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
  "name": "morning.jpg",
  "type": "image",
  "size": 245678,
  "created_at": "2024-01-15T10:15:52Z"
}
```

### A.2 Update Digital Signage Request (Step 2)
```http
PUT /v2/rooms/abc123/digital_signage HTTP/1.1
Host: api.zoom.us
Authorization: Bearer {access_token}
Content-Type: application/json

{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Morning Welcome",
      "type": "image",
      "duration": 15
    },
    {
      "id": "fs-5BB94DF062CFECEBG955DEF320932074",
      "name": "Company Video",
      "type": "video",
      "duration": 60
    }
  ]
}
```

### A.3 Get Digital Signage Response
```json
{
  "enable": true,
  "contents": [
    {
      "id": "fs-4AA83CE951BEBDBAF844CDF219821963",
      "name": "Morning Welcome",
      "type": "image",
      "duration": 15
    }
  ]
}
```

---

*Document Version: 1.0*  
*Last Updated: 2024*

