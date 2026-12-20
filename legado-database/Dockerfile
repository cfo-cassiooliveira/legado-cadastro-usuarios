# Migrator do banco legado. Contexto de build: raiz do repositório (precisa do backend para o modelo EF).

# Etapa 1: gera o EF migration bundle (executável self-contained para Linux).
# Versões fixadas por digest (OWASP A03): SDK 10.0.405 / SQL Server 2025. Atualize tag e digest juntos.
FROM mcr.microsoft.com/dotnet/sdk:10.0.405@sha256:75e4e163eab3277548a21815b44d3ac4aef3ecfd86150ab7543ba9074555dc2e AS build
WORKDIR /src
COPY dotnet-tools.json Directory.Build.props Directory.Packages.props .editorconfig ./
RUN dotnet tool restore
COPY legado-backend/src/ legado-backend/src/
COPY legado-database/src/ legado-database/src/
# O bundle não restaura sozinho para o runtime alvo.
RUN dotnet restore legado-database/src/Legado.Database -r linux-x64
RUN dotnet ef migrations bundle \
      --project legado-database/src/Legado.Database \
      --startup-project legado-database/src/Legado.Database \
      --self-contained -r linux-x64 --configuration Release \
      --output /out/efbundle

# Etapa 2: reaproveita a imagem do SQL Server apenas pelo sqlcmd (mesma imagem do banco, já baixada).
FROM mcr.microsoft.com/mssql/server:2025-latest@sha256:8b39805405ae65bd6342cc9e848ee8fe33f7af819b85899654610c368ebfb901
# Só o sqlcmd é usado aqui: remove o motor do banco (traz binários Go com CVEs que o Trivy acusa) e aplica as correções do
# Ubuntu que a imagem oficial ainda não tem. O serviço "db" do compose continua com a imagem oficial intacta.
USER root
RUN rm -rf /opt/mssql /opt/mssql-extensibility \
 && apt-get update \
 && apt-get install -y --no-install-recommends --only-upgrade libc-bin libc6 login passwd \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /migrator
# O bundle é single-file e extrai dependências; o home do usuário mssql não é gravável.
ENV DOTNET_BUNDLE_EXTRACT_BASE_DIR=/tmp/efbundle
COPY --from=build --chmod=755 /out/efbundle ./efbundle
COPY --chmod=644 legado-database/scripts/create-app-login.sql legado-database/scripts/create-import-schema.sql ./
COPY --chmod=755 legado-database/scripts/migrate.sh ./
# A imagem do SQL Server já roda como mssql; declarado aqui para não depender do herdado (Trivy DS002).
USER mssql
ENTRYPOINT ["/migrator/migrate.sh"]
