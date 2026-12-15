# Organizador de processos

Página web para organizar listas de processos judiciais copiadas do PJe.

Você cola a tabela de processos, e a página:

- separa os processos **arquivados** (última movimentação com "Arquivado definitivamente", "Baixa definitiva" etc.);
- divide os demais em **cíveis** e **criminais**, pela classe judicial;
- gera três planilhas Excel (.xlsx), uma para cada lista, com as colunas:
  Número do processo · Órgão julgador · Autuado em · Classe judicial · Polo ativo · Polo passivo · Última movimentação.

Também dá para mover um processo de lista, editar campos, buscar, desfazer e copiar a tabela para colar no Excel.

## Como usar

Abra o site: https://jani07-lab.github.io/organizador_de_processos/

1. No PJe, selecione a tabela a partir do cabeçalho até a última linha e copie.
2. Cole na caixa e clique em **Organizar e adicionar**.
3. Confira as listas e baixe as planilhas.

Os dados ficam salvos apenas no navegador de quem usa (localStorage). Nada é enviado para servidor.

## Tecnologia

Um único arquivo `index.html`, sem build. Usa [SheetJS](https://sheetjs.com/) para gerar as planilhas.
