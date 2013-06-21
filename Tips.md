# jparsec Tips

## Test drive parsers

My experience in using jparsec, is that test driven development really helps. It is unfortunately hard to debug a complex parser object, but it is much easier for a small vanilla one. If the whole parser program is built with test cases that tests every tiny piece of logic, detecting and debugging an error becomes an easy task.

Start from writing unit test case for every production rule before implementing it. Run the test case, see the red bar, and then implement the production rule to make turn it to green.

Sometimes when grammar is recursive (In SQL syntax, for example, query includes expression and predicate, predicate includes expression and relation, and finally expression includes predicate), it may seem difficult to break down the grammar into smaller independent pieces that's unit-testable, because of the inter-dependencies.

What we can do is, to create separate methods for relation, expression and predicate parsers. For each one that requires a dependency on others, pass the dependent parsers as parameters to the methods as following:

```java
class Expressions {
  static final Parser<Expression> NUMBER_EXPRESSION = ...; // unit testable
  static final Parser<Expression> IDENTIFIER_EXPRESSION = ...; // unit testable
  ... // other atomic expression parsers
  
  static Parser<Expression> expressionParser(Parser<Predicate> predicateParser){
    ...
    //to create expression parser.
  }
}

class Predicates {
  static final Parser<Expression> BOOL_LITERAL = ...; // unit testable
  ... // other atomic predicate parsers
  
  static Parser<Predicate> predicateParser(Parser<Expression> exprParser, Parser<Relation> relParser){
    ...
    //to create predicate parser.
  }
}

class Relations {
  static final Parser<Relation> TABLE = ...; // unit testable
  ... // other atomic relation parser
  
  Parser<Relation> relationParser(Parser<Expression> exprParser, Parser<Predicate> predParser){
    ...
    //to create relation parser.
  }
}
```

These methods (and their sub-functions should they be further refactored) can then be unit-tested independently by passing them dummy dependencies. For example:

```java
Parser<Expression> parser = expressionParser(Predicates.BOOL_LITERAL);
assertEquals(..., parser.parse(...));
```

These functions, eventually will be assemblied together using lazy parsers as in:

```java
Parser<Relation> getRelationParser(){
  Parser.Reference<Predicate> predidateRef = Parser.newReference();
  Parser.Reference<Relation> relationRef = Parser.newReference();
  Parser<Expression> expr = expressionParser(predicateRef.lazy());
  Parser<Predicate> pred = predicateParser(expr, relationRef.lazy());
  Parser<Relation> rel = relationParser(expr, pred);
  predicateRef.set(pred);
  relationRef.set(rel);
  return rel;
}
```

## Gotchas

The number 1 gotcha in jparsec is ambiguity. The following code will fail:

```java
Scanners.INTEGER.or(Scanners.DECIMAL).sepBy(Scanners.isChar(',')).parse("1,2.5");
```

Looking from the grammar, it seems simple and valid. The first element of the list is an integer, recognized by [Scanners.INTEGER](https://github.com/abailly/jparsec/blob/master/src/main/java/org/codehaus/jparsec/Scanners.java); and the second element is a decimal, recognized by [Scanners.DECIMAL](https://github.com/abailly/jparsec/blob/master/src/main/java/org/codehaus/jparsec/Scanners.java).

The reason this fails is because [Parsers.or()](https://github.com/abailly/jparsec/blob/master/src/main/java/org/codehaus/jparsec/Parsers.java) runs alternative parsers from left to right. When "2.5" is encountered, [Scanners.INTEGER](https://github.com/abailly/jparsec/blob/master/src/main/java/org/codehaus/jparsec/Scanners.java) is tried first, which succeeds by matching "2". Since the first alternative succeeds, the rest won't get a chance to run, leaving the ".5" part unparsed.

The fix is easy: just flip the order of the two alternatives:

```java
Scanners.DECIMAL.or(Scanners.INTEGER).sepBy(Scanners.isChar(',')).parse("1,2.5");
```

Another fix is to use the `longer()` combinator. It will force [Scanners.DECIMAL](https://github.com/abailly/jparsec/blob/master/src/main/java/org/codehaus/jparsec/Scanners.java) to be run, even if the first alternative succeeds. The down side though, is that `longer()` runs slower.

## Working with position in source

When building an AST from a source, it might be useful to associate locations in the source to AST's nodes, eg. for debugging purpose, editor manipulation, syntax highlighting... jparsec offers a couple of solutions to retrieve either or both the position in the source code and the actual parsed string for any Parser.

If you have access to the source at parser creation time, you can use `token()` to retrieve the indices of the parser and retrieves a substring from the source through indices:

```java
final String source = ...;

parser.token().map(token-> {
  return new AnnotatedFoo((Foo) token.getValue(), source.substring(token.getIndex(), token.length()));
});
```

Another possibility to retrieve the indices is using [Parsers.INDEX](https://github.com/abailly/jparsec/blob/master/src/main/java/org/codehaus/jparsec/Parsers.java) which is a parser producing the current index in the  source:

```java
Mapper.curry(LocationAnnotated.class).sequence(Parsers.INDEX, fooParser, Parsers.INDEX);

public class LocationAnnotated<T> {
  public LocationAnnotated(int begin, T value, int end) {...}
}
```

If you don't mind the cost of parsing over the same source twice, you can do:

```java
Parser<SourceAnnotated<T>> annotateWithSource(Parser<T> parser) {
  return Mapper.curry(SourceAnnotated.class).sequence(parser.source().peek(), parser);
}

public class SourceAnnotated<T> {
  public SourceAnnotated(String source, T value) {...}
}
```

Finally, you can use `locate()` method on any `Parser` in conjunction with a return value implementing [Locatable](https://github.com/abailly/jparsec/blob/master/src/main/java/org/codehaus/jparsec/Locatable.java) to be fed the positions in the source, and the source itself, when parsed:

```java
public class AnnotatedValue implements Locatable {
 ...
 
  @Override
  public void setSource(String source) {
  ...
  }
 
  @Override
  public void setLocation(int beginIndex, int endIndex) { 
  ...
  }
}

Mapper.curry(AnnotatedValue.class).sequence(parser).locate();
```
