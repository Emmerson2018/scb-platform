# SCB-DFE-001 | especificação candidata
Fonte normativa de estrutura inicial: packages/content/baseline/catalog.json e schemas. Seções questions, form, repeatable_form, checklist, display. Tipos text, textarea, number, integer, currency, date, select, multiselect, table, calculated. Suportar review_fields, decision_fields, comprehension_test, repeatable_group. Inspecionar cada estrutura real; metadados app_extension/ebook_tool não são automaticamente executáveis. Não ignorar silenciosamente campos desconhecidos: diagnóstico de compatibilidade e bloqueio de publicação quando necessário.
## Interfaces propostas
```ts
interface FormEngine {
 validateDefinition(definition: unknown): ValidationResult;
 compile(definition: unknown): CompiledForm;
 validateDraft(form: CompiledForm, answers: unknown): ValidationResult;
 validateCompletion(form: CompiledForm, answers: unknown): ValidationResult;
 calculate(form: CompiledForm, answers: unknown): CalculationResult;
 progress(form: CompiledForm, answers: unknown): ProgressResult;
}
```
Definir tipos discriminados, erros com path/código/mensagem, resultados indisponíveis explícitos. Registry de componentes e funções permitidas. Interpretador puro, renderer Native, builder Web, preview usando mesmo contrato e preferencialmente mesmo renderer web. IDs permanentes, linhas repetíveis estáveis, opções value/label, valores monetários decimais; campos calculados somente leitura. Não usar expressões arbitrárias. Validar definição, referências, unicidade, cardinalidade, tipos, formatos, limites e compatibilidade. Compilar schema de respostas por versão, validar no servidor. Rascunhos permitem ausência; conclusão exige regras aprovadas. Não considerar todos os campos obrigatórios automaticamente.
## Progresso
Política candidata: componentes obrigatórios válidos / total obrigatório por dimensão, checklist marcados / total; grupos fixos incluem posições previstas, calculados/display excluídos. Se denominador ou regra não homologada, retornar null + motivo. Global/trilha indisponível quando qualquer capítulo necessário indisponível, com cobertura explícita. Leitura declarada separada; sessões realizadas/planejadas no período, zero planejadas = null. Definir período/fuso e snapshot de plano antes de homologar.
## Cálculos
Cap.11: rateio=fixas/volume; preço=(direto+rateio)/(1-(taxas+margem)/100); contribuição=preço-direto-preço*taxas/100; equilíbrio=ceil(fixas/contribuição). Validar volume inteiro positivo, custos/percentuais não negativos, soma <100, contribuição positiva para equilíbrio. Decimal e arredondamento a homologar. Não publicar como fórmula definitiva antes de aprovação. Cap.16 pendente. Testar zero, limites, arredondamento, entradas maliciosas.
## Reutilização
Teste com formulário sintético não relacionado a enfermagem, sem alterar core. Builder gera metadados, não código. Alterar tipo/significado de campo exige nova versão; não reutilizar ID com significado incompatível. Preview não grava respostas reais. Publicação exige compatibilidade com versões de clientes suportadas.
