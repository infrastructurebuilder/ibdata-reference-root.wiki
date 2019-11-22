# How does IBData manage endpoint datastores?

IBData considers data to be either Statefull or Stateless.

## Statefull

Statefull data cannot be acquired in a meaningful way except as a [time-based] snapshot.  The data itself is defined by the state that it currently exists in.   To be clear, most data in an enterprise *is* statefull.  A general ledger database is full of the state of the ledger ***right now***.  As such, statefull data is effectively in constant flux. The only reasonable view of it is as an isolated snapshot at some moment in time.  How this works is obviously very different between different types of data sources.  For a file on certain filesystems, you could lock the file and make a copy of it, releasing the lock afterwards.  For a database, the only option might be to put the DB into single-user mode, connect to it, and make an adminstrator-level dump of the DDL and the data.  

But statefull data typically references another kind of data, which changes over time but only at specific instances.  That data is Stateless.  

## Stateless
Stateless data is far more complex to think about than statefull data.  While statefull data is effectively impossible to acquire except as a snapshot, stateless data has immutable value across time.  While that value remains bound to some known processing time, the individual data itself is relevant at that time (after the process).  In order for stateless data to *BE* statless, it must have some temporal/spatial boundaries applied to it.  More simply, it must remain immutable for the time period during which a given copy of it is considered to be statless. 

The most common instance of stateless data is a data lookup. Assume for a moment that we have a relational database, and that database has a transactions table that references a customer table and a product table.  A transaction, in our example, consists of a customer who purchases some quantity of a product.

The tables might look like this

Transaction

| Type | FieldName |
| ---- | ---- |
| date | TransactionDate |
| int  | Customer |
| int  | Product  |
| int  | Quantity |
| float | Price  |

Customer

| Type | FieldName |
| ---- | ---- |
| int  | Id |
| string | Name |

Product

| Type | FieldName |
| ---- | ---- |
| int | Id |
| string | Name |
| string | Descrition |
| float | PricePerUnit |

If I defined the Product and the Customer as being "lookup only data" for a given calendar month, which is to say that I wouldn't add a new one without undergoing a specific stateless generation process, then I could *declare* that the Product and Customer tables are stateless (for a given time period).  This doesn't mean that they don't change.  Only that the changes aren't relevant unless I (somehow) acquire that stateless data.

In this instance, obviously someone could add data to the Customers table, but that would violate our conditions that they remain unmodified across the month.  Suppose then, at the end of the month, we apply a process that does the following:

1. Add new customer data to Customers
1. Create a new stateless customer artifact, which we'll call A-201903
1. Add new products to Products
1. Create a new stateless products artifact.  We'll call this artifact B-201903
1. Drop the Customers table
1. Reload from the newest customers artifact we just created
1. Drop the Products table
1. Reload from the newest products artifact
1. Create a backup artifact of the transactions, as a snapshot of statefull data.  We'll call this artifact X-201903

Since artifacts are, by our definition considered immutable once released, a release of these three artifacts constitutes a "backup" copy of the data at that moment.
The manifest for that backup, which we will call M-201903,  is 
`X-201903 + A-201903 + B-201903`

## Processing

Now consider the next month.  We have no new customers, so we can skip creating a new customer artifact. We have 1 new product, so we need to do the following:

1. Add new products to Products
1. Create a new stateless products artifact.  We'll call this artifact **B-201904**
1. Drop the Customers table
1. Reload from the newest customers artifact we just created
1. Drop the Products table
1. Reload from the newest products artifact
1. Create a backup artifact of the transactions, as a snapshot of statefull data.  We'll call this artifact **X-201904**

The manifest for this backup, M-201904 is now as follows
`X-201904 + A-201903 + B-201904`

Most importantly, if we need to see the state of the database at the end of the previous month, we can reload that data from M-201903.  
If we need to test changes for the new months worth of code, we can reload data from M-201904.  And we can do that in perpetuity.

### That's just a backup

Yes.  An immutable copy of any generative artifact is "just a backup".  And a soufflé is just eggs, bro.  

But it's a backup that has rules applied to it, and strict naming conventions.  The issue with restoration is one of a single point of contact (the M-* artifacts).  The process of generating any given artifact is the production of a backup, but only within the context of the generative process. If the process is ad hoc, then it's technically impossible to repeat it with integrity.


 
# How do I Acquire Data

# How do I create a dataset