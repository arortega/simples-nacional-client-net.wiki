# Integração com o portal da prefeitura

## Introdução

O GSN (Gestão do Simples Nacional) foi projetado para ser incorporado aos portais das prefeituras, potencializando assim a experiência do usuário/contribuinte que não precisa acessar outro portal para ter acesso as informações desejadas.

## Requisitos

Como a aplicação GSN é basicamente html/javascript/css basta que a prefeitura possua um portal web e que a mesma possa criar uma view que encapsule o GSN.

## Segurança

Integrações entre sistemas vem se tornando cada vez mais comum e a garantia da segurança dos dados se tornou o principal desafio.
Para isso a industria criou o protocolo OAuth que na sua versão 2 automatiza e facilita a gestão segura da integração entre sistemas.

## Setup da aplicação

Para que o GSN seja executado pelo portal da prefeitura é necessário a criação de uma view no portal da prefeitura. Essa view deve carregar alguns scripts CSS, definir algumas variáveis de ambiente que configuram o GSN e carregar um script javascript que executa a aplicação GSN.
