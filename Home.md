# Welcome to Reusable Blocks QuickStart!

Reusable programming blocks are .NEN classes and interfaces to promote and facilitates code reuse when performing common repetitive tasks. Programs constructed from well-defined blocks are clean and simple to understand, minimum time spent in debug sessions. The implementation relies on SOLID principles as explained by Robert C. Martin in his book "Clean Code". 

* **Single Responsibility** principle - Each block does one thing and one thing only. Each block inherits a single interface and implements a single method.

>     IStringReader reader = new StringReaderBlock(System.Console.In);
>     String s = reader.Read();

>     IBinaryReader binaryReader = new FileBinaryReaderBlock("filename.dat");
>     bytes[] b = binaryReader.Read();

>     IStringListWriter stringListWriter = new StringListWriterBlock(System.Console.Out);
>     stringListWriter.Write(new List<String> {"Hello", "world!"});

* **Open Close** principle - Blocks are open to extension but closed to modification. Once a block is stable, its code should never change. New blocks can inherit from the existing blocks, reuse the block inside another block or new block can implement the same interface and replace the old block completely. In either case, the code of existing blocks has no reason to change. 

>     public class FileStringReaderBlock : IStringReader
>     { 
>         public string Read() {...}
>     }

>     public class FileStringWriterBlock : IStringWriter
>     {
>           public void Write(string text) {...}
>     }

* **Liskov Substitution** principle - all ReusableBlocks blocks inherit from interfaces. Blocks that implement the same interface can substitute each other without breaking the program. For example, if your class depends on IStringReader interface, you can replace one reader block by another without a need to recompile your class.  

>     // IStringReader reader = StringReaderBlock(System.Console.In);
>     IStringReader reader = FileStringReaderBlock("filename");
>     MyBlock c = new MyBlock(reader);

* **Interface Segregation** principle - each reusable block is a lean class that implements a single interface. Thus, it depends only on interfaces it uses - the interface and the constructor parameters. 

>     public class FileXmlListWriterBlock<T> : IListWriter<T>
>     {
>        public FileXmlListWriterBlock(String filePath) {...}
>        
>        public FileXmlListWriterBlock(String folder, String fileName) {...}
>
>        public FileXmlListWriterBlock(IStringReader pathReader) {...}
>      }

* **Dependency Inversion** principle - 
