# App Concept — Draft 0.1

## 1. General idea

An application that keeps track of things you and your friends want to do, watch, read or play together.

The application should support both digital content and real-life events, track progress and visualize relationships between people, content and time.

## 2. Function list

- `AddContent`
- `AddAccount`
- `AccountManager`
- `EditAccount`
- `EditContent`
- `GenerateTimeGraph`
- `GeneratePeopleEventGraph`

## 3. Content types and integrations

| Content type | External service category |
|---|---|
| Film | Service for watching films |
| TV series | Service for watching TV series |
| Online video | Service for watching online videos |
| Game | Service for downloading games |
| Anime | Service for watching anime |
| Book | — |
| Real-life event | — |

Content can link to any provider in the corresponding service category. Provider integrations share the `AbstractExternalService` base class.

When hovering over content with the mouse, the app should show a visual preview when available, such as a video thumbnail or cover image.

## 4. Class structure

### 4.1. Account

```cpp
Account
{
    string name;
    [*Account] friends;
    [*AbstractContent] content;
}
```

| Member | Description |
|---|---|
| `name` | Name of the user |
| `friends` | List of pointers to other accounts |
| `content` | List of pointers to content |

### 4.2. AccountManager

Responsible for managing accounts and authentication.

```text
Password → Hash → AccountManager
```

### 4.3. AbstractContent

Base class representing content.

```cpp
AbstractContent
{
    string name;
    int progress;
    link = None;
    *AbstractExternalService service = None;
    [*Account] people = [];
    bool private;
    [Update] updates;
}
```

| Member | Description |
|---|---|
| `name` | Name of the content |
| `progress` | Integer between 0 and 1000 |
| `link` | URL for the content on an external service. None by default |
| `service` | External service associated with the link. None by default |
| `people` | List of pointers to people; empty by default |
| `private` | Determines whether content is private or public |
| `updates` | History of progress updates |

### 4.4. Update

Represents a recorded progress update.

```cpp
Update
{
    date;
    int progress;
}
```

Each update contains the date and progress value between 0 and 1000.

For example, after reading several pages of a book, the user can record their progress together with the corresponding date.

### 4.5. AbstractExternalService

Base class for services that provide access to content. Each provider implements this class for the content it supports.

```cpp
abstract class AbstractExternalService
{
    optional<string> getPreviewImageUrl(string link);
}
```

`getPreviewImageUrl` returns the URL of a preview image for the content link when one is available.

## 5. Server

The server is responsible for:

- Storing all application data.
- Storing login information.
- Generating graphs.
- Maintaining databases.

## 6. Databases

### 6.1. Users database

| Column | Description |
|---|---|
| `userID` | Unique user ID |
| `name` | Name of the user |
| `email` | Email address |
| `passwordHash` | Hash of the user's password |

### 6.2. Content database

| Column | Description |
|---|---|
| `ID` | Content ID |
| `name` | Name of the content |
| `type` | Type of content |
| `state` | Current state of the content |
| `people` | List of associated user IDs |

**State example — Book:**

```text
Chapter 1: True
Chapter 2: True
Chapter 3: False
Chapter 4: False
```

`True` means that the chapter has been read.

`False` means that the chapter has not been read.

### 6.3. Changes database

| Column | Description |
|---|---|
| `contentID` | ID of the modified content |
| `date` | Date of the modification |
| `change` | Information about what was changed |

## 7. Graphs and visualization

### 7.1. People/Event Graph

**Purpose:** Visualize people and the things they need or want to do.

| Graph element | Meaning |
|---|---|
| Blue nodes | People |
| Black nodes | Content or things people need to do |
| Edges | Events/connections between people and content |

The graph should be visually attractive and resemble the **Obsidian Graph View**.

### 7.2. Time Graph

**Purpose:** Visualize events according to time.

The graph should consist of bubbles connected by arrows, arranged vertically from top to bottom.

```text
       ( Event A )
            ↓
       ( Event B )
            ↓
       ( Event C )
            ↓
       ( Event D )
```

Each bubble represents an event.

The event closest to today appears at the top. Events farther away in time appear further down. The user can scroll down the application or website to see more distant events.
