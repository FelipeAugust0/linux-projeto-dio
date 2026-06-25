# Linux Projeto 1 - Infraestrutura como Código

Este repositório contém um projeto de **Infraestrutura como Código (IaC)** desenvolvido em **Shell Script** para automatizar a criação de usuários, grupos, diretórios e permissões em um ambiente Linux.

O objetivo do projeto é facilitar a configuração inicial de uma máquina Linux, tornando o processo mais rápido, padronizado e reutilizável.

## Objetivo

Criar automaticamente uma estrutura de usuários, grupos, diretórios e permissões no Linux por meio de um script Bash.

## Estrutura Criada

### Diretórios

```bash
/publico
/adm
/ven
/sec
```

### Grupos de Usuários

```bash
GRP_ADM
GRP_VEN
GRP_SEC
```

### Usuários

#### Grupo ADM

```bash
carlos
maria
joao
```

#### Grupo VEN

```bash
debora
sebastiana
roberto
```

#### Grupo SEC

```bash
josefina
amanda
rogerio
```

## Permissões

| Diretório | Grupo Dono | Permissão | Descrição |
|---|---|---|---|
| `/publico` | root | 777 | Todos os usuários possuem acesso total |
| `/adm` | GRP_ADM | 770 | Acesso total apenas para usuários do grupo ADM |
| `/ven` | GRP_VEN | 770 | Acesso total apenas para usuários do grupo VEN |
| `/sec` | GRP_SEC | 770 | Acesso total apenas para usuários do grupo SEC |

## Tecnologias Utilizadas

- Linux
- Shell Script
- Bash
- Git
- GitHub

## Como Executar o Script

Clone este repositório:

```bash
git clone https://github.com/SEU-USUARIO/linux-projeto1-iac.git
```

Acesse o diretório do projeto:

```bash
cd linux-projeto1-iac
```

Dê permissão de execução ao script:

```bash
chmod +x iac1.sh
```

Execute o script como administrador:

```bash
sudo ./iac1.sh
```

## O que o Script Faz

O script realiza as seguintes etapas:

1. Cria os diretórios principais do sistema.
2. Cria os grupos de usuários.
3. Cria os usuários e associa cada um ao seu respectivo grupo.
4. Define senhas padrão para os usuários.
5. Configura os donos dos diretórios.
6. Aplica as permissões de acesso corretas.

## Estrutura do Projeto

```bash
linux-projeto1-iac/
├── iac1.sh
└── README.md
```

## Observação

Este projeto foi desenvolvido para fins de estudo e prática de conceitos de **Infraestrutura como Código**, administração Linux e automação com Shell Script.

## Autor

Felipe Augusto da Silva

## Status do Projeto

Projeto finalizado.