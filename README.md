# Erratum-
9 bit width language 
‎Erratum: dual licence for sale
‎Dec 22, 2026 · @Residvers
‎Erratum, a programming language built on a 9-bit word, is offered for sale as a dual licence at up to ₹25,00,000 (25 lakh INR): one licence stays with the author and one is granted to the buyer.
‎What is offered
‎The whole Erratum project, as it stands at version 0.9:
‎• The language: a 9-bit word, 512 words of memory, a bitwise-only arithmetic unit, buffers with bitwise operations, mux and demux, text macros (define) and imports.
‎• Two reference engines: a tree-walking interpreter and a bytecode virtual machine that must agree on every program.
‎• A compiler written in Erratum itself (7,871 words), a linker written in Erratum (4,839 words), and the 9-bit image format.
‎• Translators from Erratum programs to C and JavaScript.
‎• A 73-state CPU design with its Verilog and test bench.
‎• The written specification, a 66-page book, the README, feature summary and the test suite.
‎The two licences
‎The sale is a dual licence. The author keeps one licence and the buyer receives the other. Points marked “to be agreed” are fixed in the written agreement, not by this notice.
‎PointAuthor licenceBuyer licence
‎HolderThe authorThe buyer
‎Use and modify the language and toolsYes, keptYes, granted
‎Build and sell products made with ErratumYes, keptYes, granted
‎Source code, specification, book and test suiteKeptDelivered after payment
‎Continue developing and publishing ErratumYes, keptTo be agreed
‎Exclusive or shared useTo be agreedTo be agreed
‎Transfer or resale of the buyer licenceNot applicableTo be agreed
‎Updates and support after the saleTo be agreedTo be agreed
‎Price and terms
‎The asking price is up to ₹5,00,000 (5 lakh INR) for the buyer licence. The author may accept less after discussion.
‎• Price, payment schedule and taxes are set in the written agreement.
‎• The agreement is drawn up with a lawyer before any money or source code changes hands.
‎• The buyer licence takes effect only when the agreement is signed and payment is received.
‎What has been tested, and the known limits
‎Tested, by the project’s own test suite (python3 erratum.py test):
‎• 40,460 checks of the arithmetic unit against Python.
‎• Every test program gives the same output on the interpreter and the virtual machine.
‎• The self-hosted compiler compiles itself to an identical image (7,871 words, generation 2 equals generation 3), and the linker written in Erratum links its own image identically.
‎• Translations to C and JavaScript match the interpreter in 48 runs, plus an exhaustive check of 1,439,744 operand combinations.
‎Known limits, stated plainly:
‎• The CPU’s Verilog has never been run in a hardware simulator. The design is tested only in a Python model.
‎• Python is still used to build the first compiler generation, to run the machine and to drive the tools.
‎• The self-hosted compiler needs a 13-bit-address host machine. A strict 512-word machine cannot compile itself.
‎• Number literals run 0 to 511 but variables are signed (-256 to 255), so a large literal can read back as a negative number.
‎• There are no floating-point numbers, structures, dynamic memory or files, and no standard library or package system yet.
‎• “The first 9-bit language” is not verified. The honest claim is “as far as we know”.
‎How to enquire
‎Write to the author with your name, your organisation and what you plan to build with Erratum.
‎• Author: [author name to fill in]
‎• Email: [email address to fill in]
‎• Offer open until: [date to fill in]
‎This notice is an invitation to discuss a sale, not a contract. It is not legal advice.
‎
