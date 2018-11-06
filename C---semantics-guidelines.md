Temporary stuff. Should be eventually moved into `docs/`. Feel free to edit.

# Modules

# The standard

# References to the standard

Some references are bound to a single rule, some to group of rules, some to constructor...

Example of a reference:
```
// N4296 3.2/3
// N4778 6.2/8
// <quote>
// [...] A destructor for a class is odr-used if it is potentially invoked.
// </quote>
rule <k> potentiallyInvokeDestructor(_ :: Class(_, X::CId, _) #as C::Class) => makeOdrUsed(Base) ...</k>
     <curr-tu> Tu::String </curr-tu>
     <tu-id> Tu </tu-id>
     <class-id> C </class-id>
     <cenv>... DestructorId(X) |-> (_ |-> envEntry(... base: Base::SymBase)) ...</cenv>

// N4296 12.4/11
// N4778 10.3.6/12
// <quote>
// A destructor is potentially invoked if it is invoked or as specified in [...]
// </quote>
rule invokeDestructor(C::Class) => potentiallyInvokeDestructor(C)
```

# Formatting

Rules spanning multiple lines need to be surrounded with empty lines.