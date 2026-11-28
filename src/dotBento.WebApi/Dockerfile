FROM mcr.microsoft.com/dotnet/aspnet:11.0 AS base
WORKDIR /app
EXPOSE 8080
EXPOSE 8081
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*

FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

COPY src/dotBento.WebApi/dotBento.WebApi.csproj dotBento.WebApi/
COPY src/dotBento.EntityFramework/dotBento.EntityFramework.csproj dotBento.EntityFramework/
COPY src/dotBento.Infrastructure/dotBento.Infrastructure.csproj dotBento.Infrastructure/
COPY src/dotBento.Domain/dotBento.Domain.csproj dotBento.Domain/

RUN dotnet restore "dotBento.WebApi/dotBento.WebApi.csproj"

COPY src/dotBento.WebApi/ dotBento.WebApi/
COPY src/dotBento.EntityFramework/ dotBento.EntityFramework/
COPY src/dotBento.Infrastructure/ dotBento.Infrastructure/
COPY src/dotBento.Domain/ dotBento.Domain/

WORKDIR /src/dotBento.WebApi

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "dotBento.WebApi.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false --no-restore

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 CMD curl --fail --silent --show-error --max-time 5 http://127.0.0.1:8080/health || exit 1
ENTRYPOINT ["dotnet", "dotBento.WebApi.dll"]
