# 🚀 Primeiro Projeto Git
# 📦 Dockerfile de exemplo

# 🐧 Imagem base
FROM alpine:3.20

# 👤 Informações do projeto
LABEL maintainer="Seu Nome"
LABEL project="Primeiro Projeto Git"
LABEL version="1.0"

# 📁 Diretório de trabalho
WORKDIR /app

# 📝 Cria um arquivo de exemplo
RUN echo "🚀 Bem-vindo ao meu primeiro projeto Git!" > projeto.txt

# 🔍 Exibe o conteúdo do arquivo ao iniciar o container
CMD ["cat", "/app/projeto.txt"]
