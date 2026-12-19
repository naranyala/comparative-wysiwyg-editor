# Awesome WYSIWYG Editors

> A comparative field guide for choosing visual editing software and components.

A curated catalog of **What You See Is What You Get** editors, from embeddable web components to desktop publishing applications. Compare tools by the content they produce, how you integrate them, and where they run.

## Contents

- [Choose a category](#choose-a-category)
- [Web rich-text editors](#web-rich-text-editors)
- [Visual website and page builders](#visual-website-and-page-builders)
- [Document editors](#document-editors)
- [Desktop publishing](#desktop-publishing)
- [Markdown and technical writing](#markdown-and-technical-writing)
- [Email design](#email-design)
- [Design and prototyping](#design-and-prototyping)
- [Math and scientific writing](#math-and-scientific-writing)
- [Architecture and storage](#architecture-and-storage)
- [Evaluation checklist](#evaluation-checklist)
- [Contributing](#contributing)

## Choose a category

| Goal | Start with | Typical output |
| --- | --- | --- |
| Add formatted text to an application | [Web rich-text editors](#web-rich-text-editors) | HTML or structured JSON |
| Let users arrange web page blocks | [Visual builders](#visual-website-and-page-builders) | HTML/CSS or builder project data |
| Write and collaborate on documents | [Document editors](#document-editors) | DOCX, ODT or cloud documents |
| Design print-ready pages | [Desktop publishing](#desktop-publishing) | PDF and native project files |

WYSIWYG fidelity depends on the output medium. A browser preview may differ from a printed page or an email client.

## Web rich-text editors

Libraries for embedding editing in your own application. The integration column describes the starting point, and the trade-off is a practical consideration to evaluate.

| Editor | Integration | Content model | Good fit | Considerations |
| --- | --- | --- | --- | --- |
| [TinyMCE](https://www.tiny.cloud/) | JavaScript, framework integrations | HTML | Ready-made toolbar and plugins | Some features require a commercial plan |
| [CKEditor 5](https://ckeditor.com/ckeditor-5/) | JavaScript, framework integrations | Model converted to HTML | Rich authoring and collaboration features | Check licensing and paid feature requirements |
| [Tiptap](https://tiptap.dev/) | Headless, built on ProseMirror | ProseMirror JSON / HTML | Custom editing interfaces | Build or adopt a UI; some services are paid |
| [Lexical](https://lexical.dev/) | Framework-agnostic core, React bindings | Editor state / JSON | Custom React editing experiences | Assemble plugins and interface |
| [Quill](https://quilljs.com/) | JavaScript | Delta | Lightweight rich text with a defined data format | Custom content may require custom blots |
| [Froala](https://froala.com/wysiwyg-editor/) | JavaScript, framework integrations | HTML | Polished HTML authoring UI | Commercial licensing |
| [Jodit](https://xdsoft.net/jodit/) | JavaScript | HTML | Traditional HTML editor | Check plugin support for your stack |
| [Slate](https://docs.slatejs.org/) | React-oriented framework | JSON nodes | Highly customized document structures | More UI and behavior to implement |
| [ProseMirror](https://prosemirror.net/) | Modular JavaScript toolkit | Schema-based document | Custom schemas and editing behavior | Lower-level APIs require more assembly |
| [Editor.js](https://editorjs.io/) | JavaScript, block tools | Block JSON | Block-based article editors | Inline formatting and block tools differ from traditional editors |


| [SunEditor](https://github.com/JiHong88/suneditor) | JavaScript | HTML | Compact toolbar-based editing | Review plugin and framework integration needs |
| [Summernote](https://summernote.org/) | JavaScript / jQuery | HTML | Simple embedded editing | Existing jQuery dependency |
| [Trumbowyg](https://alex-d.github.io/Trumbowyg/) | JavaScript / jQuery | HTML | Lightweight toolbar editing | Smaller core; evaluate plugins |
| [pell](https://github.com/jaredreich/pell) | Vanilla JavaScript | HTML | Minimal rich-text UI | Limited built-in functionality |
| [BlockNote](https://www.blocknotejs.org/) | React-oriented block editor | Block JSON / HTML | Notion-style editing | Review platform and customization needs |
| [Milkdown](https://milkdown.dev/) | Plugin framework on ProseMirror | Markdown / document model | Visual Markdown editing | Compose plugins and UI |
| [Remirror](https://www.remirror.io/) | ProseMirror toolkit, React bindings | JSON / HTML | Custom rich-text experiences | Requires extension configuration |
| [Novel](https://novel.sh/) | React / Tiptap-based components | JSON / HTML | Block editing with customizable UI | Review component maturity and dependencies |
| [Toast UI Editor](https://ui.toast.com/tui-editor) | JavaScript | Markdown / HTML | Markdown and visual editing modes | Test conversion fidelity |

## Visual website and page builders

| Tool | Type | Good fit | Considerations |
| --- | --- | --- | --- |
| [GrapesJS](https://grapesjs.com/) | Embeddable visual builder | Drag-and-drop HTML/CSS templates | Requires integration and component configuration |
| [Webflow](https://webflow.com/) | Hosted visual web design | Responsive sites and CMS content | Evaluate hosting and export requirements |
| [WordPress block editor](https://wordpress.org/documentation/article/wordpress-block-editor/) | CMS block editor | Publishing pages and posts | Extensibility follows WordPress conventions |
| [Gutenberg](https://github.com/WordPress/gutenberg) | Open-source block editor project | Developing custom WordPress blocks | Requires familiarity with the block APIs |
| [Wix Studio](https://www.wix.com/studio) | Hosted visual site builder | Agency and responsive site workflows | Platform-specific publishing workflow |
| [Framer](https://www.framer.com/) | Hosted visual site builder | Design-led sites and interactions | Evaluate CMS and deployment needs |

| [Builder.io](https://www.builder.io/) | Visual CMS | Visual content composition | Evaluate SDK and hosting model |
| [Craft.js](https://craft.js.org/) | React framework | Custom drag-and-drop editors | Supply your own components and UI |
| [Puck](https://puckeditor.com/) | React visual editor | Editing pages with registered components | Define component schemas |
| [Silex](https://www.silex.me/) | Open-source website builder | Visual site creation | Review deployment workflow |
| [Webstudio](https://webstudio.is/) | Visual web builder | Responsive web layouts | Evaluate publishing options |
| [Drupal Layout Builder](https://www.drupal.org/docs/core-modules-and-themes/core-modules/layout-builder-module) | CMS module | Layouts within Drupal | Requires Drupal setup |

## Document editors

| Tool | Platform | Native or common formats | Good fit |
| --- | --- | --- | --- |
| [Microsoft Word](https://www.microsoft.com/microsoft-365/word) | Desktop, web, mobile | DOCX, PDF export | Office documents and review workflows |
| [Google Docs](https://www.google.com/docs/about/) | Web, mobile | Cloud documents, DOCX/PDF export | Shared writing and commenting |
| [LibreOffice Writer](https://www.libreoffice.org/discover/writer/) | Windows, macOS, Linux | ODT, DOCX, PDF export | Open-source offline word processing |
| [ONLYOFFICE Docs](https://www.onlyoffice.com/office-suite.aspx) | Web, desktop, mobile | DOCX, PDF and other office formats | Office editing and collaboration |
| [Apple Pages](https://www.apple.com/pages/) | macOS, iOS, web | Pages, DOCX/PDF export | Apple ecosystem documents |

| [Apache OpenOffice Writer](https://www.openoffice.org/product/writer.html) | Windows, macOS, Linux | ODT, DOC, PDF export | Offline office writing |
| [Zoho Writer](https://www.zoho.com/writer/) | Web, mobile | Cloud documents, DOCX/PDF | Collaborative documents |
| [Collabora Online](https://www.collaboraonline.com/) | Web | ODF and office formats | Self-hosted office integration |
| [Etherpad](https://etherpad.org/) | Web, self-hosted | Shared text, HTML export | Lightweight simultaneous editing |
| [ONLYOFFICE Document Editor](https://www.onlyoffice.com/document-editor.aspx) | Web, desktop | DOCX and office formats | Office-style document editing |

## Desktop publishing

| Tool | Platform | Good fit | Considerations |
| --- | --- | --- | --- |
| [Adobe InDesign](https://www.adobe.com/products/indesign.html) | Windows, macOS | Books, magazines, print layout | Subscription software |
| [Scribus](https://www.scribus.net/) | Windows, macOS, Linux | Open-source page layout and PDF production | Layout workflow has a learning curve |
| [QuarkXPress](https://www.quark.com/) | Windows, macOS | Long-form and print publishing | Commercial software |
| [Affinity Publisher](https://affinity.serif.com/publisher/) | Windows, macOS, iPad | Page design and print layout | Verify current availability and licensing |

## Markdown and technical writing

These tools combine rendered text with source editing or live preview. Markdown dialects and embedded content vary.

| Tool | Platform | Approach | Good fit |
| --- | --- | --- | --- |
| [Typora](https://typora.io/) | Windows, macOS, Linux | Live rendered Markdown | Distraction-free writing |
| [MarkText](https://github.com/marktext/marktext) | Windows, macOS, Linux | Visual Markdown | Local Markdown documents |
| [Obsidian](https://obsidian.md/) | Desktop, mobile | Markdown with live preview | Linked personal notes |
| [Zettlr](https://www.zettlr.com/) | Windows, macOS, Linux | Markdown with visual formatting | Academic writing |
| [HackMD](https://hackmd.io/) | Web | Markdown with live preview | Shared technical notes |
| [StackEdit](https://stackedit.io/) | Web | Markdown and preview | Browser-based writing |

## Email design

| Tool | Type | Good fit | Considerations |
| --- | --- | --- | --- |
| [Unlayer](https://unlayer.com/) | Embedded drag-and-drop builder | In-app email designers | Check plan limits and export options |
| [GrapesJS MJML](https://github.com/GrapesJS/mjml) | Builder integration | MJML-based email templates | Validate rendered email in target clients |
| [Mosaico](https://mosaico.io/) | Open-source template editor | Template-based newsletters | Custom templates require preparation |
| [BEE](https://beefree.io/) | Email builder and SDK | Visual email creation | Review product and SDK terms |
| [Stripo](https://stripo.email/) | Hosted email designer | Campaign design | Check export and integration options |

## Design and prototyping

| Tool | Platform | Good fit | Output |
| --- | --- | --- | --- |
| [Figma](https://www.figma.com/) | Web, desktop | Interface design and prototypes | Design files, assets |
| [Penpot](https://penpot.app/) | Web, self-hosted option | Collaborative interface design | Design files, assets |
| [Inkscape](https://inkscape.org/) | Windows, macOS, Linux | Vector illustration | SVG |
| [LibreOffice Draw](https://www.libreoffice.org/discover/draw/) | Windows, macOS, Linux | Diagrams and drawings | ODG, PDF |

## Math and scientific writing

| Tool | Type | Good fit | Output |
| --- | --- | --- | --- |
| [MathLive](https://mathlive.io/) | Web math component | Embedded equation entry | LaTeX, MathML |
| [LyX](https://www.lyx.org/) | Desktop structured document editor | LaTeX-based academic writing | LyX, LaTeX, PDF |
| [GNU TeXmacs](https://www.texmacs.org/) | Desktop scientific editor | Mathematical and scientific documents | TeXmacs, LaTeX, PDF |
| [MathType](https://www.wiris.com/en/mathtype/) | Equation editor | Equations in documents | Format depends on integration |

## Architecture and storage

| Model | Examples | Design questions |
| --- | --- | --- |
| HTML | TinyMCE, Froala | How will you preserve styles and sanitize untrusted markup? |
| Structured JSON | Lexical, Tiptap, Slate | How will you version schemas and migrate stored documents? |
| Operation format | Quill Delta | Will you store snapshots, changes, or both? |
| Markdown | Milkdown, Typora | Which dialect and extensions must round-trip? |
| Native document | Word, Writer | How accurately must imports and exports preserve layout? |

For collaborative editing, evaluate concurrent changes, offline recovery, permissions, history, and conflict handling. Test the actual integration and hosting plan.

## Evaluation checklist

- **Output:** Inspect actual HTML, JSON, or exported documents with your own sample content.
- **Editing:** Test paste from office apps, tables, images, undo, and keyboard navigation.
- **Accessibility:** Check keyboard-only operation, screen reader labels, and focus handling.
- **Collaboration:** Confirm whether real-time editing, comments, and history are included or require additional services.
- **Deployment:** Check hosting, offline needs, framework compatibility, and maintenance effort.
- **Licensing:** Review the current license and pricing for the exact package and features you intend to use.

### Suggested evaluation fixture

Use the same sample in each candidate. Include nested lists, merged table cells, links, images with alternative text, pasted office content, code, and non-Latin text. Save, reopen, export, and compare the result. Record the version, platform, configuration, and any paid add-ons tested.

### Decision guide

- **Fast integration:** Start with a toolbar-based editor such as TinyMCE or CKEditor 5.
- **Custom application UI:** Evaluate Tiptap, Lexical, Slate, or ProseMirror.
- **Block-oriented writing:** Compare BlockNote and Editor.js.
- **Visual page composition:** Evaluate GrapesJS, Puck, or a hosted site builder.
- **Offline documents:** Compare LibreOffice Writer and other desktop word processors.

## Contributing

Suggestions and corrections are welcome through issues or pull requests. Include the official project link, category, content format, and a concise explanation of its fit. Keep comparisons factual and flag paid features where relevant.

*This catalog is a starting point, not a feature benchmark. Product capabilities and terms can change.*
