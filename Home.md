
# Questão Aberta

### Transações simultâneas: dado que o mesmo cartão de crédito pode ser utilizado em diferentes serviços online, existe uma pequena mas existente probabilidade de ocorrerem duas transações ao mesmo tempo. O que você faria para garantir que apenas uma transação por conta fosse processada em um determinado momento? Esteja ciente do fato de que todas as solicitações de transação são síncronas e devem ser processadas rapidamente (menos de 100 ms), ou a transação atingirá o timeout.

Pontos importantes:

- Pequena probabilidade de ocorrência;
- Síncronas;
- Tempo menor 100ms;
- Disponibilidade;

Com base nos pontos destacados acima, conclui que uma abordagem eficaz seria um bloqueio otimista com tentativas limitadas para controlarmos o tempo.

Considerando a baixa probabilidade de ocorrência, a maioria das transações será bem-sucedida, evitando bloqueios excessivos e minimizando a sobrecarga do sistema.

***


### Para a implementação

É necessário a criação de um campo de versão para detectar as modificações concorrentes, ou seja, cada registro de conta possui um campo `version`.

Ao ler o saldo, a transação também lê o `version` , e ao atualizar o saldo, verifica se o `version` não mudou.

**Se não mudou:** Prossegue com a atualização e incrementa o `version`.

**Se mudou:** Outra transação modificou o saldo, com isso a transação atual deve ser reprocessada ou abortada.

Aqui está um diagrama de sequência usando Mermaid para ilustrar o processo de transação com bloqueio otimista:

```mermaid
sequenceDiagram
    participant Cliente
    participant Autorizador
    participant BancoDeDados

    Cliente->>Autorizador: Solicita Transação
    loop Tentativas (até limite ou tempo)
        Autorizador->>BancoDeDados: Ler Saldo e Versão Atual
        BancoDeDados-->>Autorizador: Retorna Saldo e Versão Atual
        Autorizador->>Autorizador: Calcular Novo Saldo

        Autorizador->>BancoDeDados: Atualizar Saldo e Versão (versão + 1)
        
        alt Atualização Bem-sucedida
            BancoDeDados-->>Autorizador: Confirmação de Atualização
            Autorizador->>Cliente: Transação Aprovada
        else Atualização Falhou
            BancoDeDados-->>Autorizador: Falha na Atualização (versão mudou)
            Autorizador->>Autorizador: Verificar tentativas restantes
        end
    end

    alt Transação Não Processada
        Autorizador->>Cliente: Não foi possível processar a transação
    end

```

Descrição do diagrama:

1. O cliente solicitando uma transação
2. O servidor lendo o saldo e a versão atual
3. O processamento da transação
4. A tentativa de atualização com verificação de versão
5. Os dois possíveis resultados: sucesso ou conflito

Acredito que esse processo garante que apenas uma transação seja processada por vez, mantendo a integridade dos dados e lidando com possíveis conflitos de forma eficiente.