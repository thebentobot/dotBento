FROM mcr.microsoft.com/dotnet/runtime:11.0 AS base
RUN apt-get update \
    && apt-get install -y --no-install-recommends libfontconfig1 \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:11.0.100 AS build
WORKDIR /src
COPY global.json .
COPY ["src/dotBento.Bot/dotBento.Bot.csproj", "dotBento.Bot/"]
COPY ["src/dotBento.Domain/dotBento.Domain.csproj", "dotBento.Domain/"]
COPY ["src/dotBento.EntityFramework/dotBento.EntityFramework.csproj", "dotBento.EntityFramework/"]
COPY ["src/dotBento.Infrastructure/dotBento.Infrastructure.csproj", "dotBento.Infrastructure/"]
RUN dotnet restore "dotBento.Bot/dotBento.Bot.csproj"
COPY ["src/dotBento.Bot", "dotBento.Bot/"]
COPY ["src/dotBento.Domain", "dotBento.Domain/"]
COPY ["src/dotBento.EntityFramework", "dotBento.EntityFramework/"]
COPY ["src/dotBento.Infrastructure", "dotBento.Infrastructure/"]
WORKDIR "/src/dotBento.Bot"

FROM build AS publish
RUN dotnet publish "dotBento.Bot.csproj" -c Release -o /app/publish --no-restore

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
HEALTHCHECK --interval=30s --timeout=10s --start-period=120s --retries=5 CMD find healthcheck -mmin -1
ENTRYPOINT ["dotnet", "dotBento.Bot.dll"]
