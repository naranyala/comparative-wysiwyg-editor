# Awesome Web WYSIWYG Editors

A feature-oriented catalog of major web editors and editing frameworks. Use it to select a web editor or collect interaction ideas for a **native rich-text editor**.

## Contents

- [Scope and terminology](#scope-and-terminology)
- [Editor comparison](#editor-comparison)
- [Feature inventory](#feature-inventory)
- [Editor profiles](#editor-profiles)
- [Specialized editors](#specialized-editors)
- [Native editor feature roadmap](#native-editor-feature-roadmap)
- [Implementation considerations](#implementation-considerations)
- [Evaluation protocol](#evaluation-protocol)
- [Contributing](#contributing)

## Scope and terminology

The focus is browser-based rich-text editing. A **ready-made editor** supplies a usable interface. A **headless framework** supplies editing primitives that an application connects to its own interface. A **block editor** treats content as movable blocks. Some products span multiple categories.

The feature inventory describes capabilities to investigate and adapt. Availability depends on version, configuration, plugins, and license. Profiles link to project documentation for verification. Native implementation ideas are recommendations, not claims that every project implements them.

## Editor comparison

| Project | Starting point | Document representation | Best starting question |
| --- | --- | --- | --- |
| [TinyMCE](https://www.tiny.cloud/) | Ready-made HTML editor | HTML | Do we need a familiar toolbar and plugins? |
| [CKEditor 5](https://ckeditor.com/ckeditor-5/) | Modular editor with UI | Internal model, HTML conversion | Do we need extensive authoring and review tools? |
| [Tiptap](https://tiptap.dev/) | Headless, ProseMirror-based | ProseMirror document / JSON | Do we need custom UI on a structured model? |
| [Lexical](https://lexical.dev/) | Extensible editor framework | Editor state / JSON | Do we want custom nodes and React integrations? |
| [Quill](https://quilljs.com/) | Editor with toolbar | Delta | Is a compact formatted-text surface sufficient? |
| [Froala](https://froala.com/wysiwyg-editor/) | Ready-made HTML editor | HTML | Is a commercial toolbar-based editor suitable? |
| [ProseMirror](https://prosemirror.net/) | Low-level toolkit | Schema-based document | Do we need control over schemas and transactions? |
| [Slate](https://docs.slatejs.org/) | React-oriented framework | JSON nodes | Do we need custom document behavior in React? |
| [BlockNote](https://www.blocknotejs.org/) | Block editor with UI | Block JSON / HTML | Do we want a block-based writing surface? |
| [Editor.js](https://editorjs.io/) | Block editor | Block JSON | Should each content block have its own tool? |
| [Milkdown](https://milkdown.dev/) | Markdown-oriented framework | Markdown / ProseMirror | Is Markdown the interchange format? |
| [Jodit](https://xdsoft.net/jodit/) | HTML editor | HTML | Do we need a conventional JavaScript editor? |

## Feature inventory

Use this inventory as a checklist when exploring demos. The examples are places to investigate each interaction. They are not a guarantee of availability in a particular edition.

| Feature area | Interactions to inspect | Example starting points |
| --- | --- | --- |
| Text formatting | Bold, italic, underline, strike, inline code, clear formatting | TinyMCE, CKEditor 5, Quill |
| Paragraphs | Heading levels, alignment, indentation, line spacing | TinyMCE, CKEditor 5 |
| Lists | Nested lists, numbered lists, task lists, keyboard indentation | CKEditor 5, Tiptap, BlockNote |
| Links | Insert, edit, unlink, preview, paste URL behavior | TinyMCE, Lexical, CKEditor 5 |
| Tables | Insert rows and columns, merge cells, resize, header cells | CKEditor 5, TinyMCE, Tiptap |
| Images | Upload, resize, captions, alternative text, alignment | CKEditor 5, TinyMCE |
| Blocks | Insert menu, drag handles, duplicate, move, convert block type | BlockNote, Editor.js, Tiptap |
| Code | Code blocks, language selection, syntax highlighting | Tiptap, Lexical, Milkdown |
| Mathematics | Inline and display equations, structured input | Tiptap extensions, [MathLive](https://mathlive.io/) |
| Clipboard | Paste from office apps, plain-text paste, copy across editors | CKEditor 5, TinyMCE |
| Navigation | Keyboard shortcuts, search and replace, document outline | CKEditor 5, TinyMCE |
| Review | Comments, suggestions, accept or reject changes | CKEditor 5 collaboration features |
| Collaboration | Shared cursors, presence, concurrent edits, reconnect | Tiptap collaboration, CKEditor 5 collaboration |
| Layout | Page breaks, print preview, page size and margins | CKEditor 5 pagination and export features |
| Accessibility | Keyboard traversal, visible focus, accessible toolbar labels | Evaluate each configured editor |

## Editor profiles

### TinyMCE

- **Explore** [Documentation](https://www.tiny.cloud/docs/) and [plugin list](https://www.tiny.cloud/docs/tinymce/latest/plugins/).
- **Extract** Toolbar grouping, contextual controls, dialogs, table commands, and paste workflows.
- **Native inspiration** Use a command registry shared by menus, shortcuts, and toolbar buttons. Show the active formatting state for the selection.
- **Check** Plugin licensing and the HTML produced by the chosen configuration.

### CKEditor 5

- **Explore** [Feature digest](https://ckeditor.com/docs/ckeditor5/latest/features/feature-digest.html).
- **Extract** Contextual image and table controls, document outline, review suggestions, and collaborative workflows.
- **Native inspiration** Represent suggestions as reviewable changes with explicit accept and reject actions. Keep comments anchored as the document changes.
- **Check** Which features require separate commercial licenses or services.

### Tiptap

- **Explore** [Editor documentation](https://tiptap.dev/docs/editor/getting-started/overview) and [extensions](https://tiptap.dev/docs/editor/extensions/overview).
- **Extract** Extension composition, command chains, input rules, and custom node views.
- **Native inspiration** Separate document commands from their visual controls. Let extensions register commands and supported node types.
- **Check** UI ownership and the distinction between editor extensions and hosted services.

### Lexical

- **Explore** [Introduction](https://lexical.dev/docs/intro).
- **Extract** Editor state updates, custom nodes, selection handling, and plugin composition.
- **Native inspiration** Model edits as transactions with explicit state updates and predictable undo boundaries.
- **Check** Serialization and custom node migration requirements.

### Quill

- **Explore** [Documentation](https://quilljs.com/docs/quickstart) and [Delta format](https://quilljs.com/docs/delta).
- **Extract** Format controls, content restrictions, and operation-based changes.
- **Native inspiration** Define a small set of formatting operations that can be applied consistently through keyboard and UI commands.
- **Check** Custom embeds and conversion fidelity when exchanging HTML.

### BlockNote and Editor.js

- **Explore** [BlockNote documentation](https://www.blocknotejs.org/docs) and [Editor.js documentation](https://editorjs.io/).
- **Extract** Block insertion, contextual menus, and block-specific editing tools.
- **Native inspiration** Give blocks stable identifiers and provide keyboard alternatives to drag-and-drop.
- **Check** Nested blocks, selection across blocks, and clipboard behavior.

### ProseMirror and Slate

- **Explore** [ProseMirror guide](https://prosemirror.net/docs/guide/) and [Slate concepts](https://docs.slatejs.org/concepts).
- **Extract** Schemas or node constraints, transforms, selection, and normalization.
- **Native inspiration** Validate document structure after commands and preserve selection through edits.
- **Check** How normalization interacts with undo and custom content.

### Froala, Jodit, and Milkdown

- **Explore** [Froala docs](https://froala.com/wysiwyg-editor/docs/), [Jodit docs](https://xdsoft.net/jodit/docs/), and [Milkdown docs](https://milkdown.dev/docs).
- **Extract** Traditional toolbar workflows from Froala and Jodit, and Markdown-oriented editing from Milkdown.
- **Native inspiration** Offer source-aware shortcuts where useful and make formatting conversion predictable.
- **Check** Supported syntax, licensing, and loss of unsupported formatting during conversion.

## Specialized editors

These adjacent tools offer interaction patterns for particular native editor modes.

| Tool | Domain | Pattern to study |
| --- | --- | --- |
| [GrapesJS](https://grapesjs.com/docs/) | Visual page building | Component selection, layers, property panels |
| [Puck](https://puckeditor.com/docs) | Visual page composition | Registered components and configurable properties |
| [WordPress block editor](https://wordpress.org/documentation/article/wordpress-block-editor/) | CMS authoring | Block inserter, list view, contextual toolbar |
| [MathLive](https://mathlive.io/) | Math input | Structured equation entry and virtual keyboard |
| [Typora](https://typora.io/) | Markdown writing | Inline rendering and source-aware typing |

## Native editor feature roadmap

Priorities below assume a general-purpose rich-text editor. Adjust them for the target audience and document format.

| Priority | Feature | Acceptance criterion |
| --- | --- | --- |
| P0 | Selection and caret | Mouse and keyboard selection remain stable through edits |
| P0 | Basic formatting | Commands apply to selected text and reflect active state |
| P0 | Undo and redo | Typing and formatting undo in sensible groups |
| P0 | Clipboard | Paste plain text and formatted text with predictable results |
| P0 | Save and reopen | Supported formatting survives a round trip |
| P0 | Accessibility | Core commands work with keyboard and assistive technology |
| P1 | Lists and headings | Nesting, splitting, and keyboard navigation work consistently |
| P1 | Links and images | Users can edit metadata and provide alternative text |
| P1 | Tables | Users can navigate cells and modify rows and columns |
| P1 | Search and outline | Users can locate text and navigate headings |
| P2 | Block controls | Users can move, insert, and convert blocks using keyboard or pointer |
| P2 | Review | Comments and suggestions survive surrounding edits |
| P2 | Collaboration | Concurrent edits converge and reconnect behavior is defined |
| P2 | Pagination | Page boundaries and print output follow documented layout rules |

## Implementation considerations

| Decision | Questions to resolve |
| --- | --- |
| Document model | Is the source of truth attributed text, a tree of nodes, or another structure? |
| Serialization | Which formats are lossless? How are schema versions migrated? |
| Commands | Can menus, shortcuts, and automation invoke the same operation? |
| Selection | How are positions mapped across insertions, deletions, and structural changes? |
| History | Which edits are grouped? How do external changes affect undo? |
| Rendering | How are layout, bidirectional text, and input method composition handled? |
| Clipboard | Which formats are accepted, normalized, and exported? |
| Collaboration | Is shared editing required? How are conflicts and offline edits handled? |

## Evaluation protocol

1. Record the editor version, configuration, platform, and enabled extensions.
2. Create a sample with headings, nested lists, tables, images, links, code, and multilingual text.
3. Test typing, selection, keyboard navigation, undo, redo, and paste from an office document.
4. Save, reopen, export, and import the sample. Record formatting or structure lost at each step.
5. Test screen reader navigation and input methods on the target platforms.
6. Record the feature source, licensing requirements, and implementation effort for each candidate.

## Contributing

Open an issue or pull request with an official documentation link, the feature observed, and a concrete native-editor use case. Include the version or edition when relevant. Distinguish built-in features from extensions and paid services.

*This catalog is a qualitative guide. Verify current capabilities and license terms before adoption.*
