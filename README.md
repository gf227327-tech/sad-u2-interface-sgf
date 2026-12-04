================================================================================
TRABALHO PRÁTICO DA U2 — INTERFACE DO SGF (SISTEMAS DE APOIO À DECISÃO)
Universidade Católica do Salvador (UCSAL) — Semestre 2026.2
================================================================================

1. EQUIPE E INTEGRANTES
- Equipe: Micaela e Guilherme
- Integrantes: Micaela e Guilherme
- Repositório GitHub: https://github.com/gf227327-tech/sad-u2-interface-sgf.git

2. ARQUIVOS UTILIZADOS NA ENTREGA
- index.html: Página principal da interface do SGF (HTML5 nativo).
- style.css: Folha de estilos da interface (CSS3 nativo, sem dependências externas).
- app.js: Lógica de estatística descritiva, correlação de Pearson, validação de
  entradas e consulta KNN sobre os 56 registros válidos do DATASET_07.
- DATASET_07_tratada_utf8.csv: Cópia auxiliar em UTF-8 dos 56 registros válidos
  extraídos da base da dupla, preservando os valores originais.
- DATASET_07(2).xlsx: Planilha original de referência da dupla (orçamento de
  manutenção preventiva e corretiva de geradores — 56 itens válidos, totalizando
  R$ 181.967,38).
- evidencia_valida.png: Captura de tela demonstrando uma consulta KNN válida.
- evidencia_erro.png: Captura de tela demonstrando o tratamento de entrada inválida.

3. COMO ABRIR O PROJETO LOCALMENTE
1. Extraia todo o conteúdo do arquivo ZIP em uma pasta local.
2. Dê um duplo clique no arquivo "index.html" (ou clique com o botão direito e
   selecione "Abrir com" -> Google Chrome, Microsoft Edge ou Firefox).
3. Não é necessário acesso à internet, servidor local ou instalação de bibliotecas.

4. SEQUÊNCIA PARA TESTAR A CONSULTA E A VALIDAÇÃO DE ERRO
- Teste 1 (Consulta Válida):
  a) Na seção "2. Consulta de Classificação por Vizinhança (KNN)", selecione um item
     do conjunto de teste (ex.: Teste #4 — QTD: 1,00 | VLR_UNIT: 9417,96) e clique em
     "Carregar e consultar item selecionado", ou digite valores numéricos positivos
     em QTD (ex.: 45,36) e VLR_UNIT (ex.: 116,15), escolha k = 3 ou k = 5 e clique
     em "Executar Consulta KNN".
  b) Confira a faixa verde de confirmação, a Classe ABC prevista e a tabela com os
     k vizinhos mais próximos e suas distâncias padronizadas.
- Teste 2 (Entrada Inválida):
  a) Clique no botão "Testar Entrada Inválida" (ou deixe QTD vazio / digite texto
     como "abc" em VLR_UNIT e clique em "Executar Consulta KNN").
  b) Confira a mensagem vermelha de erro controlado exibida na tela bloqueando o
     cálculo.

5. LIMITAÇÕES DO PROTÓTIPO
- A classificação KNN utiliza apenas QTD e VLR_UNIT (padronizados via StandardScaler
  ajustado nos 39 itens de treino do experimento anterior) e não recalcula a Curva
  ABC completa do orçamento, pois a Curva ABC oficial depende do valor total de cada
  item (QTD x VLR_UNIT) e da participação financeira acumulada do conjunto inteiro.
- O modelo não substitui a análise de valor total nem o julgamento técnico sobre a
  criticidade operacional dos itens de manutenção.
================================================================================
