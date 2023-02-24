# Part 2 - Minimal API

> The game will be accessible via a REST API implemented with ASP.NET Core.

## A Shared Library

Create a .NET library that will be used both from the backend as well as the frontend.

1. Create a .NET 7 library *CodeBreaker.Shared*
2. Create the GameDTO and MoveDTO types that are used for communication with the frontend

Build the project, create a NuGet package.

## The Minimal API

Create an ASP.NET Core 7 project hosting the *Minimal API*

1. Create a strongly typed high performance logging class `Log` that will be generated from a source generator.
2. Create the service contracts that will be injectes from the Minimal API, `IGameService` and `IMoveService`.
3. Create implementations for the service contracts, `GameService` and `MoveService`.
4. Create group endpoints for the *Minimal API*.
5. Configure middleware to use Swagger and the group endpoint.
6. Configure the DI Container with *Azure App Configuration* and the *Application Insights*.
7. Create a Docker image

## The Log Class
    
 ```csharp
 public static partial class Log
{
    [LoggerMessage(
        EventId = 3000,
        Level = LogLevel.Error,
        Message = "{message}")]
    public static partial void Error(this ILogger logger, Exception ex, string message);

    [LoggerMessage(
        EventId = 4000,
        Level = LogLevel.Information,
        Message = "Started a game `{game}`")]
    public static partial void GameStarted(this ILogger logger, string game);

    [LoggerMessage(
        EventId = 4001,
        Level = LogLevel.Information,
        Message = "Game `{game}` has ended")]
    public static partial void GameEnded(this ILogger logger, string game);

    [LoggerMessage(
        EventId = 4002,
        Level = LogLevel.Information,
        Message = "Received a move with {move}, returing {result}")]
    public static partial void SetMove(this ILogger logger, string move, string result);

    [LoggerMessage(
        EventId = 4005,
        Level = LogLevel.Warning,
        Message = "Game {id} not found in database")]
    public static partial void GameIdNotFound(this ILogger logger, Guid id);

    [LoggerMessage(
        EventId = 4006,
        Level = LogLevel.Information,
        Message = "Requesting game report for {date}")]
    public static partial void GameReport(this ILogger logger, string date);

    [LoggerMessage(
        EventId = 4007,
        Level = LogLevel.Information,
        Message = "Requesting detailed game report for {id}")]
    public static partial void DetailedGameReport(this ILogger logger, Guid id);
}
```

## The Game DTOs

```csharp
public record class GameDto(
    Guid GameId,
    IReadOnlyList<string> Code,
    int Holes,
    IReadOnlyList<string> Colors,
    int MaxMoves,
    string Username,
    DateTime Start,
    DateTime? End,
    IEnumerable<MoveDto> Moves
);

public readonly record struct GetGamesResponse(IEnumerable<GameDto> Games);

public readonly record struct GetGameResponse(GameDto Game);

public readonly record struct CreateGameResponse(GameDto Game);

public readonly record struct CreateGameRequest(
    string Username,
    string GameType
);
```
## The Move DTOs

```csharp
public record class MoveDto(
    int MoveNumber,
    IReadOnlyList<string> GuessPegs,
    KeyPegsDto? KeyPegs
);

public readonly record struct CreateMoveResponse(
    KeyPegsDto KeyPegs,
    bool Ended,
    bool Won
);

public readonly record struct CreateMoveRequest(IReadOnlyList<string> GuessPegs);

public readonly record struct KeyPegsDto(
    int Black,
    int White
);
```

## The IGameService Contract

```csharp
public interface IGameService
{
    ValueTask<Game?> GetAsync(Guid id);
    
    IAsyncEnumerable<Game> GetByDate(DateOnly date);

    IAsyncEnumerable<Game> GetByDate(DateTime date);

    Task<Game> CreateAsync(string username);
}
```	

## The IMoveService Contract

```csharp
public interface IMoveService
{
    Task<Game> CreateMoveAsync(Guid gameId, Move move);
}
```

## The GameService Implementation

```csharp
public class GameService : IGameService
{
	private readonly ICodeBreakerRepository _repository;

	private readonly ILogger _logger;

	public GameService(ICodeBreakerRepository repository, ILogger<GameService> logger)
	{
		_repository = repository;
		_logger = logger;
	}

    public virtual IAsyncEnumerable<Game> GetByDate(DateTime date) =>
        GetByDate(DateOnly.FromDateTime(date));


    public virtual IAsyncEnumerable<Game> GetByDate(DateOnly date) =>
        _repository.GetGamesByDateAsync(date);

	public virtual async ValueTask<Game?> GetAsync(Guid id) =>
        await _repository.GetGameAsync(id, false);

    public virtual async Task<Game> CreateAsync(string username)
	{
		Game game = CreateWithRandomCode(username);
        await _repository.CreateGameAsync(game);
        _logger.GameStarted(game.ToString());
		return game;
	}

    // This should be outsourced into a factory
    private static Game CreateWithRandomCode(string username)
    {
        var holes = 4;
        var colors = new string[] { Black, White, Red, Green, Blue, Yellow };
        return new()
        {
            GameId = Guid.NewGuid(),
            Username = username,
            Code = CreateRandomCode(holes, colors),
            Start = DateTime.Now,
            Colors = colors,
            MaxMoves = 12
        };
    }

    private static IReadOnlyList<string> CreateRandomCode(int holes, ICollection<string> colors)
    {
        var pegs = new string[holes];

        for (int i = 0; i < holes; i++)
        {
            int index = Random.Shared.Next(colors.Count);
            pegs[i] = colors.ElementAt(index);
        }

        return pegs;
    }
}
```

## The MoveService Implementation

