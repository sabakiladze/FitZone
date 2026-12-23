FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /srv
COPY *.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o out/ --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /srv/out .
USER app
ENTRYPOINT ["dotnet", "FitZone.Web.dll"]