If a fake message executor has not been implemented yet or if you would like to fake the response to simplify a test case you can use one of the following ways to mock the response of your Organization Request:

[Method 1](https://github.com/jordimontana82/fake-xrm-easy/issues/56#issuecomment-285880614):
```csharp
public void Test() 
{
    var context = new XrmFakedContext();

    context.AddExecutionMock<CalculateRollupFieldRequest>(request => 
    {
        var req = request as CalculateRollupFieldRequest; 
        var account = new Entity("account") { 
            ["accountid"] = Guid.NewGuid(), 
            ["pl_actualamount"] = new Microsoft.Xrm.Sdk.Money(123) 
        }; 
        
        var results = new ParameterCollection {{"Entity", account}}; 
        var response = new CalculateRollupFieldResponse() { 
            ResponseName = "CalculateRollupField",
            Results = results
        };
        return response;
     });
}
```

[Method 2](https://github.com/jordimontana82/fake-xrm-easy/issues/56#issuecomment-398030063):
```csharp
context.AddFakeMessageExecutor<Request>(new YourOwnFakeMessageExecutorForThatRequest())
```