# Passo a passo da Compilação e Execução do Driver Mínimo

1. **Clonar o Projeto**

Clone o repositório do projeto para o ambiente local: `git clone https://github.com/Odalisio-Neto/Hands-On-Linux.git`

2. **Encontrar o Driver**

Localizamos o arquivo do driver em smartlamp-kernel-module/probe.c.

3. **Editar o Makefile**

Modificamos o arquivo smartlamp-kernel-module/Makefile para incluir o probe.c. A linha: `obj-m += SUBISTITUA_PELO_NOME_DO_MODULO.o` foi alterada para `obj-m += probe.o`