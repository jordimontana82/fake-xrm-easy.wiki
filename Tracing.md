When a faked Context is created, it instantiates a fake tracing service. 

Any calls to the tracing service made in your plugins or workflows, the string value of the trace will be appended to the fake tracing service's trace property.

If you want to read the trace, you can call the DumpTrace() method on the fake tracing service, like this:
`
Console.WriteLine(FakeContext.GetFakeTracingService().DumpTrace());
`