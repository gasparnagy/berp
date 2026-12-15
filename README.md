# Berp

[![CI](https://github.com/gasparnagy/berp/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gasparnagy/berp/actions/workflows/ci.yml)

A flexible cross-language parser generator with support for languages without explicit tokenization rules (like Gherkin).

## Installation

Berp is distributed as a .NET tool on [NuGet](https://www.nuget.org/packages/Berp). It requires the .NET 10 or .NET 11 runtime.

```
dotnet tool install --global Berp
```

## Usage

```
berp -g <grammar.berp> -t <template.razor> -o <output-file>
```

Options:

* `-g`, `--grammar` (required): the grammar (`.berp`) file
* `-t`, `--template` (required): the template (`.razor`) file that defines the target language (see [Supported target languages](#supported-target-languages))
* `-o`, `--output` (required): the generated parser file
* `-d`, `--details`: print details during execution
* `--settings`: extend or override settings in the grammar file, using the `key1=value1,key2=value2,key3=!file-path-to-load-setting-from` format
* `--noBOM`: do not include a UTF-8 BOM in the generated file

## Features

* generates parser for its own grammar (the "hello world" for parser generators), see [Berp Grammar](https://github.com/gasparnagy/berp/blob/main/src/Berp/BerpGrammar/BerpGrammar.berp)
* does not generate a lexer/tokenizer, so ideal for languages where tokenization is easy or anyway not really possible
* simple, BNF-like grammar definition
* supports multiple target languages (currently C#, Java, Ruby, JavaScript, Go, Python) with the same grammar (the language generation is specified in template files)
* allows building AST, with AST-building hooks
* supports streamed token reading (tokens can be kept attached to the input stream to avoid unnecessary data transfer and object creation)
* supports context-sensitive tokens, also possible to change the tokenization rules during parsing (e.g. when a ``#language: no`` is encountered)
* supports a special "other" token, that matches to the "anything-else" case, when there is no better match
* support for recursive grammar rules is limited (it parses them up to a certain level only)
* simple, look-ahead rules can be specified
* rules can be marked as production rules to be represented in AST
* allows capturing ignored content tokens (e.g. comments)

## Samples

* [Berp Grammar](https://github.com/gasparnagy/berp/blob/main/src/Berp/BerpGrammar/BerpGrammar.berp)
* [Gherkin Grammar](https://github.com/gasparnagy/berp/blob/main/examples/gherkin/GherkinGrammar.berp)

## Supported target languages

The templates are in the [`src/Berp/GeneratorTemplates`](src/Berp/GeneratorTemplates) folder.

* C# - `CSharp.razor`
* Java - `Java.razor`
* Ruby - `Ruby.razor`
* JavaScript (TypeScript) - `TypeScript.razor`
* Go - `Go.razor`
* Python - `Python.razor`

## Building from source

Building requires the .NET 10 and .NET 11 SDKs.

```
dotnet build src/Berp.slnx
dotnet test src/Berp.slnx
```

## TODO

* Go: separate line from token
* Go: support for SimpleTokenMatcher
* Go: support for MaxCollectedError
* Import Perl from [Gherkin](https://github.com/cucumber/gherkin/blob/main/perl/gherkin-perl.razor)
* Import C from Gherkin [header](https://github.com/cucumber/gherkin/blob/main/c/gherkin-c-rule-type.razor) & [implementation](https://github.com/cucumber/gherkin/blob/main/c/gherkin-c-parser.razor)

