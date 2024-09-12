# Plano de desenvolvimento LocNav

Criação de um simples projeto que busca a localização de embarcações.

## Domain driven design

### Domínio / Subdomínio

Obter localização de embarcações.

### Subdomínios de Suporte

Autenticação de acesso.

### Subdomínios Genéricos

Monitoramento e logs.

### Pictografia

**Atores:**

- API Client.
- Usuário.

**Objetos de trabalho:**

- IMO.
- Localização do navio.

**Atividades:**

- Buscar localização do navio informando IMO.

![image](https://github.com/user-attachments/assets/e5859176-1970-4d39-bcba-385532af7e44)

### Linguagem Ubiquá:

- Navios.
- IMO
- Localização

## Event Storm

![image](https://github.com/user-attachments/assets/8d66de42-bfb9-4d98-a001-0fde935f6ba6)


## Escalabilidade e Manutenibilidade

A solução foi projetada para suportar crescimento e mudanças ao longo do tempo, incluindo estratégias para escalabilidade, manutenção e conexão com múltiplos fornecedores dos dados de localização.

## Tecnologias e Ferramentas Utilizadas

- **Linguagem:** PHP.
- **Fremework:** Laravel.
- **Ambiente para desenvolvimento:** Docker
- **Segurança:** Autenticação JWT.
- **Banco de dados relacional:** MySql.
- **Banco de dados não relacional:** Redis.
- **Testes unitários:** PHPUnit.
- **Documentação:** Swagger.

## Estratégias de Implementação e Desenvolvimento

- Domain driven design (DDD).
- Arquitetura Hexagonal.
- Arquitetura Limpa.
- Factory Method.
- Testes Unitários.

## Arquitetura / Fluxo
![image](https://github.com/user-attachments/assets/d2e388b7-b70f-44ca-b9ba-b28f61a7e99a)
