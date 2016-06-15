WIP!
====

Notes
=====

- When talking about this stuff, avoid loaded terms like "class" and "category" - look for better words to use.
- For now, a convention - "class" and "category" refer to the non-programming/non-math notions except when specifically called out (e.g., as "Ruby class"). "Subclass" and "instance" will only be used in the programming sense.

Guidelines
==========

- Ruby classes should be named after the class of their instances - i.e. a Ruby class should be named `Foo` if and only if an instance of it will be referred to as "a Foo". (`Color` seems to not follow this rule - I'll treat it as a special case.)
  * Maybe not, after all - the convention for Shapes and their Faces also differs...
- It's a good idea to have terms that refer to the class of subclasses of a particular Ruby class - but these terms should never be used to refer to the class of these Ruby classes' instances!
- There should be some consistency - in particular, ideally, all of the things referred to by terms in a given terminological group should be the same sort of thing.

Terms related to each element
=============================

Sketch
------

- A **Piece** is an ensemble of actors that occupies a process. Pieces act as the largest parts within an ECell system.
- A **Subject** is the leading actor within a Piece. Each Piece has a Subject, which will generally contain the high-level business logic unique to the Piece.
- `Subject` is the Ruby class which Subjects are instances of.
- A **Sketch** is a specification for a Piece. A Sketch takes the form of a subclass of `Subject`, augmented with additional information about the Piece as a whole. Each Subject is an instance of some Sketch.

Design
------

- A **Design** is a partial description of a Piece, satisfying a certain object protocol, that may be used as part of a Sketch. Designs describe a fragment of business logic that may be part of the behavior of multiple Pieces. Designs can specify Figures and Lines that should be part of a piece.

Shape
-----

- A **Figure** is an actor which serves to provide the Piece to which it belongs with some kind of faculty, such as making assertions.
- `Figure` is the Ruby class which Figures are instances of.
- A **Shape** is a subclass of `Figure`. Each Figure is an instance of some Shape. Figures of one Shape may provide different (but related) functionality to different Pieces depending on which Faces they make use of. Shape names should be nouns that stand for the overall system functionality they contribute to, like `Logging` or `Calling`.
- A **Face** is a module within a Shape which may be mixed into instances of that Shape to provide specific functionality. For example, there may be a single Shape for the Figures involved in logging, but Pieces that emit logging messages may extend their Figure with one Shape, while the logging server Piece extends its Figure with a different one. Face names should be verbs that describe the action they provide Figures the ability to perform, like `Assert` or `Dump`.

Stroke
------

- A **Line** is an abstract link between Pieces. An actor which functions as a high-level interface to such a link may also be referred to as a **Line**.
- `Line` is the Ruby class which Line objects are instances of.
- A **Stroke** is a subclass of `Line`. Each Line object is an instance of some Stroke.

Pattern
-------

...

Color
-----

- `Color` is the Ruby class whose instances function as powerful data objects and are used for representing a variety of things in ECell, including messages between Pieces.
- A **Form \[of Color\]** is a variety of `Color` instances. Each instance of `Color` belongs to at least one Form of Color, and possibly more than one; for each of these Forms, there is an associated set of properties that the instance will be expected to have.
