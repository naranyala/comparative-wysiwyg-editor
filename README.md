# Awesome WYSIWYG Editors

A curated catalog of **What You See Is What You Get** editors, from embeddable web components to desktop publishing applications. Compare tools by the content they produce, how you integrate them, and where they run.

## Contents

- [Choose a category](#choose-a-category)
- [Web rich-text editors](#web-rich-text-editors)
- [Visual website and page builders](#visual-website-and-page-builders)
- [Document editors](#document-editors)
- [Desktop publishing](#desktop-publishing)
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

## Visual website and page builders

| Tool | Type | Good fit | Considerations |
| --- | --- | --- | --- |
| [GrapesJS](https://grapesjs.com/) | Embeddable visual builder | Drag-and-drop HTML/CSS templates | Requires integration and component configuration |
| [Webflow](https://webflow.com/) | Hosted visual web design | Responsive sites and CMS content | Evaluate hosting and export requirements |
| [WordPress block editor](https://wordpress.org/documentation/article/wordpress-block-editor/) | CMS block editor | Publishing pages and posts | Extensibility follows WordPress conventions |
| [Gutenberg](https://github.com/WordPress/gutenberg) | Open-source block editor project | Developing custom WordPress blocks | Requires familiarity with the block APIs |
| [Wix Studio](https://www.wix.com/studio) | Hosted visual site builder | Agency and responsive site workflows | Platform-specific publishing workflow |
| [Framer](https://www.framer.com/) | Hosted visual site builder | Design-led sites and interactions | Evaluate CMS and deployment needs |

## Document editors

| Tool | Platform | Native or common formats | Good fit |
| --- | --- | --- | --- |
| [Microsoft Word](https://www.microsoft.com/microsoft-365/word) | Desktop, web, mobile | DOCX, PDF export | Office documents and review workflows |
| [Google Docs](https://www.google.com/docs/about/) | Web, mobile | Cloud documents, DOCX/PDF export | Shared writing and commenting |
| [LibreOffice Writer](https://www.libreoffice.org/discover/writer/) | Windows, macOS, Linux | ODT, DOCX, PDF export | Open-source offline word processing |
| [ONLYOFFICE Docs](https://www.onlyoffice.com/office-suite.aspx) | Web, desktop, mobile | DOCX, PDF and other office formats | Office editing and collaboration |
| [Apple Pages](https://www.apple.com/pages/) | macOS, iOS, web | Pages, DOCX/PDF export | Apple ecosystem documents |

## Desktop publishing

| Tool | Platform | Good fit | Considerations |
| --- | --- | --- | --- |
| [Adobe InDesign](https://www.adobe.com/products/indesign.html) | Windows, macOS | Books, magazines, print layout | Subscription software |
| [Scribus](https://www.scribus.net/) | Windows, macOS, Linux | Open-source page layout and PDF production | Layout workflow has a learning curve |
| [QuarkXPress](https://www.quark.com/) | Windows, macOS | Long-form and print publishing | Commercial software |
| [Affinity Publisher](https://affinity.serif.com/publisher/) | Windows, macOS, iPad | Page design and print layout | Verify current availability and licensing |

## Evaluation checklist

- **Output:** Inspect actual HTML, JSON, or exported documents with your own sample content.
- **Editing:** Test paste from office apps, tables, images, undo, and keyboard navigation.
- **Accessibility:** Check keyboard-only operation, screen reader labels, and focus handling.
- **Collaboration:** Confirm whether real-time editing, comments, and history are included or require additional services.
- **Deployment:** Check hosting, offline needs, framework compatibility, and maintenance effort.
- **Licensing:** Review the current license and pricing for the exact package and features you intend to use.

## Contributing

Suggestions and corrections are welcome through issues or pull requests. Include the official project link, category, content format, and a concise explanation of its fit. Keep comparisons factual and flag paid features where relevant.

*This catalog is a starting point, not a feature benchmark. Product capabilities and terms can change.*