```csharp
public class MoveService : IMoveService
{
	private readonly ICodeBreakerRepository _repository;

	private readonly ILogger _logger;

	public MoveService(ICodeBreakerRepository repository, ILogger<GameService> logger)
    {
        _repository = repository;
        _logger = logger;
    }

    public virtual async Task<Game> CreateMoveAsync(Guid gameId, Move move)
    {
        Game game = await _repository.GetGameAsync(gameId) ?? throw new GameNotFoundException($"Game with id {gameId} not found");
        game.ApplyMove(move);
        await _repository.UpdateGameAsync(game);
        _logger.SetMove(move.ToString() ?? string.Empty, move.KeyPegs?.ToString() ?? string.Empty);
        return game;
    }
}
```

## Endpoints for the Minimal API

```csharp
internal static class GameEndpoints
{
    public static void MapGameEndpoints(this IEndpointRouteBuilder routes)
    {
        var group = routes.MapGroup("/games").WithTags(nameof(Game));

        group.MapGet("/", (
            [FromQuery] DateTime date,
            [FromServices] IGameService gameService
        ) =>
        {
            IAsyncEnumerable<GameDto> games = gameService
                .GetByDate(date)
                .Select(g => g.ToDto());
            return TypedResults.Ok(new GetGamesResponse(games.ToEnumerable()));
        })
        .WithName("GetGames")
        .WithSummary("Get games by the given date")
        .WithOpenApi(x =>
        {
            x.Parameters[0].Description = "The of date to get the games from. (e.g. 2022-01-01)";
            return x;
        });

        // Get game by id
        group.MapGet("/{gameId:guid}", async Task<IResult> (
            [FromRoute] Guid gameId,
            [FromServices] IGameService gameService
        ) =>
        {
            Game? game = await gameService.GetAsync(gameId);

            if (game is null)
                return TypedResults.NotFound();

            return TypedResults.Ok(new GetGameResponse(game.ToDto()));
        })
        .WithName("GetGame")
        .WithSummary("Gets a game by the given id")
        .WithOpenApi(x =>
        {
            x.Parameters[0].Description = "The id of the game to get";
            return x;
        });

        // Create game
        group.MapPost("/", async (
            [FromBody] CreateGameRequest req,
            [FromServices] IGameService gameService) =>
        {
            Game game = await gameService.CreateAsync(req.Username);
            return TypedResults.Created($"/games/{game.GameId}", new CreateGameResponse(game.ToDto()));
        })
        .WithName("CreateGame")
        .WithSummary("Creates and starts a game")
        .WithOpenApi(x =>
        {
            x.RequestBody.Description = "The data of the game to create";
            return x;
        });

        // Create move for game
        group.MapPost("/{gameId:guid}/moves", async Task<IResult> (
            [FromRoute] Guid gameId,
            [FromBody] CreateMoveRequest req,
            [FromServices] IMoveService moveService) =>
        {
            Game game;
            Move move = new()
            {
                MoveNumber = 0,
                GuessPegs = req.GuessPegs,
            };

            try
            {
                game = await moveService.CreateMoveAsync(gameId, move);
            }
            catch (GameNotFoundException)
            {
                return TypedResults.NotFound();
            }

            KeyPegs? keyPegs = game.GetLastKeyPegsOrDefault();

            if (keyPegs is null)
                return TypedResults.BadRequest("Could not get keyPegs");

            return TypedResults.Ok(new CreateMoveResponse(((KeyPegs)keyPegs).ToDto(), game.Ended, game.Won));
        })
        .WithName("CreateMove")
        .WithSummary("Creates a move for the game with the given id")
        .WithOpenApi(x =>
        {
            x.Parameters[0].Description = "The id of the game to create a move for";
            x.RequestBody.Description = "The data for creating the move";
            return x;
        });
    }
}
```

## Configure Middleware

```csharp
var app = builder.Build();

app.UseCors(AllowCodeBreakerOrigins);
app.UseRequestDecompression();

app.UseSwagger();
app.UseSwaggerUI();

app.MapGameEndpoints();

app.Run();
```

## The DI Container

```csharp
DefaultAzureCredential azureCredential = new();

var builder = WebApplication.CreateBuilder(args);

// AppConfiguration
builder.Configuration.AddAzureAppConfiguration(options =>
{
    string endpoint = builder.Configuration.GetRequired("AzureAppConfigurationEndpoint");
    options.Connect(new Uri(endpoint), azureCredential)
        .Select(KeyFilter.Any, LabelFilter.Null)
        .Select(KeyFilter.Any, builder.Environment.EnvironmentName)
        .ConfigureKeyVault(vault => vault.SetCredential(azureCredential));
});
builder.Services.AddAzureAppConfiguration();

// ApplicationInsights
builder.Services.AddApplicationInsightsTelemetry(options =>
{
    options.ConnectionString = builder.Configuration.GetRequired("ApiService:ApplicationInsights:ConnectionString");
});
builder.Services.AddSingleton<ITelemetryInitializer, ApplicationInsightsTelemetryInitializer>();

// Swagger/EndpointDocumentation
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Database
builder.Services.AddDbContext<ICodeBreakerRepository, CodeBreakerContext>(options =>
{
    string accountEndpoint = builder.Configuration.GetRequired("ApiService:Cosmos:AccountEndpoint"); // instead of:  string accountEndpoint = builder.Configuration["ApiService:Cosmos:AccountEndpoint"] ?? throw new ConfigurationNotFoundException("ApiService:Cosmos:AccountEndpoint configuration is not available");
    string databaseName = builder.Configuration.GetRequired("ApiService:Cosmos:DatabaseName");
    options.UseCosmos(accountEndpoint, azureCredential, databaseName);
});

// Application Services
builder.Services.AddScoped<IGameService, GameService>();
builder.Services.AddScoped<IMoveService, MoveService>();
```
