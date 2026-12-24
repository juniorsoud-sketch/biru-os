# Biru OS — ISO Live instalável

Biru OS é uma distribuição baseada no Debian 13 Trixie amd64, com sessão gráfica própria GTK/Openbox, aplicações próprias, Wine e instalador Calamares.

## Gerar a ISO

1. Baixe `Biru_OS_Alpha_Rev6_Source.tar.gz` na conversa do projeto.
2. Envie esse arquivo para a raiz deste repositório, mantendo exatamente esse nome.
3. O GitHub Actions iniciará automaticamente **Build Biru OS Live ISO**.
4. Acompanhe a execução em **Actions**. A ISO será publicada como artefato somente se a compilação e as verificações terminarem sem erro.

A imagem pretendida é híbrida BIOS/UEFI. O pendrive inicia em modo Live, e a área de trabalho apresenta o atalho **Instalar Biru OS**, que abre o Calamares.

## Estado atual

O código-fonte passou em validações estáticas. A ISO ainda não foi compilada nem testada em uma máquina virtual ou computador físico. Não é considerada pronta para instalação até a compilação e os testes de boot, sessão gráfica, rede, áudio, instalador e primeiro boot serem concluídos.

## Requisitos para testes finais

- Inicialização Live em BIOS e UEFI
- Entrada automática no desktop Biru
- Wi-Fi, áudio, vídeo e armazenamento
- Abertura do Calamares a partir do desktop Live
- Instalação em disco de teste e primeiro boot do sistema instalado
- Execução de formatos Windows suportados pelo Wine

A compatibilidade de aplicativos Windows varia por programa e não é garantida universalmente.
