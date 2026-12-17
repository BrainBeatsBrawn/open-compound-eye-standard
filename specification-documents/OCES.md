# The Open Compound Eye Standard

## A glTF Extension Definition Supporting Compound Eye Structures

## Introduction

To be written

## Proposed Compound Eye Extension

We propose a set of additional glTF primitives, implemented as extensions, that mirror the four primitives defined in the *OCES Primitives* section.

![OCES extension filetype structure](https://github.com/BrainBeatsBrawn/open-compound-eye-standard/blob/main/specification-documents/images/filetype-structure-v3.png?raw=true)

Caption: An extended OCES-glTF object map. In green is listed the standard glTF hierarchy, in orange the
additional objects outlined within this extension. Rounded rectangles indicate objects.
Black solid arrows indicate when one object references one or more of the pointed-to objects. Grey
dashed lines indicate when an object depends on the data of another (mirror planes use the OCES
coordinate system, and each eye type determines which ommatidial property types they can use).

### Extensions section

OCES requires a root-level extensions section which records the program that generated the OCES file, a creation datestamp and the OCES version that the file complies with.

This is the example C. Velox OCES file's extensions:

```json
...
  "extensions" : {
    "OCES" : {
      "generator" : { "program" : "oces::writer", "version" : "0.1" },
      "creationDatetime" : "2026-05-13T19:56:00Z",
      "version" : "0.5.0"
    }
  },
...
```

| Key | Type | Comment |
| -- | -- | -- |
| version | String | **Must** be provided. A string representing the version of the OCES standard that the file data complies with. Must be in the format of *major.minor.fix*.
| generator | Object: { "program" : String, "version" : String } | **Should** be provided. A simple object consisting of *program* and *version* keys. |
| creationDatetime | String | **Should** be provided. A single string showing date-time creation of the file. Must follow ISO 8601, as implemented through RFC 3339's date-time ABNF rule (e.g. YYYY-MM-DDThh:mm:ss), full specification recommended, should extend to at least minute resolution. When parsing this it is strongly recommended to use an external trusted library. |

### Nodes section

Like any glTF file, an OCES file contains a list of nodes to describe elements of the represented objects.
In OCES, the nodes are extended with some additional information.
Every OCES file must have a coordinate frame node, which then has as children nodes for the main/measured eye(s), any mirrored eye and optionally, a head mesh.
