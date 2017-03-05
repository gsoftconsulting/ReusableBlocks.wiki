# Welcome to Reusable Blocks Quick Start!

Reusable programming blocks are standard of .Net classes and interfaces designed to facilitate code reuse. Program logic that built from well-defined interfaces and classes will be clean and simple to understand. The blocks implementation rely on SOLID principles as explained by Robert C. Martin in his book "Clean Code". 

* **Single Responsibility** principle - Each block does one thing and one thing only. Each block inherits a single interface and implements a single method.

>     IStringReader reader = new StringReader(System.Console.In);
>     String s = reader.Read();

>     IBinaryReader binaryReader = new FileBinaryReaderBlock("filename.dat");
>     bytes[] b = binaryReader.Read();

>     IStringListWriter stringListWriter = new StringListWriterBlock(System.Console.Out);
>     stringListWriter.Write(new List<String> {"Hello", "world!"});

* **Open Close** principle - Blocks are open to extension but closed to modification. Once a block is stable, its code should never change. New blocks can inherit from the existing blocks or developers might choose to implement the same interface in a completely new block.