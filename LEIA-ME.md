# Diário de Classe – EJA 1ª e 2ª etapa (SEMED Viseu/PA)

App (PWA) do diário de classe da Educação de Jovens e Adultos, 1ª e 2ª etapa, ligado ao monitoramento.
Repositório **diario-eja** (GitHub Pages: https://semedviseu-ai.github.io/diario-eja/). A página única dos diários
(https://semedviseu-ai.github.io/) reconhece os códigos **EJ-XXXXXX**.

- **8 componentes**: Língua Portuguesa, Matemática, Ciências, História, Geografia, Arte, Educação Ambiental e Educação Física
  (a EJA 1ª/2ª não tem Ensino Religioso).
- Dois códigos por turma (aba DIARIO_EJA, coluna "papel"):
  - **REGENTE**: chamada (C, F, FJ – uma marca por dia), registro com C.H, observação do mês, ocorrências e as notas dos 7
    componentes; recebe (só para ver e imprimir) o que a Educação Física lançou, para o diário impresso sair completo.
  - **ED. FÍSICA**: chamada, registro com C.H e notas de Educação Física (no monitoramento: presenças/faltas e aulas de Ed. Física).
- Notas de cada bimestre: classe, extraclasse, variadas e outros (0 a 10 cada; a soma não passa de 10).
- Recuperações (fim do 2º e do 4º bimestre): chamada das aulas de recuperação (uma para a turma) e nota de cada componente.
- Monitoramento: frequência e aulas dadas gerais e de Educação Física, notas dos 4 bimestres e das 2 recuperações por componente
  (mesmas regras do 4º/5º). Vale o último lançamento; se o diário começar no meio do bimestre, a frequência soma
  com o que a escola já tinha lançado.
- Impressão no modelo oficial (A4): capa, hino, relação dos estudantes, frequência e registro de cada mês,
  atividades avaliativas de cada bimestre (2 folhas com as caixas dos 8 componentes), recuperações,
  resumo por componente (frequência e média de cada avaliação), mapa final de cada componente, ocorrências e orientações.

Arquivos: index.html, sw.js, manifest.webmanifest, paginas/ (capa, p02 hino, p43 e p44 orientações), icons/.

## Versões
- 1.0.0: primeira versão.
- 1.1.0: sai Ensino Religioso, entra Educação Física com código próprio (2 códigos por turma).
- 1.1.1: faixas verde e amarela da capa iguais às das outras etapas.
- 1.1.2: reconhece também os códigos do diário da EJA 3ª e 4ª etapa (E3-…).
