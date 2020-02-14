The markup language for Wonka is very basic and meant to be readable by most users.

## Operators
These are the codes that indicate the operation of a single rule (i.e., <eval>).  The grammar of a rule resembles the following:

**<eval id="shorthand_name_of_rule">(DataSource.AttributeName) OPERATOR ('???')</eval>**

**<eval id="shorthand_name_of_rule">(DataSource.AttributeName) OPERATOR (DataSource.OtherAttributeName)</eval>**

**<eval id="shorthand_name_of_rule">(DataSource.AttributeName) OPERATOR ('???', DataSource.OtherAttributeName)</eval>**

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