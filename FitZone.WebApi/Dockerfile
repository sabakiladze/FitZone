FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /srv

COPY FitZone.WebApi/FitZone.WebApi.csproj                   FitZone.WebApi/
COPY FitZone.Application/FitZone.Application.csproj         FitZone.Application/
COPY FitZone.Domain/FitZone.Domain.csproj                   FitZone.Domain/
COPY FitZone.Infrastructure/FitZone.Infrastructure.csproj   FitZone.Infrastructure/

RUN dotnet restore FitZone.WebApi/FitZone.WebApi.csproj
COPY . .
RUN dotnet publish FitZone.WebApi/FitZone.WebApi.csproj -c Release -o out/ --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /srv/out .
USER app
ENTRYPOINT ["dotnet", "FitZone.WebApi.dll"]