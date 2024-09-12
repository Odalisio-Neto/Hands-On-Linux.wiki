# Passo a passo da Compilação e Execução do Driver Mínimo


***


1. **Clonar o Projeto**

Clone o repositório do projeto para o ambiente local: 

```
git clone https://github.com/Odalisio-Neto/Hands-On-Linux.git`
```

2. **Encontrar o Driver**

Localizamos o arquivo do driver em smartlamp-kernel-module/probe.c.

3. **Editar o Makefile**

Modificamos o arquivo smartlamp-kernel-module/Makefile para incluir o probe.c. A linha: `obj-m += SUBISTITUA_PELO_NOME_DO_MODULO.o` foi alterada para `obj-m += probe.o`

4. **Compilar o Driver**

Tentamos compilar o driver com o comando `make`. Mas, nos deparamos com um erro de compilação indicando a necessidade de especificar os valores de **VENDORID** e **PRODUCTID** no arquivo probe.c.

5. **Conectando o ESP32 no Linux**

Conectados o ESP32 no notebook com o Linux e obtivemos pelo arduíno IDE os valores de PRODUCTID e VENDORID. 

6. **Modificação nos Arquivos**

Com isso, fizemos as seguintes alterações em todos os arquivos .c:

As linhas  `#define VENDOR_ID SUBSTITUA_PELO_VENDORID` e `#define PRODUCT_ID SUBSTITUA_PELO_PRODUCTID` passaram a ser: `#define VENDOR_ID **0x10c4**` e `#define PRODUCT_ID **0xea60**`

7. **Execução do Make**
Feita a alteração acima, executamos o `make` novamente, compilando o driver sem a ocorrência de erros. 

Output:

 ```
make -C /lib/modules/5.15.0-116-generic/build M=/home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module modules

make[1]: Entering directory '/usr/src/linux-headers-5.15.0-116-generic'

CC [M] /home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module/probe.o

MODPOST /home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module/Module.symvers

CC [M] /home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module/probe.mod.o

LD [M] /home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module/probe.ko

BTF [M] /home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module/probe.ko

Skipping BTF generation for /home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module/probe.ko due to unavailability of vmlinux make[1]: Leaving directory '/usr/src/linux-headers-5.15.0-116-generic' 
```

Com isso, verificamos se foi criado corretamente o arquivo probe.ko através do seguinte comando:


`modinfo probe.ko`

Output:
```
filename:       /home/devtitans-2/DevTitans-2024/Hands-On-Linux/smartlamp-kernel-module/probe.ko
license:        GPL
description:    Driver de acesso ao SmartLamp (ESP32 com Chip Serial CP2102
author:         DevTITANS <devtitans@icomp.ufam.edu.br>
srcversion:     C8D964DC7A4CC1F840A27AB
alias:          usb:v10C4pEA60d*dc*dsc*dp*ic*isc*ip*in*
depends:        
retpoline:      Y
name:           probe
vermagic:       5.15.0-116-generic SMP mod_unload modversions
```

Além disso, executamos:

`lsmod | grep probe`

Output:

``` 
probe                  16384  0
```


Isso indica que o módulo está funcionando bem.

8. **Verificação da Mensagem**

Por fim, executamos o comando abaixo, que exibe as mensagens do buffer de mensagens do kernel, com informações de logs.


`sudo dmesg`

Ao filtrar os logs do resultado, encontramos:

``` 
SmartLamp: Dispositivo conectado ...
[ 5611.866468] usbcore: registered new interface driver smartlamp
```

Isso indica que o driver do smartlamp está executando corretamente, e portanto, foi finalizada a etapa de rodar o driver mínimo no notebook.