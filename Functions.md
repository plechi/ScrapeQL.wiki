#Functions

##Built in functions

Name    | Parameters | Description | Example
--------|------------|-----------|---------
`concat()` | any, any[ ,...] | Concats 2 or more elements | concat(variable, "String", attr('selector',"href")
`attr()`  | selector or variable, string | Gets the attribute value of the given attribute name | `attr('selector',"href")`
`date()` | selector or variable, string inputFormat [, string outputFormat] | Takes the input, formats it with the given input format and formats it either with "yyyy-MM-dd HH:mm:ss" or a given output format | `date('selector',"yyyy-MM-ss")`

##Custom Functions

To write custom functions you have to complete following steps:

 1. Create a class which implements <br>
    `at.plechinger.scrapeql.query.functions.FunctionDefinition`
 2. Register an Instance of the created class with <br>
    `FunctionRepository.repository().define(instanceOfYourClass)`


**Example Concat function**
```java
class ConcatFunction implements FunctionDefinition {

    private static final String NAME = "concat";

    @Override
    public Variable execute(QueryContext context, List<Variable> parameters, Element baseElement) {
        Preconditions.checkArgument(
            parameters.size() > 1, 
            "concat(): must have at least 2 arguments, only has %d", parameters.size()
        );

        StringBuilder builder = new StringBuilder();

        for (Variable var : parameters) {
            if(var instanceof RootAwareVariable){
                ((RootAwareVariable) var).setRoot(baseElement);
            }
            var.execute(context);
            builder.append(var.getValue());
        }

        return new StringVariable(builder.toString());
    }

    @Override
    public String getName() {
        return NAME;
    }

}
```