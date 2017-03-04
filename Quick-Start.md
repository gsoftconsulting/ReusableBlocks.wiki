# Welcome to Reusable Blocks Quick Start!

Reusable programming blocks are standard of .Net classes and interfaces that help developers to reuse code and design programs from well-defined blocks of functionality. It is achieved by using block naming conventions. The blocks are developed with SOLID principles explained by Robert C. Martin in his book "Clean Code".

* **Single Responsibility** principle - Each block does one thing and one thing only. Each block inherits a single interface and implements a single method.

>     IStringReader reader = new StringReader(System.Console.In);
>     String s = reader.Read();

>     IBinaryReader binaryReader = new FileBinaryReaderBlock("filename.dat");
>     bytes[] b = binaryReader.Read();

>     IStringListWriter stringListWriter = new StringListWriterBlock(System.Console.Out);
>     stringListWriter.Write(new List<String> {"Hello", "world!"});

* **Open Close** principle - Blocks are open to extension but closed to modification. Once blocks are considered stable, their code should never change. New blocks can inherit from the existing blocks or developers might choose to implement the same interface in a completely new block.