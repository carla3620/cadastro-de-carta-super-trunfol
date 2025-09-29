using Azure;
using Azure.AI.Inference;


var endpoint = new Uri("https://models.github.ai/inference");
var credential = new AzureKeyCredential(System.Environment.GetEnvironmentVariable("GITHUB_TOKEN"));
var model = "cohere/cohere-command-a";

var client = new ChatCompletionsClient(
    endpoint,
    credential,
    new AzureAIInferenceClientOptions());

var requestOptions = new ChatCompletionsOptions()
{
    Messages =
    {
        new ChatRequestSystemMessage("You are a helpful assistant."),
        new ChatRequestUserMessage("What is the capital of France?"),
    },
    Temperature = 1.0f,
    NucleusSamplingFactor = 1.0f,
    MaxTokens = 1000,
    Model = model
};

Response<ChatCompletions> response = client.Complete(requestOptions);
System.Console.WriteLine(response.Value.Content);

