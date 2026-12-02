# API de Orçamento Inteligente com Spring Boot e Spring AI

Projeto desenvolvido como entrega final da trilha de Spring Boot da DIO, integrando recursos de Inteligência Artificial (transcrição de áudio, processamento de linguagem natural e *Tool Calling*) a uma API REST para controle de transações financeiras.

## Como Funciona o Fluxo

1. O cliente envia um comando de voz (arquivo de áudio) via endpoint REST.
2. O Spring AI realiza a transcrição do áudio para texto.
3. O `ChatClient` interpreta a intenção do usuário e aciona a ferramenta (*Tool Calling*) adequada.
4. A operação financeira é persistida no banco de dados via Spring Data.
5. A API retorna a resposta processada pela IA ao usuário.

## Tecnologias Utilizadas

* Java 17+ & Spring Boot
* Spring AI (`ChatClient`, Transcrição de Áudio e *Tool Calling*)
* Spring Data JPA & Banco de Dados (H2 / PostgreSQL)
* Maven

## Melhoria Implementada

* **[Descreva aqui a opção escolhida — ex.: Validação de valores negativos antes da persistência / Nova ferramenta de consulta de saldo total / Documentação com Swagger UI]**: Explicação breve de 2 linhas sobre o que foi alterado e por que melhora a aplicação.

## Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
