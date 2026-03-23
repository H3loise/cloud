
ARG TARGETPLATFORM
ARG TARGETARCH
ARG BUILDPLATFORM

FROM --platform=${BUILDPLATFORM} mcr.microsoft.com/dotnet/sdk:8.0 AS build

RUN echo "BUILDPLATFORM=$BUILDPLATFORM TARGETPLATFORM=$TARGETPLATFORM TARGETARCH=$TARGETARCH"

WORKDIR /source

COPY Worker.csproj ./
# RUN dotnet restore -a $TARGETARCH
RUN dotnet restore -a ${TARGETARCH:-amd64}

COPY . ./
# RUN dotnet publish -c release -o /app -a $TARGETARCH --self-contained false --no-restore
RUN dotnet publish -c release -o /app -a ${TARGETARCH:-amd64} --self-contained false --no-restore

FROM mcr.microsoft.com/dotnet/runtime:8.0

WORKDIR /app
COPY --from=build /app ./

ENTRYPOINT ["dotnet", "Worker.dll"]