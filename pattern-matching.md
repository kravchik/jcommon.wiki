##Pattern matching for AST analysis

It is heavily used in [GglslAnalyzer](https://github.com/kravchik/senjin/tree/master/src/main/java/yk/senjin/shaders/gshader/analyzis/GglslAnalyzer.java) from [senjin/gglsl](https://github.com/kravchik/senjin) (shaders in Groovy + Java)

(more on habrahabr...)

[sources](https://github.com/kravchik/jcommon/tree/master/src/main/java/yk/jcommon/match2)

Example pattern from that matches usage of field of some object as arg for method. 

```java
    Object G_FIELD_AS_ARG_PATTERN = stairs(
            deeper(G_BODY_ACCESSORS),
            p(MethodCallExpression.class,
                    "getMethod", p("getText", var("METHOD_NAME")),
                    "getArguments"),
            p(ArgumentListExpression.class, "expressions"),
            i(var("ARG_INDEX")),
            p(PropertyExpression.class,
                    "getObjectExpression", p(VariableExpression.class,
                            "variable", var("OBJ_NAME")),
                    "getProperty", p("value", var("FIELD_NAME"))));
```

##mvn artifact
```xml
<repository>
   <id>yk.jcommon</id>
   <url>https://github.com/kravchik/mvn-repo/raw/master</url>
</repository>

<dependency>
    <groupId>yk</groupId>
    <artifactId>jcommon</artifactId>
    <version>0.118-SNAPSHOT</version>
</dependency>
```
