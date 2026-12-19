# Awesome WYSIWYG Editors

A feature-oriented catalog of web editors, native controls, and editing frameworks. Use it to select a solution or design a **native rich-text editor**.

## Contents

- [Scope and terminology](#scope-and-terminology)
- [Editor comparison](#editor-comparison)
- [Feature inventory](#feature-inventory)
- [Documented feature examples](#documented-feature-examples)
- [Editor profiles](#editor-profiles)
- [Specialized editors](#specialized-editors)
- [Native solutions by language](#native-solutions-by-language)
- [Native editor feature roadmap](#native-editor-feature-roadmap)
- [Native interaction specifications](#native-interaction-specifications)
- [Implementation considerations](#implementation-considerations)
- [Evaluation protocol](#evaluation-protocol)
- [Contributing](#contributing)

## Scope and terminology

The focus is rich-text editing in web applications and native desktop or mobile applications. A **ready-made editor** supplies a usable interface. A **headless framework** supplies editing primitives that an application connects to its own interface. A **block editor** treats content as movable blocks. Some products span multiple categories.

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

| [Toast UI Editor](https://ui.toast.com/tui-editor) | Markdown and WYSIWYG modes | Markdown / HTML | Is switching between source and visual editing important? |
| [SunEditor](https://github.com/JiHong88/suneditor) | Toolbar-based HTML editor | HTML | Do we need a configurable conventional toolbar? |
| [Remirror](https://www.remirror.io/) | ProseMirror-based toolkit | ProseMirror document | Do we want extensions with React integration? |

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

## Documented feature examples

These examples link to specific documentation. They establish that a feature is documented, not that it is enabled by default or independently tested. Follow the links for version and edition details.

| Project | Documented feature | Native design takeaway |
| --- | --- | --- |
| [CKEditor 5](https://ckeditor.com/docs/ckeditor5/latest/features/feature-digest.html) | Feature catalog covering tables, review, pagination and more | Group optional capabilities by workflow and expose contextual controls |
| [TinyMCE](https://www.tiny.cloud/docs/tinymce/latest/plugins/) | Plugins for adding editing capabilities | Keep optional commands separate from the basic text surface |
| [Tiptap](https://tiptap.dev/docs/editor/extensions/tables) | Table commands for rows, columns, merged cells and headers | Define table operations independently of toolbar placement |
| [Tiptap](https://tiptap.dev/docs/editor/extensions/collaboration) | Shared editing and caret extensions with synchronization | Treat presence and document synchronization as separate concerns |
| [Quill](https://quilljs.com/docs/delta) | Delta representation of content and changes | Make edits explicit enough to inspect and replay |
| [ProseMirror](https://prosemirror.net/docs/guide/) | Schemas, states and transactions | Validate structural edits and map selection through changes |
| [Lexical](https://lexical.dev/docs/intro) | Editor state and extensible nodes | Separate document state from the controls that manipulate it |
| [BlockNote](https://www.blocknotejs.org/docs) | Block-oriented editing and customization | Offer insertion and movement commands at block boundaries |

### Feature coverage worksheet

Use this worksheet for a hands-on comparison. Mark each cell with **built-in**, **extension**, **service**, **custom**, **unsupported**, or **untested**. Record the exact version and evidence alongside the result.

| Capability | Evidence to collect | Native acceptance test |
| --- | --- | --- |
| Mixed formatting | Selection toolbar state and output | Select bold and plain text together, toggle bold, then undo |
| Lists | Nesting and split behavior | Indent an item, press Enter, then exit an empty list |
| Tables | Merge, split and keyboard navigation | Merge cells, insert a row, and navigate with Tab |
| Media | Upload, resizing and metadata | Insert an image with alternative text and reopen it |
| Clipboard | Plain text and rich paste | Paste a formatted table and compare structure after saving |
| Review | Comment anchors and suggestion states | Edit text around a comment, then resolve the thread |
| Collaboration | Concurrent edits and reconnect | Edit from two clients, disconnect one, reconnect and compare |
| Layout | Print preview and page breaks | Export a long document and inspect page boundaries |
| Accessibility | Focus order and announcements | Complete formatting and table navigation using a keyboard and screen reader |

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

## Native solutions by language

Here **native** means an editor embedded in a desktop or mobile application without requiring a browser-based editing surface. Some options use OS controls, while others use cross-platform toolkits that draw their own UI. A rich-text control supplies text editing primitives and may need toolbars, document commands, import/export, and review features built around it.

### Platform controls and toolkits

| Language | Platform / toolkit | Starting point | Model and features to study | Build or verify |
| --- | --- | --- | --- | --- |
| Swift / Objective-C | macOS, iOS | [TextKit](https://developer.apple.com/documentation/uikit/textkit), [NSTextView](https://developer.apple.com/documentation/appkit/nstextview), [UITextView](https://developer.apple.com/documentation/uikit/uitextview) | Attributed strings, text layout, selection, attachments | Add formatting commands and document persistence; check TextKit version behavior |
| C# / VB.NET | Windows, WPF | [RichTextBox](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/controls/richtextbox) | FlowDocument, paragraphs, runs, tables | Create toolbars and test serialization for required formats |
| C# / C++ | Windows, WinUI | [RichEditBox](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.controls.richeditbox) | Rich text editing and document commands | Check supported formats and Windows App SDK requirements |
| C++ | Qt desktop | [QTextEdit](https://doc.qt.io/qt-6/qtextedit.html), [QTextDocument](https://doc.qt.io/qt-6/qtextdocument.html) | Text blocks, formats, tables, HTML and Markdown conversion | Test the supported markup subset and build command UI |
| Python | Qt desktop | [PySide6 QTextEdit](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QTextEdit.html), [QTextDocument](https://doc.qt.io/qtforpython-6/PySide6/QtGui/QTextDocument.html) | Qt document model, selection, clipboard and formatting | Account for Qt distribution and licensing |
| Java | Swing | [JTextPane](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/JTextPane.html), [StyledDocument](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/text/StyledDocument.html) | Styled runs, paragraph attributes, document listeners | Add editor commands and choose a persistence format |
| Java / Kotlin | JavaFX desktop | [HTMLEditor](https://openjfx.io/javadoc/21/javafx.web/javafx/scene/web/HTMLEditor.html) | HTML editing with a built-in toolbar | Uses a web engine internally, so evaluate it separately if a browser engine is excluded |
| Kotlin / Java | Android | [EditText](https://developer.android.com/reference/android/widget/EditText), [Spannable](https://developer.android.com/reference/android/text/Spannable) | Span-based formatting, selection, input methods | Build rich-text commands and define a portable document model |
| C / C++ | GTK desktop | [GtkTextView](https://docs.gtk.org/gtk4/class.TextView.html), [GtkTextBuffer](https://docs.gtk.org/gtk4/class.TextBuffer.html) | Text tags, marks, buffers and embedded content | Add formatting controls and serialization |
| Python | GTK via GObject Introspection | [GtkTextView](https://docs.gtk.org/gtk4/class.TextView.html) | GTK buffers and tags exposed through bindings | Verify binding availability and packaging |

### Cross-platform frameworks and language bindings

| Language | Solution | Approach | Features to study and limitations |
| --- | --- | --- | --- |
| Dart | [AppFlowy Editor](https://github.com/AppFlowy-IO/appflowy-editor) | Flutter rich-text framework | Custom blocks, selection and editing UI; assess Flutter rendering and platform support |
| Dart | [Super Editor](https://supereditor.dev/) | Flutter document editor toolkit | Document nodes, selection and commands; assess extension and platform needs |
| Rust | [gtk4-rs](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/) | GTK bindings | Use TextView and TextBuffer for tagged text; add rich editing commands |
| Go | [gotk3](https://github.com/gotk3/gotk3) | GTK 3 bindings | Explore TextView and TextBuffer; verify binding coverage and GTK deployment |
| JavaScript / TypeScript | [Electron](https://www.electronjs.org/) with [Tiptap](https://tiptap.dev/) | Desktop shell with web editing surface | Reuse web commands and extensions; this uses a browser engine and is outside the strict native surface scope |

Bindings expose toolkit capabilities and do not automatically supply a full word processor. For languages without a mature standalone rich-text component, evaluate a toolkit binding or implement a document view over the platform text APIs.

### Choosing a native starting point

| Requirement | Starting point | Prototype to validate |
| --- | --- | --- |
| Apple platform integration | TextKit and text views | Format a selection, insert an attachment, undo and reopen |
| Windows desktop | WPF RichTextBox or WinUI RichEditBox | Apply paragraph styles and export the required format |
| Shared desktop UI | Qt QTextEdit or GTK TextView | Test platform input methods, clipboard and packaging |
| Mobile block editing | Flutter editor toolkit or platform text controls | Test selection across blocks, keyboard behavior and accessibility |
| Custom document semantics | Platform text primitives with an application-owned model | Map selection through edits and round-trip a nested document |

## Native interaction specifications

These are proposed behaviors for a native implementation. Adapt them to platform conventions and the document model.

### Selection and formatting

- Keep anchor and focus positions so forward and backward selections behave consistently.
- Show active, inactive and mixed formatting states. With an empty selection, apply formatting to subsequent typing.
- Route toolbar, menu and keyboard actions through the same command handler.
- Preserve the selection when a toolbar or formatting dialog receives focus.
- Group contiguous typing for undo and make a formatting action a separate undo step.

### Blocks and tables

- Offer heading, paragraph, list and quote commands with a keyboard path.
- Define Enter, Backspace and Tab behavior at block boundaries and within nested lists.
- For tables, expose row and column insertion, deletion, header toggles and cell merging where supported.
- After deleting a cell or block, place the caret in a predictable surviving location.
- Provide move up and move down commands alongside drag handles.

### Clipboard and import

- Prefer a supported rich format when pasting, with plain text as a fallback.
- Offer paste as plain text and document how unsupported formatting is handled.
- Normalize imported content into the document model and validate structure before insertion.
- Preserve meaningful links, list nesting and image descriptions where the destination supports them.
- Test copying content back out to another application.

### Review and collaboration

- Anchor comments to ranges and define what happens when the referenced text is deleted.
- Represent suggestions with author, status and accept or reject actions.
- Decide whether undo affects only local edits during shared sessions.
- Define reconnect behavior and test concurrent insertion, deletion and formatting.

### Accessibility and international input

- Expose control names, roles, states and focus through the platform accessibility API.
- Test keyboard-only access, screen reader announcements and high contrast themes.
- Test input method composition, combining characters, emoji and right-to-left text.
- Avoid treating a displayed character as a single byte or code unit when moving the caret.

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

### Example document model

The following illustrative JSON represents a small document. It is a design example and has no implied compatibility with a specific editor.

```json
{
  "schemaVersion": 1,
  "blocks": [
    {
      "id": "b1",
      "type": "paragraph",
      "runs": [
        { "text": "Hello ", "marks": [] },
        { "text": "world", "marks": ["bold"] }
      ]
    }
  ]
}
```

A richer model can add nested lists, table cells and media references. Keep selection and transient UI state separate from persisted content. Decide how unknown node types are preserved or reported during migration.

### Format and portability

| Format | Useful for | Important limitation |
| --- | --- | --- |
| HTML | Web publishing and rich clipboard interchange | Styles and supported elements vary across renderers |
| Markdown | Plain-text editing and version control | Complex tables, layout and annotations may lose information |
| Structured JSON | Application-owned document semantics | Requires schema versioning and import/export adapters |
| RTF | Rich-text exchange with desktop applications | Feature support varies by platform and application |
| DOCX | Office document exchange | Layout fidelity needs explicit import/export testing |
| PDF | Fixed-layout delivery | Editing and round-trip reconstruction are limited |

## Evaluation protocol

1. Record the editor version, configuration, platform, and enabled extensions.
2. Create a sample with headings, nested lists, tables, images, links, code, and multilingual text.
3. Test typing, selection, keyboard navigation, undo, redo, and paste from an office document.
4. Save, reopen, export, and import the sample. Record formatting or structure lost at each step.
5. Test screen reader navigation and input methods on the target platforms.
6. Record the feature source, licensing requirements, and implementation effort for each candidate.

### Regression cases

| Case | Expected result |
| --- | --- |
| Toggle bold over mixed text | Defined behavior is applied consistently and undo restores the original |
| Paste a nested list | Nesting is preserved or the conversion is clearly documented |
| Delete a selected table row | Document remains valid and caret moves to a surviving location |
| Compose text with an input method | Composition completes without duplicated or missing characters |
| Save and reopen | Supported document structure and formatting remain intact |
| Export to a less expressive format | Unsupported content is handled according to the documented conversion rules |
| Undo after a remote edit | Local history follows the collaboration policy without discarding remote work |

## Contributing

Open an issue or pull request with an official documentation link, the feature observed, and a concrete native-editor use case. Include the version or edition when relevant. Distinguish built-in features from extensions and paid services.

### Entry template

- **Project and source** Official project and feature documentation links.
- **Version and edition** Version, platform, enabled extensions and plan.
- **Observation** Steps to reproduce the interaction and its result.
- **Native adaptation** Proposed behavior and acceptance test.
- **Limitations** Known conversion, licensing or platform constraints.

*This catalog is a qualitative guide. Verify current capabilities and license terms before adoption.*
