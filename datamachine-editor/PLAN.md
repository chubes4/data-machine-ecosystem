# Data Machine Editor - Implementation Plan

## Project Overview

**Purpose**: Build a new Data Machine extension plugin that provides AI-assisted content editing in the Gutenberg editor, leveraging Data Machine's universal AI infrastructure.

**Approach**: Build from scratch as a proper Data Machine extension, using WordSurf (`/Users/chubes/Developer/Plugins/wordsurf`) as a reference model but not migrating it.

**Status**: WordSurf will be archived as-is and remain available as a reference implementation and standalone plugin option.

---

## Key Architectural Decisions

### 1. Extension vs Standalone
**Decision**: Build as a Data Machine extension, NOT a standalone plugin

**Rationale**:
- Leverage mature Data Machine AI infrastructure (AIConversationLoop, ToolExecutor, RequestBuilder)
- Automatic access to Data Machine's global tools (google_search, local_search, web_fetch, wordpress_post_reader)
- Unified AI provider management (no duplicate settings)
- Filter-based extensibility following Data Machine patterns
- Reduced maintenance burden
- Ecosystem integration

### 2. Dependency Management
**Decision**: Require Data Machine core plugin, do NOT include ai-http-client separately

**Rationale**:
- Data Machine core already includes complete AI infrastructure
- No need for separate ai-http-client dependency
- Avoids duplication of AI provider systems
- Simplified dependency tree

### 3. AI Infrastructure
**Decision**: Use Data Machine's universal AI infrastructure, NOT custom implementation

**Components to Use**:
- `AIConversationLoop` - Multi-turn conversation execution
- `ToolExecutor` - Tool discovery and execution
- `RequestBuilder` - AI request construction with directive application
- `ConversationManager` - Message formatting utilities
- `ToolParameters` - Parameter building
- Existing directive system via filters

**Do NOT Create**:
- Custom AI orchestration classes
- Custom tool execution systems
- Custom provider management
- Custom streaming handlers (start simple with standard REST)

### 4. Tool Architecture
**Decision**: Register editor tools via `datamachine_editor_tools` filter, inherit global tools automatically

**Editor-Specific Tools** (4 tools):
1. `read_post` - Read WordPress post content
2. `edit_post` - Surgical content editing with search/replace
3. `write_to_post` - Complete content rewriting
4. `insert_content` - Insert content at specific location

**Inherited Global Tools** (from Data Machine core):
- `google_search` - Web search capability
- `local_search` - WordPress content search
- `web_fetch` - Web page content retrieval
- `wordpress_post_reader` - Single post analysis

### 5. REST API Design
**Decision**: Create `/datamachine/v1/editor` endpoint under Data Machine's unified namespace

**Endpoint Specifications**:
- Method: `POST`
- Permission: `edit_posts` capability (user-facing, NOT admin-only)
- Required Parameters:
  - `message` - User instruction
  - `post_id` - WordPress post being edited
- Optional Parameters:
  - `session_id` - Continue existing conversation
  - `provider` - Override AI provider
  - `model` - Override AI model

**Key Differences from Data Machine Chat**:
- **Chat endpoint** (`/datamachine/v1/chat`): Designed for workflow building and pipeline management (admin-only, `manage_options`)
- **Editor endpoint** (`/datamachine/v1/editor`): Designed for content editing (user-facing, `edit_posts`)
- Editor requires `post_id` for context
- Editor does NOT call Data Machine REST endpoints - it directly instantiates and uses core PHP classes
- No permission changes needed in Data Machine core

### 6. Session Management
**Decision**: Start simple without database persistence initially

**Rationale**:
- Focus on core editing functionality first
- Can add session persistence later if needed
- WordSurf used in-memory sessions successfully
- Reduces initial complexity

**Future Enhancement**: Could use `wp_datamachine_chat_sessions` table with editor-specific context

### 7. User Interface
**Decision**: Gutenberg sidebar panel with React components, using WordSurf's UX patterns as reference

**Components**:
- Sidebar panel integration
- Chat interface for natural language instructions
- Visual diff display for proposed changes
- Accept/reject workflow
- Custom diff block for Gutenberg

