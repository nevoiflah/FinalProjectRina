# Builds the ASP.NET Core API for Render (Docker runtime). Build context: Server/
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY FinalProjectRina.Server.csproj ./
RUN dotnet restore FinalProjectRina.Server.csproj
COPY . ./
RUN dotnet publish FinalProjectRina.Server.csproj -c Release -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/publish ./
# Render routes traffic to port 10000 by default.
ENV ASPNETCORE_HTTP_PORTS=10000
EXPOSE 10000
ENTRYPOINT ["dotnet", "FinalProjectRina.Server.dll"]
