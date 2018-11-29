This page contains the list of issues in compilers, the standard and its drafts, that were discovered during the development of C++ semantics.

# Standard documents

## Odr-use of destructors

* [C++ draft issue](https://github.com/cplusplus/draft/issues/2541)
* [isocpp google group](https://groups.google.com/a/isocpp.org/forum/#!topic/std-discussion/Avwdz79YxEA)

## Empty `initializer-list`

* [C++ draft issue](https://github.com/cplusplus/draft/issues/2335#issuecomment-422675664)

## Type of an enumerator

* [C++ draft issue](https://github.com/cplusplus/draft/issues/1845)
* [SO question](https://stackoverflow.com/questions/42369314/type-of-an-enumerator-in-the-declaration-of-its-enum)

# Compilers

## Gcc: zero-initialization of padding bits

* [gcc bug tracker](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=85548)

## GCC: error in parsing a qualified name

* [gcc bug tracker](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=83132)

## Clang: enumerator lookup inconsistency

* [clang bug tracker](https://bugs.llvm.org/show_bug.cgi?id=35401)

There is also a known defect in standard:
* [SO](https://stackoverflow.com/questions/47383199/in-c14-in-which-scope-are-unscoped-enumerators-of-redeclared-enumerations-dec),
* [isocpp google group](https://groups.google.com/a/isocpp.org/forum/embed/#!topic/std-discussion/_W1pUFzl3og/discussion)
* [cwg active issue](http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_active.html#1485)

# Unclear

I need to do something with these.

## Size of enumeration

Potentially missing wording?
* [SO question](https://stackoverflow.com/questions/47444081/in-c-does-the-size-of-an-enumeration-have-to-be-equal-to-the-size-of-its-unde)
