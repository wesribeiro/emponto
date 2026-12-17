# Jornada — documentação técnica (v1.3)

## 1. Visão geral

Jornada é uma aplicação pessoal de controle de jornada e estimativa financeira. A versão atual é um site estático, mobile-first, sem backend, sem autenticação e sem dependências de build.

- **Frontend:** HTML, CSS e JavaScript puro, concentrados em `index.html`.
- **Hospedagem:** Netlify (publicação estática).
- **Persistência:** `localStorage` do navegador.
- **Exportação:** backup JSON e histórico CSV.
- **Idioma/moeda:** pt-BR / BRL.
- **Regra de escala-base da projeção mensal:** segunda a sexta; sábados e domingos aparecem como folga estimada. A escala pode ser evoluída nas próximas versões.

> Importante: o `localStorage` é isolado por navegador e dispositivo. Não há sincronização entre celular e computador. Limpar os dados do site pode apagar os registros; exporte backups periodicamente.

## 2. Estrutura do projeto

A versão distribuída contém:

| Arquivo | Responsabilidade |
|---|---|
| `index.html` | Aplicação completa: estrutura, estilos, lógica, telas e persistência |
| `netlify.toml` | Configuração de publicação estática e cabeçalhos HTTP |
| `DOCUMENTACAO.md` | Este guia para manutenção e continuidade |

Não há etapa de compilação. O Netlify publica a pasta diretamente.

## 3. Módulos funcionais

### Meu dia
- Relógio e resumo financeiro expansível.
- Registro sequencial de entrada, almoço, retorno, pausa, retomada e saída.
- Registro manual e edição de horários existentes.
- Tecla de confirmação (✓) do teclado numérico confirma o horário digitado.
- Exclusão de pausa acidental: ao editar o início ou retorno de uma pausa, é possível remover o intervalo; se os dois eventos estiverem registrados, ambos são removidos juntos.
- Sugestão de saída normal e com hora extra.
- Progresso financeiro do dia.
- Modo de consulta histórica, sem permitir novos registros automáticos naquela data.
- Ação **Reabrir para edição** em dias anteriores finalizados; mantém os registros e permite corrigir qualquer horário, inclusive a saída.
- Marcação de folga para datas selecionadas.

### Visão mensal
- Calendário navegável por mês.
- Seleção de uma data para abrir seus registros.
- Marcação e remoção de folgas.
- Projeção mensal de remuneração e horas extras.
- Folgas manuais são descontadas dos dias úteis previstos e da projeção de horas extras.

### Histórico
- Jornadas finalizadas.
- Exportação CSV.

### Configurações
- Nome de exibição.
- Tema e modo claro/escuro/automático.
- Salário, divisor, percentuais de hora extra.
- Jornada diária, meta de HE, almoço, pausas e limites.
- Backup e restauração JSON.

## 4. Estado e modelo de dados

O estado principal é mantido em variáveis JavaScript:

```js
cfg = {
  displayName: "",
  salary: 2300,
  divisor: 210,
  weekdayRate: 50,
  holidayRate: 100,
  daily: "08:24",
  extraTarget: "01:26",
  lunchDuration: 100,
  breakDuration: 15,
  minLunch: 60,
  maxExtra: 120
};

day = {
  date: "YYYY-MM-DD",
  events: [
    { type: "in", time: "08:00", created: 123456789 }
  ],
  closed: false,
  off: false
};
```

Tipos de evento aceitos:
- `in`: entrada
- `lunch`: saída para almoço
- `returnLunch`: retorno do almoço
- `pause`: início de pausa
- `resume`: retorno da pausa
- `out`: saída final

`dayStore` é um objeto indexado pela data (`YYYY-MM-DD`) e contém os registros diários, estado de fechamento, indicador `off` e indicador `reopened` para dias reabertos para edição.

`history` contém os resumos de jornadas finalizadas.

`appearance` contém `theme` e `mode`.

## 5. Persistência local

Chaves utilizadas:

| Chave | Conteúdo |
|---|---|
| `jornada_v3_cfg` | Configurações e nome de exibição |
| `jornada_v3_day` | Dia atualmente carregado |
| `jornada_v3_history` | Resumos de jornadas finalizadas |
| `jornada_v1_days` | Registros indexados por data, incluindo `off` |
| `jornada_v3_appearance` | Tema e modo de exibição |

A função `persist()` grava os dados. `load()` recupera as configurações, histórico e registros. Ao iniciar, o app volta para a data atual.

O backup JSON agrega as chaves conhecidas do app. A restauração valida o formato e pede confirmação antes de substituir os dados Jornada no navegador atual.

## 6. Mapa das funções principais

| Função | Responsabilidade |
|---|---|
| `todayISO()` | Data local no formato ISO |
| `parseTime()` / `formatClock()` / `formatHM()` | Conversão e formatação de horários |
| `getIntervals()` | Reconstrução dos intervalos trabalhados e pausas |
| `calculate()` | Cálculo de minutos, HE, valores e saídas sugeridas |
| `nextEvent()` | Determina o próximo evento de ponto |
| `recordEvent()` | Registra um evento e atualiza estado |
| `editEvent()` / `confirmModal()` | Edição e confirmação de horário manual |
| `keyPress()` | Trata teclas numéricas, apagar e confirmar no teclado visual |
| `removeSelectedPause()` | Remove uma pausa acidental; se houver retorno associado, remove o par completo |
| `renderToday()` | Atualiza a tela Meu dia |
| `renderMonth()` | Atualiza calendário e projeções |
| `selectDate()` | Carrega uma data do `dayStore` e abre Meu dia |
| `returnToToday()` | Recarrega o registro da data atual |
| `reopenSelectedDay()` | Desbloqueia a edição de um dia histórico finalizado, preservando todos os horários |