**Build System**:
- `@wordpress/scripts` for webpack build
- React 18
- Entry points: editor, diff-block

### 8. Settings Integration
**Decision**: Use Data Machine's existing settings system, no separate settings page

**Rationale**:
- AI provider/model selection handled by Data Machine core
- No duplicate configuration UI needed
- Users configure AI providers once in Data Machine settings
- Editor-specific settings (if any) can be added to DM settings later

---

## Architecture Comparison

### WordSurf (Standalone Reference)
```
WordSurf Plugin
├── Custom AI infrastructure
├── Custom tool system
├── Custom provider management
├── ai-http-client (git subtree)
├── Own settings page
└── Isolated from ecosystem
```

### Data Machine Editor (New Extension)
```
Data Machine Core (required dependency)
├── Universal AI infrastructure
│   ├── AIConversationLoop
│   ├── ToolExecutor
│   ├── RequestBuilder
│   └── ConversationManager
├── Global tools (google_search, local_search, web_fetch, wordpress_post_reader)
├── Provider management & settings
└── Directive system

Data Machine Editor Extension
├── /datamachine/v1/editor endpoint
├── EditorAgentDirective (system prompt)
├── Editor tools (read_post, edit_post, write_to_post, insert_content)
├── Gutenberg integration (sidebar, diff blocks)
└── edit_posts capability model
```

---

## Plugin Structure

```
datamachine-editor/
├── datamachine-editor.php          # Main plugin file with dependency check
├── composer.json                   # PSR-4 autoloading (no external deps)
├── package.json                    # React build dependencies
├── build.sh                        # Production build script
├── CLAUDE.md                       # Technical documentation
├── README.md                       # User documentation
└── inc/
    ├── Api/
    │   └── Editor/
    │       ├── Editor.php              # REST endpoint handler
    │       ├── EditorFilters.php       # Filter registration
    │       ├── EditorAgentDirective.php # System prompt for editor agent
    │       └── Tools/                  # Editor-specific tools
    │           ├── ReadPost.php
    │           ├── EditPost.php
    │           ├── WriteToPost.php
    │           └── InsertContent.php
    ├── Core/
    │   └── Admin/
    │       └── Editor/
    │           └── EditorInterface.php  # Gutenberg integration
    ├── Blocks/
    │   └── Diff/                       # Custom diff block
    │       ├── block.json
    │       └── index.js
    └── src/
        └── js/
            └── editor/                 # React components
                └── index.js
```

---

## Implementation Roadmap

### Phase 1: Foundation (Core Infrastructure)
1. Create main plugin file with dependency check
2. Set up PSR-4 autoloading (composer.json)
3. Create REST API endpoint (`/inc/Api/Editor/Editor.php`)
4. Integrate with Data Machine's AIConversationLoop
5. Create EditorAgentDirective for system prompt

### Phase 2: Editor Tools
1. Implement ReadPost tool
2. Implement EditPost tool
3. Implement WriteToPost tool
4. Implement InsertContent tool
5. Register tools via `datamachine_editor_tools` filter
6. Configure tool enablement for editor agent

### Phase 3: Gutenberg Integration
1. Create EditorInterface class
2. Enqueue editor scripts and styles
3. Register sidebar panel
4. Inject post context to JavaScript
5. Set up REST API authentication

### Phase 4: React Frontend
1. Set up webpack build with @wordpress/scripts
2. Create chat interface component
3. Implement message history display
4. Add REST API communication layer
5. Create diff visualization component
6. Build accept/reject workflow UI

### Phase 5: Custom Diff Block
1. Create block.json definition
2. Implement diff block rendering
3. Add before/after comparison display
4. Implement accept/reject buttons

### Phase 6: Build & Documentation
1. Create build.sh script
2. Write CLAUDE.md technical documentation
3. Write README.md user documentation
4. Test production build process

---

## Key Integration Points

### Data Machine Core Dependencies

