# Primary Goal: to be a C++ standard-like GUI library

That's it. By putting it short and clear (especially the "standard" part), all the secondary goals, most design decisions,
implementation strategies, style, etc. are easy to define and understand. The "like" part avoids endless discussions about
the convenience, practicality or even "political correctness" of proposing a `std::gui` for C++. To our knowledge, no
other C++ GUI library has this as its main goal, which assures a firm niche for the existence of nana.

This makes it easy to enumerate the secondary goals and characteristics of nana: just reproduce what is expected from any
standard library. There is no need to defend or criticize the technical solutions that do not fit the main goal.

1. The really important part is the API (the design of the global structure, main classes and functions).
2. GUI (and only GUI) programming support.
3. The implementation is secondary, but it is also important, because it has to demonstrate that the API is viable.
4. Nana has to be usable, and used by many people, to demonstrate that the API is viable.
5. It needs to play very well with the rest of standard C++.
6. Simple things have to be simple to do, but there must also be a way to do complex things.
7. etc.

Some explanations:

1. With few exceptions, the C++ standard defines only the API. Only some basic characteristics of the implementation are
   fixed in the standard; most of the implementation is up to the "vendor" of the compiler or library. Nana may add just
   some general recommendations about the structure of the code of the implementation, and the impact it has on the users
   and the API.
2. Almost every other GUI library tries to offer a "complete package", adding networking, databases, other languages,
   etc., or whatever they think they need to support. As a C++ standard-like GUI library, nana does not need to add all of
   this.