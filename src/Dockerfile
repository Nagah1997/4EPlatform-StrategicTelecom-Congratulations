FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /source
COPY . .
# # copy csproj and restore as distinct layers

RUN dotnet restore API/4EPlatform-CongratsManagement/_4EPlatform-CongratsManagement.API.csproj

RUN dotnet restore Core/4EPlatform.Application/_4EPlatform.Application.csproj

RUN dotnet restore Core/4EPlatform.Domain/_4EPlatform.Domain.csproj

RUN dotnet restore Core/4EPlatForm.Infrastrucure/_4EPlatForm.Infrastrucure.csproj

# # copy everything else and build app
WORKDIR /source/API/4EPlatform-CongratsManagement
# RUN dotnet build -c Release -o /app/build

# FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

# # final stage/image
COPY --from=build /app ./

WORKDIR /app/publish
# # Start the application
ENTRYPOINT ["dotnet", "_4EPlatform-CongratsManagement.API.dll"]