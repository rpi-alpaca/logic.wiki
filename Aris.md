Aris is a tool created by students working under Professor Bram van Heuveln at Rensselaer Polytechnic Institute for evaluating first order logic proofs. This application could be useful to study in order to help us implement first order logic into ALPACA.

The code for Aris is located at https://github.com/Bram-Hub/Aris and is written in a combination of Java and Rust. 

The Java code appears to call the Rust code; Java is definitely used for the frontend, perhaps Rust is for the backend?

There is a server side and a client side...

**Folder Structure of Aris:**
* assign-client - Contains the Aris Assign client side code including an extensible framework to add new client side modules
* assign-server - Contains the Aris Assign server side code including an extensible framework to add new server side modules
* libaris - Contains a logic software library used by Aris Proof. The Rust code is located here.
* libassign - Contains common code used by both assign-server and assign-client
* packaging - Contains files for building distribution packages
* proof-client - Contains the client side module of the Aris Proof system
* proof-server - Contains the server side module of the Aris Proof system
* service - Contains the ServiceLoader interfaces required to add new programs to the Aris platform, and utilities common to all Aris programs

WIP....