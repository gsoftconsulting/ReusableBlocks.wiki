# Welcome to Reusable Blocks Quick Start!

These software blocks are designed to simplify reuse of a standard set of .Net classes and interfaces. To achieve this, the blocks are developed using SOLID principles recommended by Robert C. Martin in his "Clean Code" book.

* **S**ingle Responsibility principle - Each block does one thing and one thing only. Each block implmenets single interface with a single method.

>     IStringReader reader = new StringReader(System.Console.In);
>     String s = reader.Read();