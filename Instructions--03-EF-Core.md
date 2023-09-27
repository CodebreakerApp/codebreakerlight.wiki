# Part 1 - EF Core

> Instead of using the  The game and game moves will be added to the database. With every move, an update is done. Games played can be retrieved.

Create a .NET library with the model types that are used to store in the database, and 

1. Create a .NET 7 Library
2. Create a `Game` and a `Move` type with members required.
3. Add the NuGet package `Microsoft.EntityFrameworkCore.Cosmos`
4. Create the EF Core context type `CodeBreakerContext`
5. Create a configuration to configure the builder for the `Game` type
5. Create the interface `ICodeBreakerRepository`
6. Implement the interface with the context type

Build the project, create a Nuget package.

> The sample repository creates a NuGet package using a GitHub action and publishes the NuGet package to **Azure Artifacts**.

## The Game type

```csharp
public class Game
{   
    public required Guid GameId { get; init; }
    public required string Username { get; init; }
    public required IReadOnlyList<string> Code { get; init; }
    public required DateTime Start { get; init; }
    public DateTime? End { get; set; }
    public int Holes => Code.Count;
    public IReadOnlyList<string> Colors { get; init; } = new string[] { Black, White, Red, Green, Blue, Yellow };
    public int MaxMoves { get; init; } = 12;
    public bool Ended => End != null;
    public bool Won => Moves.LastOrDefault()?.KeyPegs?.Black == Holes;
    public IList<Move> Moves { get; init; } = new List<Move>();

    public override string ToString() =>
        $"{GameId} for {Username}, {string.Join("..", Code)}";
}
```
## The Move type

```csharp
public class Move
{
    /// <summary>
    /// The number/index of this move in the <see cref="Game"/>.
    /// </summary>
    public required int MoveNumber { get; set; }

    /// <summary>
    /// The pegs guessed by the player in this move.
    /// </summary>
    public required IReadOnlyList<string> GuessPegs { get; init; }

    /// <summary>
    /// The result pegs/key pegs for this move.
    /// </summary>
    public KeyPegs? KeyPegs { get; set; }

    public override string ToString() =>
        $"{MoveNumber}, {string.Join("..", GuessPegs)}";
}

public record struct KeyPegs(int Black, int White)
{
    [IgnoreDataMember]
    public int Total => Black + White;
}
```

## The CodeBreakerContext

```csharp
public class CodeBreakerContext : DbContext, ICodeBreakerRepository
{
    private readonly ILogger _logger;
    public CodeBreakerContext(DbContextOptions<CodeBreakerContext> options, ILogger<CodeBreakerContext> logger) : base(options)
    {
        _logger = logger;
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasDefaultContainer("GameContainer");
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(GameDbConfiguration).Assembly);
    }

    public DbSet<Game> Games => Set<Game>();

    //...
}
```

## Configuration of the Game Type

```csharp
public class GameDbConfiguration : IEntityTypeConfiguration<Game>
{
    public void Configure(EntityTypeBuilder<Game> builder)
    {
        builder.HasKey(x => x.GameId);
        builder.HasPartitionKey(x => x.GameId);
    }
}
```

## The interface for the Repository

```csharp
public interface ICodeBreakerRepository
{
    Task CreateGameAsync(Game game);
    Task<Game?> GetGameAsync(Guid gameId, bool withTracking = true);
    IAsyncEnumerable<Game> GetGamesByDateAsync(DateOnly date);
    public IAsyncEnumerable<Game> GetGamesByDateAsync(DateTime date) =>
        GetGamesByDateAsync(DateOnly.FromDateTime(date));
    Task UpdateGameAsync(Game game);
}
```

## The context with the implemented interface

```csharp
public class CodeBreakerContext : DbContext, ICodeBreakerRepository
{
    private readonly ILogger _logger;

    public CodeBreakerContext(DbContextOptions<CodeBreakerContext> options, ILogger<CodeBreakerContext> logger) : base(options)
    {
        _logger = logger;
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasDefaultContainer("GameContainer");
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(GameDbConfiguration).Assembly);
    }

    public DbSet<Game> Games => Set<Game>();

    public async Task CreateGameAsync(Game game)
    {
        Games.Add(game);
        await SaveChangesAsync();
        _logger.LogInformation("Created game with id {gameId}", game.GameId);
    }

    public async Task UpdateGameAsync(Game game)
    {
        Games.Update(game);
        await SaveChangesAsync();
        _logger.LogInformation("Updated game with id {gameId}", game.GameId);
    }

    public async Task DeleteGameAsync(Guid gameId)
    {
        Game game = await GetGameAsync(gameId, false) ?? throw new GameNotFoundException($"Game with id {gameId} not found");
        Games.Remove(game);
        await SaveChangesAsync();
    }

    public async Task CancelGameAsync(Guid gameId)
    {
        Game game = await GetGameAsync(gameId, true) ?? throw new GameNotFoundException($"Game with id {gameId} not found");
        game.End = DateTime.Now;
        await SaveChangesAsync();
    }

    public Task<Game?> GetGameAsync(Guid gameId, bool withTracking = true) =>
        Games
            .AsTracking(withTracking ? QueryTrackingBehavior.TrackAll : QueryTrackingBehavior.NoTracking)
            .WithPartitionKey(gameId.ToString())
            .SingleOrDefaultAsync(g => g.GameId == gameId);

    public IAsyncEnumerable<Game> GetGamesByDateAsync(DateOnly date)
    {
        DateTime begin = new (date.Year, date.Month, date.Day);
        DateTime end = new (date.Year, date.Month, date.Day + 1);

        return Games
            .AsNoTracking()
            .Where(x => x.Start >= begin && x.Start < end)
            .OrderByDescending(x => x.Start)
            .Take(100)
            .AsAsyncEnumerable();
    }
}
```