| `markSelectedDayOff()` | Marca a data selecionada como folga |
| `clearSelectedDayOff()` | Remove a marcação de folga |
| `toggleSelectedDayOff()` | Alterna a marcação de folga |
| `applyAppearance()` | Aplica tema e modo no elemento `html` |
| `saveSettings()` | Salva configurações |
| `exportBackup()` / `importBackupFile()` | Backup e restauração |
| `renderAll()` | Atualiza as telas e persiste o estado |

## 7. Regras de negócio atuais

1. O cálculo diário usa a jornada normal configurada (`daily`) e os eventos cronológicos.
2. O intervalo de almoço e pausas não conta como tempo trabalhado.
3. O valor da hora parte de `salary / divisor`.
4. O adicional de HE em dias úteis usa `weekdayRate`; feriados usam `holidayRate` quando a rotina de feriado já estiver marcada/configurada.
5. A sugestão de saída é recalculada a partir dos eventos registrados e do tempo restante.
6. A projeção mensal considera dias úteis de segunda a sexta; sábados e domingos são folgas estimadas.
7. Uma folga manual (`off: true`) é excluída dos dias úteis planejados e da meta projetada de HE.
8. Marcar folga não apaga eventos anteriores. Se houver trabalho registrado no dia de folga, os eventos continuam compondo o cálculo diário.
9. A marcação de folga **não configura automaticamente adicional de trabalho em dia de descanso**. A regra de remuneração para trabalho em DSR/folga, domingos ou feriados precisa ser definida conforme contrato/convenção e implementada separadamente.
10. Um dia histórico finalizado pode ser reaberto para edição. O estado `reopened` é persistido; a saída continua como evento editável, e salvar sua correção recalcula o dia sem descartar os demais registros.
11. Consulta histórica é identificada visualmente; os botões de registro automático ficam desabilitados. O usuário pode editar registros históricos.
12. Voltar para hoje recarrega o objeto salvo para a data atual, sem usar o registro da data histórica selecionada.

## 8. Tema e design system

Os atributos globais são:

```html
<html data-theme="standard" data-mode="dark">
```

Temas atuais: `standard`, `parisienne`, `venezia`, `palazzo`, `marigold`.

Modos: `light`, `dark`, `system`.

As cores dos quatro botões de ponto são tokens CSS:
- `--point-in`
- `--point-pause`
- `--point-manual`
- `--point-finish`
- `--point-in-text`
- `--point-pause-text`
- `--point-manual-text`
- `--point-finish-text`

Ao criar um tema, definir os oito tokens em cada modo. As regras devem ficar depois das regras legadas para evitar sobrescritas.

## 9. Como publicar no Netlify

1. Descompacte o pacote.
2. Envie a pasta do site para Netlify Drop ou conecte um repositório Git.
3. Configure o diretório de publicação como `.` (raiz do projeto).
4. Não é necessário build command.
5. Abra o endereço publicado e faça um backup de teste.

Para continuidade profissional, recomenda-se versionar o projeto em Git e não editar diretamente o único arquivo publicado.

## 10. Testes recomendados antes de cada release

- [ ] Registrar entrada, almoço, retorno, pausa, retomada e saída.
- [ ] Editar cada tipo de evento e conferir recálculo.
- [ ] Inserir eventos manualmente fora de ordem e verificar ordenação.
- [ ] Consultar data anterior e confirmar que o banner histórico aparece.
- [ ] Confirmar que o relógio histórico não exibe o horário atual.
- [ ] Editar horário histórico e voltar para hoje; conferir que o dia atual foi preservado.
- [ ] Marcar e remover folga em dia útil.
- [ ] Confirmar que a projeção mensal desconta a folga.
- [ ] Registrar trabalho em dia marcado como folga e verificar que o registro não é bloqueado.
- [ ] Testar os cinco temas nos modos claro e escuro.
- [ ] Exportar backup, limpar dados de teste e restaurar.
- [ ] Testar layout em larguras de 360 px, 390 px, tablet e desktop.

## 11. Limitações conhecidas / próximos passos

- Não existe sincronização entre dispositivos.
- Não há backend, autenticação ou multiusuário.
- Projeção de dias úteis ainda usa segunda a sexta como padrão, sem escala semanal configurável completa.
- Feriados, férias, afastamentos e banco de horas precisam de modelagem própria.
- A marcação de folga não aplica por si só um adicional especial quando há trabalho no dia.
- A validação trabalhista dos limites de jornada, intervalos e adicionais depende das regras legais, contratuais e coletivas aplicáveis.
- Recomenda-se separar futuramente o JavaScript em módulos (`state`, `storage`, `calculations`, `calendar`, `ui`, `backup`) e adicionar testes automatizados unitários para `calculate()` e `getIntervals()`.

---
Documento referente à Jornada 1.3. Atualizar este arquivo sempre que contratos de dados, regras de negócio ou funções públicas forem alterados.
