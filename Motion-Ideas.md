Here is some ideas and consideration we should/could take into account for papers:

* depending on the target conference and the goal of the paper, use the terms "Declarative Graph Pattern" instead of "Pattern Matching"
* Using Motion to match different objects in different targets with different language: matching external and implicit dependencies
* use Motion as a backend engine for matching elements: show that the RBTreeParserMatcher relies on some actions/matching operations that are also covered by Motion. This means that we could use the "syntax" of the RBTreeParserMatcher to describe what we want to parse and we could compile it to a Motion expression in memory and execute it. 
* Motion as backend engine: In general, we could create specific syntax to have dedicated matchers to match specific problems (could be to create a syntax to match a specific language or a specific domain)
* Motion is extensible, you can extend by adding new matching operations, some that could be really dedicated to some problems
* Debugging Motion expressions (I suspect we really need the metamodelisation of Motion for that)
* Creating copies/template from real object using Motion to be able to find objects "that look like" an example one
