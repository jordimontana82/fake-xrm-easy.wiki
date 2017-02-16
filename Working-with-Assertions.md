Unit tests can be broken down into three sections:
* Arrange - Initialize objects and set the value of the data that is used by the method under test.
* Act - Invoke the method under test with.
* Assert - Verify that the action of the method under test behaves as expected.

_NB The syntax used to demonstrate here is the MSTest assertion syntax. This may be slightly different if you are using NUnit or another unit testing framework, but the basic principles still hold true._
 
### Example 1 - Basic Assertions

**Assert that something is true**
```c#
// Assert that the Target Entity contains a particular attribute
Assert.IsTrue(this.Target.Contains("bsp_postcode"));
```
**Assert that two values are equal**
```c#
// Assert that the value of an attribute in the target is as expected
Assert.AreEqual(this.Target["bsp_postcode"], expectedPostcode);
```

### Example 2 - Asserting that certain things have happened
This is where the value of a mocking framework like fakeItEasy really comes through. Mocked objects register all method calls made during a Unit Test and we can then use this to assert that certain calls have been made, or not made. We can specify how many times they should have occurred, and with which parameter values.

**Assert that a particular method was called**
```c#
//// Update should have been called, just once, no matter which entity was updated
A.CallTo(() => this.Service.Update(A<Entity>._)).MustHaveHappened(Repeated.Exactly.Once);
```

**Assert that a particular method was not called**
```c#
//// Update should not have been called on any entity
A.CallTo(() => this.Service.Update(A<Entity>._)).MustHaveHappened(Repeated.Exactly.Never);
```

**Assert that a particular method (with more than one parameter) was not called**
```c#
//// Retrieve should not have been called
A.CallTo(() => this.Service.Retrieve(A<String>._, A<Guid>._, A<ColumnSet>._)).MustHaveHappened(Repeated.Never);
```

**Assert that a particular method was called with a certain parameter**
```c#
//// Update should have been called, just once, on an entity called "bsp_college" 
A.CallTo(() => this.Service.Update(A<Entity>.That.Matches(q => q.LogicalName == "bsp_college"))).MustHaveHappened(Repeated.Exactly.Once);
```

**Assert that a particular method was called with a parameter that matches certain criteria**
```c#
//// Update should have been called, just once, and the entity should contain an attribute called "bsp_comments"
A.CallTo(() => this.Service.Update(A<Entity>.That.Matches(a => a.Contains("bsp_comments")))).MustHaveHappened(Repeated.Exactly.Once);
```

**Assert that a particular method was called with a parameter that matches certain criteria**
```c#
//// Update should have been called, just once, and the entity should contain an attribute called "name" with a value the same as the "expectedName" variable
A.CallTo(() => service.Create(A<Entity>.That.Matches(a => a["name"].ToString() == expectedName))).MustHaveHappened(Repeated.Exactly.Once);
```

**Assert that a particular method was called with multiple parameters**
```c#
// Associate method has been called once, for the relationship "teamroles_association", no matter what other parameters were used
A.CallTo(() => this.Service.Associate(A<String>._, A<Guid>._, A<Relationship>.That.Matches(q => q.SchemaName == "teamroles_association"), A<EntityReferenceCollection>._)).MustHaveHappened(Repeated.Exactly.Once);
```

**Assert that a particular method was called a certain number of times**

```c#
// Create method must have been called twice
A.CallTo(() => service.Create(A<Entity>._)).MustHaveHappened(Repeated.Exactly.Twice);

// Create method must have been called at least twice
A.CallTo(() => service.Create(A<Entity>._)).MustHaveHappened(Repeated.AtLeast.Twice);

// Create method must have been called exactly 10 times
A.CallTo(() => service.Create(A<Entity>._)).MustHaveHappened(Repeated.Exactly.Times(10));
```


