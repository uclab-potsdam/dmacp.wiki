## General purpose
This page describes how the text content is transformed into JSON starting from the original metatags. It serves as a guide for whoever intends to adopt the same tagging synthax and logic, as well as for whoever wants to approach the problem of tagging and parsing unstructured text to obtain a structured and inter-operable dataset.

### JSON Structure
The JSON is nested according to the structure of the original text:

```
|– Paragraph Level
   |– Instance level
      | – Entity level
```

A blurb of text is relevant when is wrapped within a `<div>` with a unique id, in this case `EssayBody`. Paragraphs are blurb of texts contain within `<p></p>` tags, usually carrying a meaningful id such as `P1`, `P2`, etc. Each instance represents one part of the tagged text sitting between `<span></span>` and contained in one paragraph. Individual entities represent single temporal markers and hold precise information on their position both within time and discourse.