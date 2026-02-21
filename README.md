🏨 Sistema de Reserva de Hotel

Projeto desenvolvido em Java com o objetivo de simular o cadastro e atualização de reservas de hotel, aplicando conceitos de Programação Orientada a Objetos e tratamento de exceções.

📌 Funcionalidades

Cadastro de reserva (número do quarto, data de entrada e saída)

Cálculo da duração da estadia em dias

Atualização da reserva

Validação de regras de negócio

⚠️ Regras de Validação

Alterações só podem ocorrer para datas futuras

A data de saída deve ser maior que a data de entrada

O sistema não aceita dados inválidos

🔄 Evolução do Projeto

O sistema foi implementado em três versões, demonstrando evolução na qualidade da solução:

❌ Versão 1 – Solução muito ruim

Lógica de validação implementada diretamente no programa principal

Falta de delegação de responsabilidade para a classe Reservation

Código pouco organizado

Forte acoplamento

Problema principal: violação do princípio da responsabilidade única.

⚠️ Versão 2 – Solução ruim

Método de atualização retornando String

A semântica da operação é prejudicada

Retornar String não representa corretamente o conceito de atualização

O programador precisa lembrar de verificar erros manualmente

Uso excessivo de condicionais aninhadas

Ainda não há tratamento adequado de exceções

Não há suporte do compilador para forçar o tratamento de erros

Problema principal: modelagem inadequada de erros.

✅ Versão 3 – Solução correta

Implementação de tratamento de exceções

Criação de exceção personalizada

Validação delegada à classe Reservation

Código mais limpo e organizado

Melhor modelagem orientada a objetos

Uso adequado do mecanismo de exceções do Java

Vantagem principal: regras de negócio encapsuladas e erros tratados de forma adequada.

🧠 Conceitos Aplicados

Programação Orientada a Objetos

Encapsulamento

Tratamento de Exceções

Boas práticas de modelagem

Separação de responsabilidades