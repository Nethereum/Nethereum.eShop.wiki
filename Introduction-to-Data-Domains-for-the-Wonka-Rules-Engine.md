In order for the Wonka rules engine to be instantiated with the XML markup rules, the user must first instantiate the data domain.  This domain establishes the lexicon that is used when writing the rules in order to refer to specific data points.  For example, the following rule:

**&lt;eval id="pop1"&gt;(N.BankAccountName) POPULATED&lt;/eval>&gt;**

mentions the data point 'BackAccountName', which must be defined beforehand (the data type, the length, etc.).  We refer to these data points as Attributes.  The user can define these Attributes by manually adding them or by supplying a data source that can be ingested.  Once the data domain has been established, the user can then use Attributes to create a record (i.e., WonkaProduct) that can be submitted to this rules engine, which will evaluate (and possibly manipulate) the record through the execution of a RuleTree.

The "N" portion before the Attribute (as seen above) refers to the Data Source, which we will describe farther below.

## Ways to Instantiate a Data Domain

In order for an user to manually define the data domain, they must create a class that implements the IMetadataRetrievable interface and supply it via the CreateInstance() method:

** WonkaRefEnvironment.CreateInstance(bool bAllMetadataData, IMetadataRetrievable pMetadataRetrievable) **

However, in the case that the user understandably does not want to manually define the data domain, there are various ways to leverage provided functionality found in the libraries, including the following:

* WonkaRefDeserializeLocalSource --> This class (that implements the IMetadataRetrievable interface) will provide the data domain by deserializing a XML file that describes all intended Attributes.
* WonkaImportFactory.ImportSource(string psDatabaseTable, SqlConnection poDbConn) --> This method will examine the columns of the table 'psDatabaseTable' and return an instance of WonkaImportSource (that implements IMetadataRetrievable), which will describe all intended Attributes.

## Using the Data Domain to Create Records

Once the data domain has been defined, you can use refer to the Attributes when creating the records that will be consumed by the rules engine.