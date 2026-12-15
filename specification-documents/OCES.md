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

OCES requires a root-level extensions section whcih holds metadata such as the program that generated the OCES file and a creation datestamp.

This is the example C. Velox OCES file's extensions

```json
...
  "extensions" : {
    "OCES" : {
      "generator" : { "program" : "oces::writer", "version" : "0.1" },
      "creationDatetime" : "2026-05-13T19:56:00Z",
      "version" : "0.1",
      "mirrorPlanes" : [
        { "normal" : "X", "position" : [0,0,0] }
      ],
      "name" : "cvelox1_mm",
      "species" : "Cataglyphis Velox",
      "length_units" : "mm",
      "eyes" : [
      {
        "ommatidialProperties" : {
          "POSITION" : 0,
          "ORIENTATION" : 1,
          "FOCAL_OFFSET" : 2,
          "DIAMETER" : 3
        }
      }
      ],
      "ommatidialProperties" : [
        { "type" : "ACCESSOR", "value" : 0 },
        { "type" : "ACCESSOR", "value" : 1 },
        { "type" : "ACCESSOR", "value" : 2 },
        { "type" : "ACCESSOR", "value" : 4 }
      ]
    }
  },
...
```

#### generator
#### creationDatetime
#### version
#### mirrorPlanes
#### name
#### species
#### length_units
#### eyes

### nodes section
