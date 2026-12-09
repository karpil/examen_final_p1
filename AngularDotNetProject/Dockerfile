FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build
WORKDIR /src
COPY . .
RUN dotnet publish AngularDotNetProject/AngularDotNetProject.API.csproj -c Release -o /out
FROM mcr.microsoft.com/dotnet/aspnet:3.1
WORKDIR /app
COPY --from=build /out .
EXPOSE 5002
ENTRYPOINT ["dotnet","AngularDotNetProject.API.dll"]
