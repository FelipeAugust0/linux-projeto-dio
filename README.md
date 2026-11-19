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

### Como interpretar as permissões

- **770:** o proprietário `root` e os membros do grupo do setor podem ler, gravar e acessar o diretório. Outros usuários não recebem permissões por esses bits.
- **777:** todos os usuários locais podem ler, gravar e acessar `/publico`. Em diretórios, a permissão de execução permite atravessá-los e acessar suas entradas.
- O script define `root` como proprietário dos diretórios dos setores e associa cada um ao grupo correspondente. Os usuários são adicionados aos grupos dos setores como membros suplementares.

A permissão `777` em `/publico` foi usada para demonstrar uma área aberta no laboratório. Como o script não aplica o *sticky bit*, um usuário pode remover ou renomear entradas de outros usuários nessa pasta, conforme as condições de acesso. Para uma pasta pública com proteção contra esse comportamento, pode-se avaliar `1777`; para compartilhamento restrito a uma equipe, um grupo específico e permissões como `2770`, conforme a necessidade.

## Senhas do laboratório

O script utiliza a mesma senha didática, `Senha123`, para os nove usuários, definida com `chpasswd`. Ela está escrita no código para simplificar o exercício e **não deve ser reutilizada em contas reais**.

O script não exige a troca da senha no primeiro acesso. Em uma implementação corporativa, as senhas iniciais devem ser individuais e fornecidas por um mecanismo seguro, sem ficarem registradas no repositório. A troca no primeiro acesso pode ser exigida com `chage -d 0 NOME_DO_USUARIO`, conforme a política do ambiente.

## Tecnologias Utilizadas

- Linux
- Shell Script
- Bash
- Git
- GitHub

## Como Executar o Script

Use uma máquina virtual Linux de laboratório, com Bash e os comandos `useradd`, `groupadd` e `chpasswd` disponíveis. O script exige privilégios administrativos e cria contas e diretórios na raiz do sistema. Faça um snapshot antes da execução.

O script não verifica se usuários, grupos ou diretórios já existem e não possui tratamento de erros; novas execuções podem gerar erros e redefinir as senhas das contas indicadas. Utilize um ambiente descartável preparado para o exercício.

Clone este repositório:

```bash
git clone https://github.com/FelipeAugust0/linux-projeto-dio.git
```

Acesse o diretório do projeto:

```bash
cd linux-projeto-dio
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
6. Aplica as permissões de acesso definidas para o laboratório.

## Estrutura do Projeto

```bash
linux-projeto-dio/
├── iac1.sh
└── README.md
```

## Observação

Este projeto foi desenvolvido para fins de estudo e prática de conceitos de **Infraestrutura como Código**, administração Linux e automação com Shell Script.

## Autor

Felipe Augusto da Silva

## Status do Projeto

Projeto finalizado.