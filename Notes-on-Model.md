Notes on Model
==============

We have to set up the way Elems are feeded from source and from class files

Source elems are feeded by an iterative process, namely:
(i) Scaffolding: build a hierarchy of Elems (enclosed-enclosing relationships) and other attributes for code statements and expressions (done for the Elem part)
(ii) Surface typing pass 1: populate the type parameters of TypeElems and extends/implements relationships of Elems (done)
(iii) Surface typing pass 2: populate all the other type attributes of Elems - that are field types, return types, parameter types and the like (pending)
(iv) Name resolution for all the other attributes
(v) Type checking and type inference

After pass (iii) above the model is complete (except for the annotation part) from the point of view of jx.l.m