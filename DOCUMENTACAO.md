# Jornada 1.4 — notas técnicas da versão

## Alterações desta versão

### 1. Previsão de saída considera almoço obrigatório
O cálculo de saída (`calculate()`) agora acrescenta `cfg.lunchDuration` à previsão quando ainda não existe evento `lunch`. Quando o almoço já começou, acrescenta somente o tempo restante do intervalo configurado. Quando existe `returnLunch`, não adiciona novamente o almoço. A mesma regra é aplicada à saída com hora extra.

A previsão é uma estimativa: se o usuário alterar o tempo real de almoço, a previsão é recalculada a partir dos eventos efetivamente registrados.

### 2. Confirmações próprias da aplicação
Foi adicionado o componente `#appDialog`, com:
- `showAppDialog(message, options)`: abre o diálogo e retorna uma Promise.
- `appConfirm(message, title, confirmText)`: confirmação com cancelar/confirmar.
- `appAlert(message, title)`: aviso com identidade visual Jornada.
- `closeAppDialog(result)`: encerra o diálogo e resolve a Promise.

Não restam chamadas nativas a `alert()` ou `confirm()` no HTML. Registro rápido, início de pausa, finalização, exclusões, reabertura histórica, marcação de folga, restauração de configurações e restauração de backup usam o diálogo interno.

### 3. Exclusão de horários
`removeSelectedEvent()` remove qualquer evento a partir da tela de edição. Quando o evento pertence a um intervalo de pausa ou almoço com início e retorno registrados, remove o par para evitar um intervalo órfão. A exclusão exige confirmação e recalcula os totais.

### 4. Reiniciar o dia
`resetToday()` está disponível em Configurações > Dados do dia. Apaga somente os eventos da data atual, remove seu fechamento/histórico diário e preserva configurações, aparência e outros dias. A ação exige confirmação.

### 5. Valor estimado do dia
O indicador `dayValue` agora exibe `calculate().totalPotential` (potencial bruto da jornada normal + meta de hora extra). O acumulado (`accumulated`) continua exibindo `calculate().totalValue`, ou seja, o valor produzido até o momento.

## Arquivos
- `Jornada_1_4.html`: aplicação estática completa.
- `DOCUMENTACAO_JORNADA_1_4.md`: estas notas.
- `netlify.toml`: configuração de publicação estática.

## Validação executada
- Sintaxe JavaScript verificada com `node --check`.
- Sem IDs HTML duplicados.
- Sem referências `$()` para IDs inexistentes.
- Sem chamadas nativas `alert()` e `confirm()`.

A validação estática não substitui testes funcionais em navegador real. Testar no mínimo registro de entrada sem almoço, almoço iniciado/concluído, registro rápido cancelado/confirmado, pausa, finalização, exclusão de entrada/saída e reset do dia.
