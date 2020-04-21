The first order logic proof system currently resides in the `first-order-logic` branch of this repository. All relevant files are located in the `first-order` folder. In addition, the `first-order-negation` branch contains code for negation introduction and elimination, and the `ConditionalElim` branch contains code for conditional elimination.

# Files within the first-order folder

* expressionparser.h and expressionparser.cpp. This is a helper function for the shunting yard algorithm (see notes under FirstOrderTree)

* FirstOrderTree.h and FirstOrderTree.cpp. This is the structure that the first order logic system uses to store expressions. It is a tree structure based on the original tree structure that was created for storing expressions in ALPACA. It uses the Shunting Yard Algorithm to parse in an expression and store it in the tree. 

* ProofChecker.h and ProofChecker.cpp. These files contain the main functionality of the first order logic system. ProofChecker, as the name implies, is responsible for proving that one statement follows from a set of previous statement. This file is very important, so we will discuss it in its own section.

## Using ProofChecker
Calling the general ProofChecker() constructor constructs a new ProofChecker object with an empty statement and the justification "Introduction."

If you are trying to construct a proof to prove that expression a follows from other expressions, call the string constructor ProofChecker(a) where a is the expression represented as a string.

To set the justification for your proof, call the changeJustification(j) function on the ProofChecker object, where j is the justification represented as a string. The following justifications are supported:

- "~I": Negation Introduction
- "~E": Negation Elimination
- "&I": And Introduction
- "&E": And Elimination
- "|I": Or Introduction
- "|E": Or Elimination
- ">I": Conditional Introduction
- ">E": Conditional Elimination
- "=I": Biconditional Introduction
- "=E": Biconditional Elimination

Forall intro/elim and Exists intro/elim are not yet supported; however, we do plan to support them as this is part of first order logic.

To add "children" statements to your proof (statements that support your final conclusion), use the addChild(c) function where c is a FirstOrderTree object representing the expression.

Finally, to check whether your proof is valid, run this isValid() function; a boolean value is returned.

* ProofCheckerTest.cpp. Test file for ProofChecker.

* treeTest.cpp. Test file for the first order tree structure with the Shunting Yard Algorithm.