# The Open Compound Eye Standard

## A glTF Extension Definition Supporting Compound Eye Structures

## Introduction

To be written

## Proposed Compound Eye Extension

We propose a set of additional glTF primitives, implemented as extensions, that mirror the four primitives defined in the *OCES Primitives* section.

![OCES extension filetype structure](https://github.com/BrainBeatsBrawn/open-compound-eye-standard/blob/main/specification-documents/images/filetype-structure-v2.png?raw=true)

Caption: An extended OCES-glTF object map. In green is listed the standard glTF hierarchy, in orange the
additional objects outlined within this extension. Rounded rectangles indicate objects, squared rectangles
indicate types of an object (for instance eye objects can be one of three types: point-ommatidial, surfacemesh, or
spherical). Black solid arrows indicate when one object references one or more of the pointed-to objects. Grey
dashed lines indicate when an object depends on the data of another (mirror planes use their associated head
object's coordinate system, and each eye type determines which ommatidial property types they can use).

The above diagram shows an adapted copy of the glTF objects diagram (provided in
Appendix B), with a number of additional objects defined in orange that make up the OCES
extension. Below, each of these objects are examined and their properties listed.

### Head

As a head object is a simple grouping indicator, it is essentially just a specialised node, so all
that is needed to define a head object is a "head" keyword property holding the value of true
in the node's OCES extension definition:

```json
...
"nodes" : [
  {
    "name" : "head-example",
    ...
    "extensions" : {
      "OCES_eyes" : {
        "head" : true,
        "enabled" : true,
      }
    }
  }
],
```

This allows any arbitrary node to be defined as a head object. It is expected that no head
objects will be defined as descendants of any head object, and that all eye objects will be
attached as descendants of a head object, so that any eye can simply search upward
through the scene graph to find the head associated with them.
Additionally, a head may be "enabled" or "disabled" by switching the "enabled" key to true or
false. This can be used as an indicator to programs processing OCES-enabled GlTF files as
to whether or not to, for example, render from this head, and will override any true "enabled"
values of any eyes below it in the scene hierarchy, but will not override false "enabled"
values of any eyes below it in the scene hierarchy. In other words, an individual eye's
enabled-ness will be the binary inclusive or of the eye's "enabled" value and its associated
head's "enabled" value.

#### Keyword Properties

These are the keyword properties for head objects

| Key | Type | Default | Comment |
| --- | ---- | ------- | ------- |
| head | boolean | n/a | Implicitly only ever used in the "true" state. |

