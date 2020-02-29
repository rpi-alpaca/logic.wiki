# Introduction
Aris is a tool created by students working under Professor Bram van Heuveln at Rensselaer Polytechnic Institute for evaluating first order logic proofs. This application could be useful to study in order to help us implement first order logic into ALPACA.

# Findings
The code for Aris is located at https://github.com/Bram-Hub/Aris and is written in a combination of Java and Rust (frontend is in Java, backend is in Java and Rust). The project has two components: a server (which contains the logic of the program), and a client (for interacting with the server).

**The main folders of interest for our project are the following:**
* proof-client - Contains the client side module of the Aris Proof system (essentially, this is the frontend). proof-client calls libaris; libaris is the underlying logic engine. 
* libaris - Contains a logic software library used by Aris Proof (essentially, this is the backend). The Rust code which powers the logic backend is contained here. 

The main code which deals with implementing first order logic is contained within https://github.com/Bram-Hub/Aris/tree/master/libaris/src/main/java/edu/rpi/aris

More specifically, the file that handles the logic of verifying various first order logic rules (such as or elimination, and introduction, etc) are located starting from line 320 at https://github.com/Bram-Hub/Aris/blob/master/libaris/src/main/rust/src/rules.rs .

Expressions are represented using a Rust enum at https://github.com/Bram-Hub/Aris/blob/master/libaris/src/main/rust/src/expression.rs . This allows Expressions to represent contradition, tautology, or expressions using unary, binary, and associative operators, as well as quantifiers.

Also of note: Aris contains code to convert a sentence string into Polish notation: https://github.com/Bram-Hub/Aris/blob/master/libaris/src/main/java/edu/rpi/aris/proof/SentenceUtil.java . Perhaps this will help us with the shunting yard algorithm? However, in Aris, the polish notation has been deprecated in favor of the Expression tree (see above paragraph).

# Conclusion
In the end, after studying the Aris code, I have come to the conclusion that, while it might be useful for reference as we build inference rules into ALPACA, we may not want to use it at all. There are two reasons for this:

1. The Aris code doesn't do anything special; it is exactly what you would expect. For instance, if you have A ^ B ^ C and do an AND ELIM to isolate C, it just verifies that C is one of the expressions in the original conjunction, which is literally just the definition of AND ELIM. In short, the code isn't doing any special tricks, it's just simply implementing the rules as you would expect. While we could study the Aris code for tips when we are unsure of the best way to implement an inference rule in ALPACA, I don't believe this will really be necessary, as we can simply use our intuition and build these rules into ALPACA from scratch very easily.
2. Aris is written in Rust, and nobody on our team understands Rust, which makes it difficult to understand how Aris's first order logic system works, much less implement something based on it into ALPACA.