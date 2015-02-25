Notes on Model
==============

Binary Elems
------------

Binary elems are fed by inspecting class files. Names inside class files are fully qualified names. Hence, there is no name resolution to do.

One of the hard bit in producing the binary part of the model is that we need some kind of laziness in loading from jars as we do only want to load the class files for types that are actually needed to analyze the sources.

Producing the binary elements includes:
- Having a index of packages present in provided class file directories and jars
- Being able given a fully qualified type name to find a class file in said packages
- Reading data from said class files and instantiating the ad-hoc Elems and TpeMirrors

That resolution should be split in two phases:

1. Given a fully qualified type name, return a intermediate object
2. That object, when asked for, will load the class file and return the appropriate TypeElem

By the way, it should be noted that from the point of view of the semantic analysis, loading an inner-class element from a class file *may* also trigger the recursive load of the outer classes. Indeed, if a class A from source extends an inner class B from binary deps, then A may, in its code, reference (call or retrieve value of) an element of one of the outer-classes of B. (Ask for more explanations if necessary)

Source Elems
------------

Source Elems are fed by an iterative process, namely:
(i) Scaffolding: build a hierarchy of Elems (enclosed-enclosing relationships) and other attributes for code statements and expressions (done for the Elem part)
(ii) Surface typing pass 1: populate the type parameters of TypeElems and extends/implements relationships of Elems (done)
(iii) Surface typing pass 2: populate all the other type attributes of Elems - that are field types, return types, parameter types and the like (pending)
(iv) Name resolution for all the other attributes
(v) Type checking and type inference

After pass (iii) above the model is complete (except for the annotation part) from the point of view of jx.l.m