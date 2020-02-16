The markup language for Wonka is very basic and meant to be readable by most users.

## Operators
These are the codes that indicate the operation of a single rule (i.e., <eval>).  The grammar of a rule resembles the following:

**&lt;eval id="shorthand_name_of_rule1"&gt;(DataSourceId.AttributeName) OPERATOR ('LiteralVal')&lt;/eval&gt;**

**&lt;eval id="shorthand_name_of_rule2"&gt;(DataSourceId.AttributeName) OPERATOR (DataSource.OtherAttributeName)&lt;/eval&gt;**

**&lt;eval id="shorthand_name_of_rule3"&gt;(DataSourceId.AttributeName) OPERATOR ('LiteralVal', DataSourceId.OtherAttributeName)&lt;/eval&gt;**

Where the LHV (i.e., left-hand value) is always an Attribute and the RHV (i.e., right-hand value) of the rule can be a literal value, an Attribute, or a set of values that can be combination of literal values and Attributes.

Below is a list of available operators that are ready to use:

* **POPULATED** --> Detects whether the data point is populated.
* **!=** --> Indicates whether the data point does not equal the string value of the RHV.
* **==** --> Indicates whether the data point does equal the string value of the RHV.
* **IN** --> Indicates whether the data point is found within the set of values in the RHV.
* **GT** --> Indicates whether the LHV numeric value is greater than the RHV numeric value.
* **LT** --> Indicates whether the LHV numeric value is less than the RHV numeric value.
* **GE** --> Indicates whether the LHV numeric value is greater than or equal to the RHV numeric value.
* **LE** --> Indicates whether the LHV numeric value is less than or equal to the RHV numeric value.
* **EQ** --> Indicates whether the LHV numeric value is equal to the RHV numeric value.
* **IS BEFORE** --> Indicates whether the LHV date value is less than the RHV date value.
* **IS AFTER** --> Indicates whether the LHV date value is greater than the RHV date value.
* **IS AROUND** --> Indicates whether the LHV date value is 24 hours before or 24 hours after the RHV date value.
* **IS ALMOST** --> Indicates whether the LHV date value is within 24 hours before the RHV date value.
* **ASSIGN** --> Assigns the LHV to the value of the RHV.
* **ASSIGN_SUM** --> Assigns the LHV to the sum of the values in the RHV, which should be a set of numeric values.
* **ASSIGN_DIFF** --> Assigns the LHV to the arithmetic difference of the values in the RHV, which should be a set of numeric values.
* **ASSIGN_PROD** --> Assigns the LHV to the arithmetic product of the values in the RHV, which should be a set of numeric values.
* **ASSIGN_QUOT** --> Assigns the LHV to the arithmetic quotient of the values in the RHV, which should be a set of numeric values.

You can use the "NOT" operator in front of the following operations, to test the negation of the comparison: (POPULATED, IN, GT, LT, GE, LE, EQ).  You can use the "NOT" operator in the date comparisons as well, but it should be placed in the middle for better legibility (i.e., IS NOT BEFORE).

These operators are not yet supported, but there are tentative plans to support them:

* **EXISTS AS**
* **DEFAULT**

Using the extensibility of the Wonka engine, you can also create your own custom operators, which are then attached to a C# delegate supplied by you.  Let's say that you define a custom operator called 'DoSomethingSpecial', which then accepts a parameter list of 3 values.  Your usage of the operator would then result in a rule resembling the following:

**&lt;eval id="shorthand_name_of_rule4"&gt;(DataSourceId.AttributeName) DoSomethingSpecial ('LiteralVal1', DataSourceId.OtherAttributeName, 'LiteralVal2')&lt;/eval&gt;**
