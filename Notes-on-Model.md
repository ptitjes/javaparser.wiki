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

We call scopes a map of local name to thing. It is responsible to resolve what is associated to a name. A scope also has an enclosing scope to which it delegates name resolution in case a name is not found locally. An appropriate set of implementations of scopes makes it possible to render the declaration scoping of Java.

We call attributes the semantic information that is dressed up on the AST nodes. We have three main classes of AST nodes that will be each dressed up with the same attributes:

- Declarations: they are named (and thus contribute to the outer scope) and define a scope (types have member declarations, methods have parameter declarations, ...)
- Statements: they can define a scope (local variable declarations define a scope that start from them up to the end of the current block) What else ?
- Expressions: they have an actual type and an expected type. In the type assignment phase, the expected type is computed by top-down traversal and the actual type by bottom-up traversal. Correlating the actual and expected type is done during the type checking phase. What else ?

Source Elems are fed by an iterative process, namely:

1. Scaffolding: build a hierarchy of Elems (enclosed-enclosing relationships) and other attributes for code statements and expressions (done for the Elem part)
2. Surface typing pass 1: populate the type parameters of TypeElems and extends/implements relationships of Elems (done)
3. Surface typing pass 2: populate all the other type attributes of Elems - that are field types, return types, parameter types and the like (pending)
4. Name resolution and type assignment for all the other attributes
5. Type checking and type inference

After pass 3. above the model is complete from the point of view of jx.l.m
Passes 4 and 5 are the one that will require the most work and refinements.

Object structure
----------------

The goal is to share the maximum of code between the binary and source model data structure. My bet is that, apart from the laziness requirement at the level of types for the binary model builder, both builder can use the same data-structure. We can do that by introducing the laziness for every one, even if that makes a useless indirection for the source model.

For the annotations, we need a common data-structure that will be used by both the binary model builder for elements' annotations and the source model builder for both elements and types' annotations. That data structure has to model javax.lang.model.AnnotatedConstruct and implement its three methods. Both Elem and TpeMirror will contain an instance of that object and delegate to it calls of AnnotatedConstruct's method.
