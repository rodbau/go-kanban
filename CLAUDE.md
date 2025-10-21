# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Go-Kanban is a real-time collaborative Kanban board application built with Go using the **go-echo-live-view** framework. It demonstrates a hybrid architecture: server-side rendering with WebSocket synchronization enhanced by minimal persistent JavaScript for rich interactions.

**Key differentiator**: Unlike traditional SPAs, this uses LiveView to keep UI logic on the server while maintaining real-time collaboration and rich UX through selective JavaScript enhancement.

## Development Commands

### Running the Application
```bash
# Start the development server (listens on :8080)
go run .

# Build binary
go build -o go-kanban

# Run the binary
./go-kanban
```

### Dependencies
```bash
# Install/update dependencies
go mod download

# Tidy dependencies
go mod tidy

# Update go-echo-live-view (core framework)
go get -u github.com/arturoeanton/go-echo-live-view
```

### Testing
Currently no automated tests exist. The application is tested manually by:
1. Opening http://localhost:8080 in multiple browser tabs
2. Testing real-time synchronization between tabs
3. Testing drag-drop operations for cards and columns
4. Testing file uploads/downloads

## Architecture Overview

### LiveView Pattern

This application uses the **LiveView pattern** where:
- **Server maintains state**: All board data lives on the server
- **WebSocket sync**: Changes are pushed to all connected clients via WebSocket
- **Minimal JavaScript**: Only for interactions that can't be done server-side (drag-drop, file uploads)
- **HTML over the wire**: Server sends HTML diffs, not JSON

**Critical concept**: Each WebSocket connection gets its own `SimpleKanbanModal` instance, but they all share `globalBoards` state through mutex-protected access. When one instance updates state, it calls `updateGlobalState()` which broadcasts to all other connected instances.

### File Structure

```
.
├── main.go                      # Entry point, Echo setup, REST API endpoints
├── simple_kanban_modal.go       # Main component, data structures, initialization
├── event_handlers.go            # All WebSocket event handlers (MoveCard, EditCard, etc.)
├── helper_functions.go          # View helpers and utility functions
├── assets/                      # Client-side JavaScript and CSS
│   ├── kanban.js               # Tab navigation, column drag-drop
│   ├── upload.js               # File upload/download via REST API
│   ├── simple-richeditor.js    # Rich text editor component
│   ├── kanban.css              # Styles and animations
│   └── live.js                 # LiveView WebSocket client (from framework)
├── kanban_data/                # JSON storage for board data
│   ├── default.json            # Default board
│   ├── *.json                  # Other boards
│   └── archived/               # Archived boards
└── attachments/                # File uploads organized by board/card
    └── {board_id}/{card_id}/   # Attachment storage structure
```

### Key Components

**1. SimpleKanbanModal** (simple_kanban_modal.go)
- Main LiveView component
- Embeds `liveview.ComponentDriver[*SimpleKanbanModal]` for WebSocket handling
- Contains board state: Columns, Cards, modal state, form fields
- Each WebSocket connection gets one instance

**2. Global State Synchronization**
```go
var (
    globalMutex      sync.RWMutex              // Protects globalBoards
    globalBoards     map[string]*KanbanBoardData
    activeBoards     []*SimpleKanbanModal      // All connected instances
    activeMutex      sync.Mutex
    currentBoardName string
)
```

**3. Event Handlers** (event_handlers.go)
All user interactions are handled through named event handlers:
- `MoveCard`: Card drag-drop between columns
- `EditCard`, `AddCard`: Open modal for card operations
- `SaveModal`: Process form submission and update state
- `ReorderColumns`: Handle column drag-drop reordering
- `UploadFiles`, `RemoveAttachment`: File management
- `AddTag`, `RemoveTag`: Tag management
- `AddChecklistItem`, `ToggleChecklistItem`: Checklist operations
- `SwitchBoard`, `CreateBoard`, `ArchiveBoard`: Board management

### Data Persistence

**Storage format**: JSON files in `kanban_data/` directory
- Each board is a separate `.json` file
- Structure: `{"columns": [...], "cards": [...]}`
- Saved via `saveBoard()` after every state change
- Loaded via `loadBoard()` on initialization and board switch

