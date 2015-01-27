Welcome to the C-StoreProceadureModelBinding wiki!
These classes can help you to do easier the excecution of Stored Procedures.
The execution of the stored procedure will be reader by a DataReader (as in the tradicional way),
but the result of you store proceadure will be binded to a simple model.
Just now, the data types verified are:
`Int16, Int32, Int34, string, date, datetime and bit.`
The c# model, isn't supporting virutal.

***

**> Example of usage:**
First one, you need develop your stored procedure, like this:

`Select a.Id, a.Store, b.price as Price, c.quantity as Quantity, d.LastUpdate as Updated` .... (you can add more operation, like GROUP BY, ORDER BY, WHERE, INNER JOIN, etc),
the most important are the column name results.

For this case, you need create a model similar to:

`public class MyProductModel()`
`{`
	`public int Id {get; set; }    `
	`public string Store {get; set; }    `
	`public double Price {get; set; }    `
	`public int Quantity {get; set; }    `
	`publlic DateTime Updated {get; set; }    `
`}`

As you can see, the name of you MyModel properties are exactly the same than the returned for the Stored Procedure.

Now, you develop the structure to send the parameter values to your stored procedure:

`public class MyRepository`
`{`
    `public List<MyProductModel> GetAllMyProducts()`
    `{`
            `private List<Generic> _generic;`
            `_generic = new List<Generic>`
                                `{`
                                    `new Generic`
                                        `{`
                                            `Key = "@phase", Type = SqlDbType.Int, Value = "207"`
                                        `},`
                                    `new Generic`
                                        `{`
                                            `Key = "@state", Type = SqlDbType.Text, Value = "Active"`
                                        `},`
                                    `new Generic`
                                        `{`
                                            `Key = "@minprice", Type = SqlDbType.Decimal, Value = 1.5`
                                        `}`
                                `};        `
            `return DataReaderT.ReadStoredProceadures<MyProductModel>(MyDbContextInstance, "dbo.GetAllTheProducts", _generic);`
    `}`
`}`


***

**DataReaderT.ReadStoredProcedures takes 3 parameters:**
_DbContextIntance_: It's an instance of your DataContext, is the type: System.Data.Entity.DbContext
The second one: _it's the stored proceadure name._
The third one: _it's the list of your parameters._


And the result of your stored procedure will be binded to your model.



