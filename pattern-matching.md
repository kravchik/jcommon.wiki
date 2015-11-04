Pattern matching for AST analysis

Example pattern from [senjin/gglsl](https://github.com/kravchik/senjin) that matches usage of field of some object as arg for method. It has heavy usage in [GglslAnalyzer](https://github.com/kravchik/senjin/tree/master/src/main/java/yk/senjin/shaders/gshader/analyzis/GglslAnalyzer.java)
```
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

