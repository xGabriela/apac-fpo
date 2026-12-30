# APAC para FPO

Site que conta os procedimentos de um arquivo de exportação APAC, soma as quantidades em um arquivo FPO e gera um novo FPO, pronto para importar no sistema FPO Magnético do SUS.

**Acesse:** https://xgabriela.github.io/apac-fpo/

> **Não envie arquivos APAC ou FPO para este repositório.** Ele é público, e a APAC contém dados pessoais de pacientes.

## O que o site faz

- Lê a APAC e mostra competência, origem, destino e as quantidades por CNES e procedimento.
- Separa procedimentos principais e secundários e indica quais são de OCI (Oferta de Cuidados Integrados).
- Soma os procedimentos no FPO e mostra o antes e o depois.
- Permite adicionar orçamento à mão, com ou sem APAC.
- Corrige valores do FPO que perderam os zeros finais.
- Gera um novo arquivo. O original não é alterado.

## Como usar

### Somar uma APAC no FPO

1. Em **Arquivo APAC**, escolha ou arraste o arquivo.
2. Confira o resumo. Se quiser, desmarque **Incluir procedimentos secundários**.
3. Em cada CNES com OCI, confira a opção **Habilitado no PMAE**. Ela vem marcada.
4. Em **Arquivo FPO**, escolha o arquivo da mesma competência.
5. Confira os avisos e a tabela com o antes e o depois.
6. Clique em **Baixar novo FPO**. O nome termina em `-NOVO.FPO`.
7. Importe o novo arquivo no sistema FPO.

### Só acrescentar procedimentos no FPO, sem APAC

1. Escolha apenas o **Arquivo FPO**.
2. Clique em **Adicionar orçamento**.
3. Informe CNES, procedimento com dígito e quantidade. O financiamento e o valor unitário são sugeridos quando o procedimento está na tabela, e podem ser alterados.
4. Clique em **Adicionar** e repita para os demais procedimentos.
5. Confira a tabela e clique em **Baixar novo FPO**.

O botão **×** remove o arquivo importado. Remover ou trocar o FPO apaga também os orçamentos adicionados à mão.

## Privacidade

Os arquivos são lidos no próprio navegador. A página não envia dados e bloqueia conexões com outros endereços. O navegador guarda apenas a opção "Habilitado no PMAE" de cada CNES.

## Regras aplicadas

### Contagem da APAC

- O registro `14` é o corpo da APAC e informa o procedimento principal. Os registros `13` são os procedimentos realizados, com as quantidades.
- O procedimento é principal quando o código do registro `13` é igual ao principal da mesma APAC. Os outros são secundários.
- A APAC é de OCI quando o código do principal começa com `09`.
- O site avisa se o total de APACs ou o campo de controle do cabeçalho não conferirem.

### Financiamento

| Situação | Financiamento no FPO |
|---|---|
| Principal de OCI | FAEC |
| Secundário de OCI, CNES habilitado no PMAE | FAEC |
| Secundário de OCI, CNES não habilitado | MAC |
| Outras APACs | FAEC se for FAEC na SIGTAP, senão MAC |

A regra das OCIs segue o [manual do Programa Mais Acesso a Especialistas](https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/guias-e-manuais/2024/manual-pmae-registro-da-producao-controle-e-avaliacao.pdf), páginas 33 e 34.

### Soma no FPO

- Se já existir uma linha com o mesmo CNES, procedimento e financiamento, as quantidades são somadas. Senão, uma linha é criada.
- Linhas novas usam apuração por procedimento (nível 4).
- Secundários de OCI entram com a quantidade e valor zero. Se forem somados a uma linha que já tem valor, o total usa o valor dessa linha.
- Se a APAC e o FPO forem de competências diferentes, a soma só acontece depois de confirmada na tela.
- Somar a mesma APAC duas vezes dobra as quantidades. O site avisa quando os procedimentos já estão no FPO como FAEC.

### Correção de valores

Alguns sistemas exportam valores sem os zeros finais: R$ 10,00 vira `10`, e R$ 44,40 vira `444`. O site corrige a linha quando o valor corresponde ao da SIGTAP com esse erro. Nos outros casos, mantém o valor original.

## Formato do arquivo FPO

Cada linha tem 97 números. Os tamanhos seguem a coluna "TAM" do layout oficial. As posições de início e fim impressas naquele documento não batem com os arquivos reais.

| Campo | Tamanho | Posição |
|---|---|---|
| Competência (AAAAMM) | 6 | 1 a 6 |
| CNES | 7 | 7 a 13 |
| Procedimento, sem o dígito verificador | 9 | 14 a 22 |
| Financiamento (1 PAB, 2 MAC, 3 FAEC) | 1 | 23 |
| Nível de apuração | 1 | 24 |
| Quantidade | 8 | 25 a 32 |
| Valor unitário, em centavos | 15 | 33 a 47 |
| Valor total, em centavos | 15 | 48 a 62 |
| Percentual de incremento | 5 | 63 a 67 |
| Valor do incremento | 15 | 68 a 82 |
| Total com incremento | 15 | 83 a 97 |

## Tabela SIGTAP

Nomes, valores e financiamentos vêm da SIGTAP de **10/2025**, copiada do repositório [rdsilva/SIGTAP](https://github.com/rdsilva/SIGTAP). Procedimentos criados depois aparecem sem nome e sem valor.

Para atualizar, substitua o conteúdo do bloco `<script type="text/plain" id="sigtap">` do `index.html`. Cada linha segue este formato, com o valor ambulatorial em centavos:

```
código com dígito|financiamento|valor|nome
0301010072|06|1000|CONSULTA MEDICA EM ATENÇÃO ESPECIALIZADA
```

## Tecnologia e publicação

O site inteiro está no `index.html`, em HTML, CSS e JavaScript, sem dependências nem instalação. Para usar no computador, basta abrir o arquivo no navegador.

Para publicar no GitHub Pages, vá em **Settings > Pages** e escolha a branch `main` e a pasta `/ (root)`.

## Aviso

Este projeto não é oficial e não tem vínculo com o Ministério da Saúde. Confira sempre o resultado antes de importar no sistema FPO.
