# Part 2 - Docker

> The game and a bot service will run locally using Docker Desktop.

This requires installation of **Docker Desktop**.

## Dockerfile

With the Games Service, create a Dockerfile.

```dockerfile
#See https://aka.ms/customizecontainer to learn how to customize your debug container and how Visual Studio uses this Dockerfile to build your images for faster debugging.

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
USER app
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Codebreaker.GameAPIs.csproj", "."]
RUN dotnet restore "./Codebreaker.GameAPIs.csproj"
COPY . .
WORKDIR "/src/."
RUN dotnet build "Codebreaker.GameAPIs.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
RUN dotnet publish "Codebreaker.GameAPIs.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Codebreaker.GameAPIs.dll"]
```

## Docker Image

Build a docker image for the games service

`docker build . -t codebreaker/gameapis:3.5.1 -t codebreaker/gameapis:latest`

The Bot service doesn't have a Dockerfile, but here we'll use dotnet publish. Update the project file with these changes:

```xml
<PropertyGroup>   
  <ContainerImageTags>3.5.1;latest</ContainerImageTags>
</PropertyGroup>

<ItemGroup>
  <ContainerPort Include="8080" Type="tcp" />    
</ItemGroup>
```

`dotnet publish Codebreaker.Bot.csproj --os linux --arch x64 /t:PublishContainer -c Release -p:ContainerRepository=codebreaker/bot`

## Run the services

Start the games API and the bot service.

`docker run`

Monitor

`docker container logs`

## Docker Compose

Create a Docker Compose file to start both services.

```yaml
services:
  codebreaker.gameapis:
    image: codebreaker/gamesapi:latest
    container_name: codebreaker.gameapis
    hostname: gamesapi
    ports:
      - "8080:8080"
  codebreaker.bot:
    image: codebreaker/bot:latest
    container_name: codebreaker.bot
    depends_on:
      - codebreaker.gameapis
    hostname: gamesbot
    ports:
      - "8081:8080"
    env-file:
      - gamesbot.env
```

Start the services, invoke the swagger link to the bot service, start multiple games, and monitor the console output from the services.

`docker compose up -d`