**AI Infrastructure** (Directly instantiate PHP classes, do NOT call REST endpoints):
- `AIConversationLoop::execute()` - Multi-turn conversation execution
- `ToolExecutor::execute_tools()` - Tool discovery and execution
- `RequestBuilder::build()` - AI request construction with directives
- `ConversationManager` - Message formatting utilities

**Important**: Data Machine Editor does NOT call Data Machine REST API endpoints. Instead, it directly uses the core plugin's PHP classes. This allows:
- ✅ Editor to use `edit_posts` permission (user-facing)
- ✅ Core to maintain `manage_options` permission (admin-only)
- ✅ Clean separation: Chat for workflows, Editor for content
- ✅ No permission conflicts or core modifications needed

**Filter Registration Patterns**:
```php
// Register editor agent directive
add_filter('datamachine_agent_directives', function($request, $agent_type, $provider, $tools, $context) {
    if ($agent_type === 'editor') {
        // Inject editor-specific system prompt
    }
    return $request;
}, 10, 5);

// Register editor tools
add_filter('datamachine_editor_tools', function($tools, $handler_slug = null, $handler_config = []) {
    $tools['read_post'] = [...];
    $tools['edit_post'] = [...];
    $tools['write_to_post'] = [...];
    $tools['insert_content'] = [...];
    return $tools;
}, 10, 3);

// Enable editor tools for editor agent
add_filter('datamachine_tool_enabled', function($enabled, $tool_name, $tool_config, $context_id) {
    // Enable editor tools when agent_type === 'editor'
    return $enabled;
}, 10, 4);
```

**Global Tools** (Automatically available):
- No registration needed
- Inherited from Data Machine core
- Available to editor agent automatically

---

## Reference Implementation

**WordSurf Location**: `/Users/chubes/Developer/Plugins/wordsurf`

**Use WordSurf As Reference For**:
- Editor tool implementations (read, edit, write, insert patterns)
- Gutenberg sidebar panel integration
- React component structure for chat interface
- Diff visualization UX patterns
- Accept/reject workflow implementation
- Message history display

**Do NOT Copy From WordSurf**:
- AI infrastructure (use Data Machine's instead)
- Provider management (use Data Machine's instead)
- Tool registration system (use Data Machine filters instead)
- Settings page (use Data Machine settings instead)
- ai-http-client integration (not needed)

---

## Technical Requirements

### Dependencies
- **Required**: Data Machine core plugin v0.2.7+ (required for WordPressPublishHelper compatibility)
- **PHP**: 7.4+
- **WordPress**: 5.8+
- **Node.js**: 16+ (development only)

### Capabilities
- `edit_posts` - Required for all editor operations
- `manage_options` - NOT required (unlike Data Machine chat)

### Security
- WordPress nonce verification for all AJAX/REST requests
- Capability checks on every operation
- Content sanitization via WordPress functions
- REST API authentication (cookie or application password)

---

## Benefits Summary

✅ **Leverage Mature Infrastructure**: Use proven Data Machine AI components directly in PHP
✅ **Automatic Global Tools**: Inherit research tools without additional code
✅ **Unified Provider Management**: Single source of truth for AI configuration
✅ **Filter-Based Extensibility**: Follows established Data Machine patterns
✅ **Modern Dependency Management**: No git subtrees, clean composer setup
✅ **Ecosystem Integration**: Works seamlessly with other DM extensions
✅ **Consistent Architecture**: Follows Data Machine v0.2.7 standards
✅ **Reduced Maintenance**: Core AI infrastructure maintained centrally
✅ **Clean Separation**: WordSurf preserved as standalone reference
✅ **User-Facing Design**: edit_posts capability enables broader access
✅ **No Core Changes Required**: Data Machine core remains admin-only, no permission modifications needed
✅ **Clear Use Case Separation**: Chat endpoint for workflows, Editor endpoint for content editing

---

## Next Steps

1. Review this plan document
2. Implement Phase 1 (Foundation)
3. Test REST endpoint with Data Machine infrastructure
4. Iterate through remaining phases
5. Reference WordSurf implementation details as needed

---

*This plan represents the architectural foundation for Data Machine Editor. Implementation should follow Data Machine ecosystem patterns and leverage the universal AI infrastructure throughout.*
