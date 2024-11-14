Welcome to the FlexPoint wiki!
Table of Contents:
- [More on Http Mocking](#mocking)

### <a name='mocking'></a> More on Http mocking

Purpose of CreateMock
This CreateMock method is designed to create a mock HttpMessageHandler that simulates responses from an API. By specifying a statusCode and content, you can control what kind of response HttpClient will receive when it calls this mocked HttpMessageHandler.

Using `.Protected()`:
How .Protected() Works
Accessing Non-Public Members: .Protected() allows us to access private/protected members of a class by their string names.
Using .Setup within .Protected(),specifies how a protected method should behave when called.
Verifying Calls: We can also verify that a protected method was called with specific parameters.
```cs
private static Mock<HttpMessageHandler> CreateMock(HttpStatusCode statusCode, string content)
{
    var mockHttpMessageHandler = new Mock<HttpMessageHandler>();

    mockHttpMessageHandler.Protected()
        .Setup<Task<HttpResponseMessage>>(
            "SendAsync",
            ItExpr.IsAny<HttpRequestMessage>(),
            ItExpr.IsAny<CancellationToken>())
        .ReturnsAsync(new HttpResponseMessage
        {
            StatusCode = statusCode,
            Content = new StringContent(content, Encoding.UTF8, "application/json")
        });

    return mockHttpMessageHandler;
}
```