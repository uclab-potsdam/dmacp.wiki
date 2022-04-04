# Draft

## General purpose
This page describes how the text content is transformed into JSON starting from the original metatags. It serves as a guide for whoever intends to adopt the same tagging synthax and logic, as well as for whoever wants to approach the problem of tagging and parsing unstructured text to obtain a structured and inter-operable dataset.

***

### JSON Structure
The JSON is nested according to the structure of the original text:

```
|– Paragraph Level
    | – Entity level
```

A blurb of text is relevant when is wrapped within a `<div>` with a unique id, in this case `EssayBody`. Paragraphs are blurb of texts contain within `<p></p>` tags, usually carrying a meaningful id such as `P1`, `P2`, etc. Individual entities represent single temporal markers and hold precise information on their position both within time and discourse.

The output data will look something like:
```
{
  {
    "paragraphNumber": 1,
    "entities": [{...}, {...}, {...}]
  }, {...}, {...}
},
```

***

### Properties of the data
On a paragraph level: 
- paragraphNumber: Int | Indicates in which paragraph we are currently in
- instances: Array | contains individual entities

On the entities level:
- resource: String | Unique identifier for the entity
- entityType: String | Indicates if entity is an interval or an instant
- targets: Array | contains string identifiers of entities targeted by this entity
- targetedBy: Array | contains string identifiers of entities that target this entity
- textLabel: String | can be a custom label specified in the metatags or the content of the `<span>`.
- childrenEntities: Array
