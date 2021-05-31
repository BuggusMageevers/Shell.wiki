# Shell
User interface to the kernel.  Takes in programs as "arguments" to accomplish tasks.

## Project Plan
Using `BASH` and `ZSH` as inspiration, this project aims to develop a Swift package that may be built on any platform that can use the Swift toolchain.  Once the program has been built, the user may set `Shell` as their desired shell.  A better name has not yet revealed itself:  `Shell` remains as the temporary name.  By convention, a name containing "SH" would be appropriate.

While the intent is to use `BASH` and `ZSH` as inspiration, the initial phases of the project are likely to be strict copies of both or either.  This seems inevitable in that the project lead is a hobbyist, and has no working knowledge of either the shells inner workings.

The programming lead has decided to take an "imitation is the sincerest form of flattery approach" to the project.  Much like learning how great composers wrote spectacular symphonies, and marvelous minuets, the project will attempt to identify the pieces that make each repo, and attempt a strict recreation of them to categorize the shell in an almost taxonomic fashion.  To complicate things further, the project lead has set a goal of writing `Shell` in Swift.

Writing the project in Swift is a terrible decision because it's semantics are so different from C and it lacks a number of low-level features that are available in C (as the writing of this document).  However, it's also a great idea in that it's a modern language allowing the project to find different ways to address the same paradigms.  Translating from C to Swift is not a one to one process in many ways, but in order to avoid missing pieces or misunderstand aspects of the code, an "as close to original" translation is to tried first.  Later passes will then be used to apply the modern paradigms that Swift an attractive translation option.

There are no particular strategies that seem to lend themselves as natural process to this translation and categorization process.  The project lead has already tried a couple strategies to start this translation process including graphing everything first to find common dependencies, reading through source code and making UML-style documentation, and more recently, line-by-line translation.  While the latter achieves the fastest translation, it misses out on documentation which will be needed in later passes as Swift features are implemented.  While documentation is being used during the straight translation process, it has no central location which may be referenced more easily.  By using a combined (but potentially slower) process, the translation continues proceeds with what is hoped to be a better foundation.


## Plan v1.0
1. Recreate the repo tree in the wiki
2. Choose a file for translation
3. Open an issue for this file so it's completion progress may be more easily tracked
4. Translate the file
5. If a type is used that is defined in a different file, repeat steps 2 and 3, then define the needed type (this helps to keep the number of error messages to a minimum)
6. Document the "feeling of purpose" for the file and any possible future pass changes that may be considered (such as using an enumeration instead of a bunch of static globals, or specifying types instead of extensive pointer use)