**Board switching**: When switching boards:
1. Current board is saved to JSON
2. New board is loaded from JSON (or created if doesn't exist)
3. Global state is updated
4. All connected clients are notified and re-render

### Hybrid Architecture: LiveView + JavaScript

**Problem solved**: LiveView WebSocket updates replace the entire DOM, which destroys JavaScript event listeners and state.

**Solution**: Use `AfterCode` and `HeadCode` in PageControl to inject persistent JavaScript:
```go
AfterCode: `<script src="/assets/kanban.js"></script>
           <script src="/assets/upload.js"></script>`
HeadCode: `<link rel="stylesheet" href="/assets/kanban.css">`
```

These scripts are injected once and persist across WebSocket updates, enabling:
- Tab navigation in modal (kanban.js)
- Column drag-drop with visual feedback (kanban.js)
- File upload with drag-drop and progress (upload.js)
- Rich text editor (simple-richeditor.js)

**JavaScript communicates back** via `triggerServerEvent()`:
```javascript
triggerServerEvent(componentId, 'EventName', data);
```

### File Upload/Download System

**Architecture decision**: File operations use REST API, not WebSocket
- **Why**: WebSocket has payload size limits and is inefficient for binary data
- **Upload**: POST `/api/upload/:board/:card` with multipart form
- **Download**: GET `/api/download/:board/:card/:filename`

**Storage**: `attachments/{board_id}/{card_id}/{filename}`
- Filename format: `attach_{timestamp}_{original_name}`
- Max file size: 5MB (hardcoded in main.go:112)

**Flow**:
1. User drops files in upload.js
2. JavaScript POSTs to REST API
3. API saves files and returns metadata
4. JavaScript triggers WebSocket event `RefreshAttachments`
5. Server reloads card data and broadcasts update

### Data Structures

**KanbanCard** key fields:
- `ID`, `Title`, `Description` (HTML from RichEditor)
- `ColumnID`: Which column the card belongs to
- `Priority`: "low", "medium", "high"
- `Points`: Story points (0-100)
- `DueDate`: *time.Time (can be nil)
- `Tags`: []string (max 10 tags)
- `Attachments`: []Attachment (file metadata)
- `Links`: []ExternalLink (external URLs)
- `Checklist`: []ChecklistItem (todo items with checkbox state)

**KanbanColumn** key fields:
- `ID`, `Title`, `Color` (hex color for header)
- `Order`: Display order (lower = left)

### Rich Text Editor

**Component**: `components.RichEditor` (from go-echo-live-view)
- Used for card descriptions
- Stores HTML in `card.Description`
- JavaScript component: `simple-richeditor.js`
- Initialized via `EvalScript()` after modal renders
- Content synced via hidden input that triggers `UpdateFormField`

**Important**: Editor must be initialized after modal DOM is rendered:
```go
k.ComponentDriver.EvalScript(fmt.Sprintf(`
    setTimeout(function() {
        if (window.initRichEditor) {
            initRichEditor('%s');
            setRichEditorContent('%s');
        }
    }, 100);
`, k.IdComponent, escapeJSString(k.FormCardDesc)))
```

### State Update Flow

When a user makes a change:
1. Browser triggers event via WebSocket or REST API
2. Event handler modifies local state
3. Handler calls `updateGlobalState(columns, cards)`
4. This function:
   - Acquires `globalMutex`
   - Updates `globalBoards[boardName]`
   - Saves to JSON
   - Iterates through `activeBoards` and updates each instance
   - Each instance calls `Commit()` to push HTML diff to its client
5. All connected users see the change instantly

### Common Patterns

**Opening a modal**:
```go
k.ShowModal = true
k.ModalType = "edit_card" // or "add_card", "edit_column", etc.
k.ModalTitle = "Edit Card"
// Populate k.FormCard* fields
k.Commit()
```

**Saving changes**:
```go
// Update cards slice
updatedCards := make([]KanbanCard, len(k.Cards))
copy(updatedCards, k.Cards)
// ... modify updatedCards ...
k.updateGlobalState(k.Columns, updatedCards)
// No need to call k.Commit() - updateGlobalState does it
```

**Evaluating JavaScript**:
```go
k.ComponentDriver.EvalScript(`console.log("Hello from server");`)
```

## Important Technical Notes

### Concurrency
- Always use `globalMutex.Lock()` / `globalMutex.RLock()` when accessing `globalBoards`
- Use `activeMutex.Lock()` when modifying `activeBoards` slice
- The `updateGlobalState()` helper handles all locking correctly

### Adding New Features

**New card field**:
1. Add to `KanbanCard` struct in simple_kanban_modal.go
2. Add to form fields (`FormCard*` in SimpleKanbanModal)
3. Update `EditCard()` to populate form field
4. Update `saveCard()` to save form field to card
5. Update template in `MainView()` to display/edit field

**New event handler**:
1. Add method to SimpleKanbanModal: `func (k *SimpleKanbanModal) MyEvent(data interface{})`
2. Register in `NewSimpleKanbanModal()`: `board.On("MyEvent", board.MyEvent)`
3. Trigger from JavaScript: `triggerServerEvent(componentId, 'MyEvent', data)`

### Performance Considerations

- Board JSON saves on every change (acceptable for small boards, may need optimization for 1000+ cards)
- WebSocket broadcasts to all users on every change (LiveView sends minimal HTML diffs)
- No pagination implemented (all cards loaded at once)
- File attachments limited to 5MB per file

### Known Limitations

- No user authentication (all users see all boards)
- No PostgreSQL support yet (JSON only) - planned for Q3 2025
- Not responsive on mobile (planned)
- No undo/redo functionality
- No search/filter features yet

## Key Files to Modify

**Adding board features**: simple_kanban_modal.go (data structures) + event_handlers.go (logic)
**Modifying UI**: simple_kanban_modal.go `MainView()` method (returns HTML template)
**Client interactions**: assets/kanban.js, assets/upload.js
**Styling**: assets/kanban.css

## Troubleshooting

**Cards not updating across clients**: Check that event handler calls `updateGlobalState()` not just `Commit()`

**JavaScript features broken after updates**: Ensure scripts are loaded via `AfterCode` not inline in templates

**File uploads failing**: Check directory permissions for `attachments/` directory

**Modal not closing**: Ensure `CloseModal` handler sets `k.ShowModal = false` and calls `Commit()`

**Rich editor content not saving**: Verify hidden input triggers `UpdateFormField` event with proper field name
