## Pattern matching for AST analysis

It is heavily used in [GglslAnalyzer](https://github.com/kravchik/senjin/tree/master/src/main/java/yk/senjin/shaders/gshader/analyzis/GglslAnalyzer.java) from [senjin/gglsl](https://github.com/kravchik/senjin) (shaders in Groovy + Java)

[more on habrahabr (in russian)](http://habrahabr.ru/post/270173/)

[sources](https://github.com/kravchik/jcommon/tree/master/src/main/java/yk/jcommon/match2)

Example pattern that matches usage of field of some object as arg for method. 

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
Let's try to analyze this Groovy code:
```groovy
public void foo(Vec3f vecA, Vec3f vecB) {
   bar(vecA.x, vecA.y)
   bar(vecA.x, vecB.x)
}
```
Parsing as usual with Groovy ASTBuilder:
```java
String src = IO.readFile("src/main/java/yk/senjin/shaders/gshader/analysis/HabraExample.groovy");
//parse kotlin file
Object node = new AstBuilder().buildFromString(CompilePhase.INSTRUCTION_SELECTION, src);
```
Matching:
```java
//select method "foo"
for (YMap<String, Object> m : match(node, stairs(deeper(G_METHOD_ACCESSORS), var("method"), p(MethodNode.class, "name"), "foo"))) {
   //getting methodNode object from select result
   Object methodNode = m.get("method");
   System.out.println("all variables are free:");
   System.out.println(match(methodNode, G_FIELD_AS_ARG_PATTERN).toString("\n"));
   System.out.println("fixed OBJ_NAME:");
   System.out.println(match(methodNode, G_FIELD_AS_ARG_PATTERN, hm("OBJ_NAME", "vecB")).toString("\n"));
   System.out.println("fixed ARG_INDEX:");
   System.out.println(match(methodNode, G_FIELD_AS_ARG_PATTERN, hm("ARG_INDEX", 0)).toString("\n"));
}
```
Console output:
```
all variables are free:
{METHOD_NAME=bar, OBJ_NAME=vecA, FIELD_NAME=x, ARG_INDEX=0}
{METHOD_NAME=bar, OBJ_NAME=vecA, FIELD_NAME=y, ARG_INDEX=1}
{METHOD_NAME=bar, OBJ_NAME=vecB, FIELD_NAME=x, ARG_INDEX=1}

fixed OBJ_NAME:
{OBJ_NAME=vecB, METHOD_NAME=bar, FIELD_NAME=x, ARG_INDEX=1}

fixed ARG_INDEX:
{ARG_INDEX=0, METHOD_NAME=bar, OBJ_NAME=vecA, FIELD_NAME=x}
```

Simpler example with just java array:
```java
Vec3f[] vv = new Vec3f[]{new Vec3f(0, 0, 0), new Vec3f(1, 1, 1)};
System.out.println(match(vv, i(p("x", var("X_VALUE")))));
System.out.println(match(vv, i(var("OBJ_INDEX"), p("x", var("X_VALUE")))));
```
Console output:
```
[{X_VALUE=0.0}, {X_VALUE=1.0}]
[{OBJ_INDEX=0, X_VALUE=0.0}, {OBJ_INDEX=1, X_VALUE=1.0}]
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
