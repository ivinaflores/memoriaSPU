# memoriaSPU
# Revisão da Coleção "Legislação e Normativos" — MemóriaSPU

A revisão da coleção **Legislação e Normativos** é uma etapa estratégica para qualificar o MemóriaSPU como repositório institucional de referência da Secretaria do Patrimônio da União.

O trabalho consiste em validar, com apoio técnico e finalístico, a forma como a SPU organiza, descreve, relaciona e disponibiliza suas normas.

Cada documento revisado contribui para:

- melhorar a recuperação da informação;
- reduzir ambiguidades;
- apoiar a atuação das áreas finalísticas;
- fortalecer a memória institucional da SPU.

Ao final, a coleção republicada deverá refletir uma curadoria criteriosa, validada por especialistas e preparada para a nova versão do MemóriaSPU em 2026.

---

# 1. Objetivo da revisão

Esta planilha foi elaborada a partir da extração dos itens atualmente publicados na coleção **Legislação e Normativos** do MemóriaSPU.

O objetivo da revisão é qualificar os metadados de cada norma/documento, conferir a consistência das informações existentes, complementar campos ausentes e validar tecnicamente a classificação temática e jurídica dos documentos.

Ao final do trabalho, os metadados revisados e os respectivos documentos serão republicados no MemóriaSPU, compondo a nova versão do repositório institucional, prevista para o relançamento em outubro de 2026.

A revisão será realizada de forma colaborativa, com participação da **COGEC/CGGES**, da equipe de apoio e de especialistas das áreas finalísticas, incluindo **Destinação**, **Legislação Patrimonial/CGLEP** e outros indicados.

---

# 2. Como a planilha está organizada

A aba principal da planilha é **Normas**.

Cada linha corresponde a um documento ou norma existente no MemóriaSPU.

Cada servidor deverá percorrer as linhas da planilha, acessar o documento correspondente, conferir o conteúdo do PDF e preencher ou validar os campos sob sua responsabilidade.

## Organização geral

A planilha está organizada em grupos de campos.

### Campos de identificação e controle do item (Laranja / Ocultas)

Contêm informações extraídas automaticamente do MemóriaSPU/Tainacan.

Esses campos, em regra, **não devem ser alterados**.

### Campos de preenchimento da COGEC / Equipe de apoio (Azul)

Destinam-se à conferência básica dos registros, normalização das informações, preenchimento dos dados formais da norma e preparação do item para análise especializada.

### Campos de preenchimento dos especialistas (Verde)

Destinam-se à classificação temática, análise da situação normativa, estabelecimento das relações entre normas e validação finalística.

### Campos de controle da revisão (Preto)

Utilizados para registrar:

- responsável pela revisão;
- estágio da revisão;
- pendências;
- observações.

---

# 3. Regra geral de preenchimento

Para cada linha da planilha, o revisor deverá executar obrigatoriamente as seguintes etapas:

1. Identificar a norma pelo título e pelo link público.
2. Abrir o PDF ou o link do documento.
3. Conferir todas as informações já preenchidas.
4. Corrigir inconsistências, quando necessário.
5. Preencher os campos vazios sob sua responsabilidade.
6. Registrar seu nome no campo correspondente ao revisor.
7. Informar o status da revisão.
8. Registrar dúvidas, observações ou pendências na coluna destinada às observações.

---

# 4. Apresentação das colunas da planilha

## A. Campos de identificação do item no MemóriaSPU

### Coluna A — `special_item_id`

**Descrição**

Identificador interno do item no Tainacan/MemóriaSPU.

**Função**

Permite localizar o registro no sistema e possibilita atualizações em lote.

**Regra**

Não deve ser alterado.

---

### Coluna B — `Título | core_title | display_yes`

**Descrição**

Título publicado no MemóriaSPU.

**Função**

Representar a norma de forma clara, completa e padronizada.

**Exemplo**

```
Portaria SPU nº 249, de 09 de janeiro de 2026
```

**Regra**

Verificar se o título corresponde exatamente ao documento publicado.

---

### Coluna C — `public_url`

**Descrição**

Link público do item no MemóriaSPU.

**Função**

Permitir acesso ao documento publicado.

**Regra**

Em regra, não deve ser alterado, pois é informação extraída diretamente do repositório.

---

# B. Campos gerais da norma/documento — Preenchimento pela COGEC / Equipe de apoio

### Coluna D — Identificação do acervo

**Descrição**

Indica se o item pertence ao acervo institucional, histórico ou outra categoria de acervo.

**Regra**

Na planilha, predominam registros classificados como **Acervo Institucional**.

Conferir a informação antes da revisão.

Não alterar sem critério previamente definido.

---

### Coluna E — Tipo de norma/documento

**Descrição**

Indica a espécie documental ou normativa.

**Exemplos**

- Portaria
- Portaria Conjunta
- Decreto
- Resolução
- Instrução Normativa
- Retificação

**Regra**

O tipo deve corresponder exatamente ao documento analisado.

---

### Coluna F — `numero_norma`

**Descrição**

Número oficial da norma.

**Regra**

Preencher apenas o número.

Não repetir:

- espécie documental;
- sigla do órgão.

**Correto**

```
249
```

**Incorreto**

```
Portaria SPU nº 249
```

---

### Coluna G — Resumo / Ementa

**Descrição**

Resumo objetivo do conteúdo da norma.

Deve indicar o principal conteúdo do ato normativo:

- estabelece;
- altera;
- regulamenta;
- aprova;
- revoga.

**Regra**

Quando houver ementa oficial:

- utilizar a ementa oficial.

Quando não houver:

- elaborar uma síntese objetiva, sem interpretações excessivas.

---

### Coluna H — Link de acesso

**Descrição**

Campo destinado ao registro de link adicional.

**Regra**

Utilizar apenas quando houver necessidade de registrar outro link relevante, conforme orientação da equipe responsável.

---

### Coluna I — `data_assinatura`

**Descrição**

Data de assinatura da norma.

**Regra**

Conferir diretamente no PDF.

Corresponde à data de assinatura do ato.

Não confundir com a data de publicação.

**Formato recomendado**

```
dd/mm/aaaa
```

---

### Coluna J — Data de publicação/aprovação

**Descrição**

Data oficial de publicação, aprovação ou disponibilização da norma.

**Regra**

Conferir atentamente.

Pode ser diferente da data de assinatura.

---

### Coluna K — Ano de publicação

**Descrição**

Ano correspondente à publicação da norma.

**Regra**

Preencher utilizando quatro dígitos.

**Exemplo**

```
2026
```

---

### Coluna L — Órgão/Entidade de edição

**Descrição**

Órgão responsável pela edição da norma.

**Exemplos**

- Secretaria do Patrimônio da União
- Comissão de Destinações Especiais
- Advocacia-Geral da União

**Regra**

Utilizar a nomenclatura padronizada constante na aba **Nomes_Unidades**.

---

### Coluna M — `sigla_unidade_edicao`

**Descrição**

Sigla da unidade emissora.

**Regra**

Campo preenchido automaticamente a partir da coluna anterior.

**Exemplos**

- SPU
- AGU
- PGFN
- CDE/SPU

Não preencher manualmente, salvo orientação específica.

---

### Coluna N — `nome_orgao_2_emissor`

**Descrição**

Segundo órgão emissor.

**Regra**

Utilizar apenas quando houver ato conjunto.

**Exemplo**

Portaria Conjunta SPU/PGFN.

Quando houver apenas um órgão emissor, deixar o campo vazio.

---

### Coluna O — `sigla_unidade_edicao_2`

**Descrição**

Sigla do segundo órgão emissor.

**Regra**

Campo preenchido automaticamente com base na coluna N.

Utilizar somente quando houver segundo órgão emissor.

---

### Coluna P — `link_arquivo_word_pasta`

**Descrição**

Link para o arquivo Word armazenado na pasta de trabalho (SharePoint).

**Função**

Controle interno da versão editável do documento.

---

### Coluna Q — `link_arquivo_pdf_pasta`

**Descrição**

Link para o arquivo PDF armazenado na pasta de trabalho (SharePoint).

**Função**

Permitir acesso à versão do documento que será utilizada na republicação.

---

### Coluna R — `nome_revisor_cogec`

**Descrição**

Nome do servidor responsável pela revisão inicial.

**Regra**

Preencher após concluir a conferência dos campos sob responsabilidade da equipe de apoio.
## C. Campos técnicos e finalísticos — Preenchimento pelos especialistas

### Coluna S — Assunto

**Descrição**

Campo central de classificação temática da norma.

Representa o principal assunto tratado pelo ato normativo, conforme a Taxonomia do MemóriaSPU.

Esse campo estrutura a navegação, a organização temática e a recuperação da informação no repositório.

**Exemplos**

- Execução da destinação imobiliária
- Aplicação de multas
- Caracterização patrimonial imobiliária
- Aquisição e constituição/assunção de direitos patrimoniais imobiliários

**Regras**

- Selecionar o assunto que melhor representa o conteúdo predominante da norma.
- Utilizar exclusivamente assuntos previstos na Taxonomia SPU.
- Evitar classificações excessivamente genéricas.

---

### Coluna T — assunto_taxonomia_2

**Descrição**

Segundo assunto da norma.

**Finalidade**

Complementar a classificação temática quando o assunto principal não representar integralmente o conteúdo do ato.

**Regras**

- Utilizar somente quando necessário.
- Selecionar assuntos previstos na Taxonomia SPU.
- Não utilizar para repetir o assunto principal.

---

### Coluna U — assunto_taxonomia_3

**Descrição**

Terceiro assunto da norma.

**Finalidade**

Complementar a representação temática quando dois assuntos ainda forem insuficientes.

**Regras**

- Utilizar apenas quando necessário.
- Evitar excesso de classificação.
- Utilizar somente assuntos previstos na Taxonomia SPU.

---

### Coluna V — regime_destinacao

**Descrição**

Classificação conforme a Taxonomia de Regimes de Destinação.

**Finalidade**

Identificar o regime jurídico de destinação tratado pela norma.

**Exemplos**

- Aforamento gratuito
- Cessão de uso
- Concessão de direito real de uso
- Entrega
- Permissão de uso
- Autorização de uso

**Regras**

- Preencher somente quando aplicável.
- Utilizar exclusivamente regimes constantes da Taxonomia SPU.

---

### Coluna W — regime_aquisicao

**Descrição**

Campo específico para normas relacionadas à aquisição e constituição/assunção de direitos patrimoniais imobiliários.

**Finalidade**

Classificar normas relacionadas à aquisição, incorporação, transferência, constituição ou assunção de direitos patrimoniais.

**Regras**

Preencher somente quando a norma tratar desses temas.

---

### Coluna X — Palavra-chave

**Descrição**

Campo livre destinado ao registro de palavras-chave que auxiliam na recuperação da informação.

**Características**

As palavras-chave devem ser:

- objetivas;
- representativas;
- padronizadas.

**Regra**

Quando houver mais de uma palavra-chave, utilizar o separador:

```text
||
```

**Exemplo**

```text
Aforamento gratuito||Regime enfitêutico||Destinação imobiliária||Patrimônio da União
```

---

### Coluna Y — Situação da Norma

**Descrição**

Indica a situação normativa atual do ato.

**Opções**

- Vigente sem alteração
- Vigente com alteração
- Revogada
- A revisar

**Regras**

A situação deve ser definida com base na análise jurídica e normativa do documento.

---

### Coluna Z — data_inicio_vigencia

**Descrição**

Data de início da vigência da norma.

**Regras**

Preencher quando:

- a norma indicar expressamente a data de início da vigência; ou
- for possível inferi-la com segurança a partir da regra de vigência prevista no próprio ato.

---

### Coluna AA — Ato de Revogação

**Descrição**

Relacionamento com a norma que revogou o ato analisado.

**Regras**

Preencher quando a norma tiver sido revogada por outro ato.

Sempre que possível, relacionar o registro correspondente já existente no MemóriaSPU.

---

### Coluna AB — Revogado em

**Descrição**

Informação textual sobre a revogação.

**Regras**

Registrar:

- data da revogação;
- observação complementar;
- outra informação pertinente.

---

### Coluna AC — Norma de regulamentação

**Descrição**

Relacionamento com norma regulamentadora.

**Regras**

Utilizar quando existir ato normativo responsável por regulamentar a norma analisada.

---

### Coluna AD — Ato de alteração

**Descrição**

Relacionamento com norma que alterou o ato analisado.

**Regras**

Preencher quando houver alteração expressa promovida por outro ato normativo.

---

### Coluna AE — Legislação Relacionada

**Descrição**

Relacionamento com outras normas relevantes.

Podem ser relacionadas:

- normas de fundamento;
- normas complementares;
- normas citadas;
- normas que devem ser consultadas em conjunto;
- normas pertencentes ao mesmo conjunto regulatório.

**Regras**

Quando a norma relacionada ainda não estiver cadastrada no MemóriaSPU, registrar essa informação na coluna **AY**.

---

# D. Campos de relacionamento com outras coleções

## Não preencher nesta etapa

Os campos abaixo pertencem aos relacionamentos entre coleções do MemóriaSPU.

Salvo orientação específica, **não devem ser preenchidos**.

---

### Coluna AF — Vídeos, cursos e apresentações relacionados

Relacionamento com a coleção de vídeos, cursos e apresentações.

**Regra**

Não preencher.

---

### Coluna AG — Manifestações jurídicas relacionadas

Relacionamento com manifestações jurídicas.

**Regra**

Não preencher.

---

### Coluna AH — Fluxos e procedimentos relacionados

Relacionamento com fluxos e procedimentos.

**Regra**

Não preencher.

---

### Coluna AI — Publicações técnico-científicas relacionadas

Relacionamento com publicações técnico-científicas.

**Regra**

Não preencher.

---

### Coluna AJ — Livros relacionados

Relacionamento com livros.

**Regra**

Não preencher.

---

### Coluna AK — Publicações e relatórios relacionados

Relacionamento com publicações e relatórios.

**Regra**

Não preencher.

---

# E. Campos técnicos do Tainacan/MemóriaSPU

## Não alterar

Os campos abaixo pertencem ao funcionamento interno do Tainacan.

Não devem ser modificados durante a revisão.

---

### Coluna AL — special_item_status

Status do item no sistema.

Exemplo:

```text
publish
```

Não alterar.

---

### Coluna AM — special_document

Arquivo principal associado ao item.

Normalmente corresponde ao PDF.

Não alterar.

---

### Coluna AN — special_thumbnail

Miniatura do documento.

Não alterar.

---

### Coluna AO — special_attachments

Anexos associados ao item.

Não alterar sem orientação específica da equipe responsável pela republicação.

---

### Coluna AP — special_comment_status

Status dos comentários.

Não alterar.

---

### Coluna AQ — special_item_author

Autor responsável pelo cadastro do item.

Não alterar.

---

### Coluna AR — special_item_slug

Slug do item.

Não alterar.

---

### Coluna AS — creation_date

Data de criação do item.

Não alterar.

---

### Coluna AT — user_last_modified

Usuário responsável pela última alteração.

Não alterar.

---

### Coluna AU — modification_date

Data da última modificação.

Não alterar.

---

# F. Campos de registro da revisão especializada

### Coluna AV — nome_revisor_especialista_1

Nome do primeiro especialista responsável pela análise técnica.

Preencher ao concluir a revisão especializada.

---

### Coluna AW — nome_revisor_especialista_2

Nome do segundo especialista responsável pela validação complementar.

Preencher quando houver dupla validação.

---

### Coluna AX — status_revisao_final

Indica o estágio final da revisão.

Valores possíveis:

- Em revisão
- Concluído
- A revisar
- Pendente de validação
- Pendente de ajuste COGEC
- Pendente de decisão do especialista

**Regra**

O status deve refletir exatamente a situação da linha analisada.

---

### Coluna AY — observações

Campo destinado ao registro de:

- dúvidas;
- inconsistências;
- justificativas;
- decisões de classificação;
- pendências;
- orientações para republicação.

Sempre que houver qualquer questão que impeça a conclusão da revisão, registrar a informação de forma objetiva e acionável.

**Exemplo inadequado**

```text
Verificar.
```

**Exemplo adequado**

```text
Verificar se a Portaria X foi revogada pela Portaria Y, pois há referência no art. 12, porém não foi localizada revogação expressa.
```# 5. Dinâmica de Trabalho Recomendada

A revisão da coleção **Legislação e Normativos** deve seguir um fluxo estruturado, dividido em cinco etapas. Cada etapa possui objetivos, responsáveis e critérios específicos para assegurar a consistência dos metadados e a qualidade da informação publicada no MemóriaSPU.

---

## Etapa 1 — Preparação pela COGEC / Equipe de Apoio

A COGEC e a equipe de apoio são responsáveis pela revisão inicial dos registros, realizando a conferência dos metadados formais da norma.

### Campos que devem ser conferidos

- Título;
- Tipo de norma;
- Número da norma;
- Ementa ou resumo;
- Data de assinatura;
- Data de publicação;
- Ano de publicação;
- Órgão emissor;
- Segundo órgão emissor, quando aplicável;
- Link do PDF;
- Identificação do revisor COGEC.

### Objetivos da etapa

- Confirmar que os dados formais estão corretos.
- Corrigir inconsistências de preenchimento.
- Completar campos obrigatórios que estejam vazios.
- Preparar o registro para análise especializada.

---

## Etapa 2 — Revisão pelos Especialistas

Após a revisão inicial, os especialistas deverão realizar a análise técnica e finalística da norma.

### Campos que devem ser analisados

- Assunto principal;
- Assuntos secundários;
- Regime de destinação, quando aplicável;
- Regime de aquisição, quando aplicável;
- Palavras-chave;
- Situação da norma;
- Data de início de vigência;
- Revogações;
- Alterações;
- Regulamentações;
- Legislação relacionada;
- Observações técnicas.

### Objetivos da etapa

- Validar a classificação temática da norma.
- Confirmar a situação normativa vigente.
- Registrar corretamente os relacionamentos entre normas.
- Garantir coerência entre os metadados e o conteúdo do documento.

O especialista deverá verificar se a norma está corretamente classificada e se todas as relações normativas registradas estão tecnicamente corretas.

---

## Etapa 3 — Registro de Pendências

Sempre que a análise não puder ser concluída, a pendência deverá ser registrada na coluna **AY — observações**.

As pendências devem ser claras, objetivas e acionáveis.

### Exemplo inadequado

```text
Verificar.
```

### Exemplo adequado

```text
Verificar se a Portaria X foi revogada pela Portaria Y, pois há referência no art. 12, mas não foi localizada revogação expressa.
```

As observações devem permitir que outro revisor compreenda exatamente qual informação precisa ser validada ou complementada.

---

## Etapa 4 — Validação Final

Após a conclusão da revisão pela COGEC/equipe de apoio e pelos especialistas, a linha deverá receber o status correspondente na coluna **AX — status_revisao_final**.

Somente poderão ser consideradas prontas para republicação as linhas em que todos os critérios abaixo forem atendidos.

### Critérios de validação

- O PDF foi conferido.
- Os dados formais estão completos.
- A classificação temática foi validada.
- A situação normativa foi analisada.
- As relações com outras normas foram registradas quando aplicável.
- Todas as pendências foram resolvidas ou devidamente registradas.

Quando qualquer um desses critérios não for atendido, a linha deverá permanecer com status compatível com a pendência identificada.

---

## Etapa 5 — Republicação no MemóriaSPU

Após a conclusão da revisão, os metadados e os respectivos documentos serão preparados para republicação no MemóriaSPU.

A republicação deverá refletir integralmente o trabalho de revisão realizado pela equipe e pelos especialistas, resultando em uma coleção:

- consistente;
- padronizada;
- navegável;
- confiável;
- alinhada à nova versão do MemóriaSPU.

---

# 6. Atenção Durante o Preenchimento

Durante todo o processo de revisão, deverão ser observadas as seguintes orientações.

## Campos técnicos

- Não alterar campos técnicos do sistema sem orientação da equipe responsável.

---

## Dados de controle

Não apagar:

- identificadores;
- links públicos;
- slugs;
- datas de criação;
- demais informações de controle.

---

## Conferência documental

Conferir sempre o PDF antes de alterar qualquer metadado relevante.

O conteúdo do documento é a principal fonte para validação das informações registradas.

---

## Palavras-chave

Utilizar palavras-chave:

- objetivas;
- representativas;
- padronizadas.

Quando houver múltiplas palavras-chave, utilizar o separador:

```text
||
```

---

## Classificação temática

Evitar classificações genéricas quando houver assunto mais específico disponível na Taxonomia SPU.

Sempre privilegiar a representação mais precisa do conteúdo da norma.

---

## Registro de dúvidas

Sempre que houver qualquer dúvida durante a revisão, registrar a informação na coluna **AY — observações**.

As observações devem ser claras e suficientes para orientar a continuidade da análise.

---

## Relações normativas

Não criar relações entre normas sem evidência documental ou sem confirmação em fonte oficial.

Toda relação registrada deve possuir fundamento verificável.

---

## Datas

Distinguir corretamente:

- data de assinatura;
- data de publicação;
- data de início de vigência.

Essas datas possuem significados distintos e não devem ser utilizadas de forma intercambiável.

---

## Segundo órgão emissor

Preencher o campo referente ao segundo órgão emissor apenas quando a norma corresponder a ato conjunto.

Quando existir apenas um órgão emissor, o campo deverá permanecer vazio.

---

## Status da revisão

Utilizar o status da revisão de forma consistente durante todo o processo.

O status deverá refletir exatamente a situação da linha analisada, permitindo o acompanhamento do andamento da revisão e da preparação da coleção para republicação.

---

# Fluxo Resumido da Revisão

```text
Abrir a planilha
        │
        ▼
Identificar a norma
        │
        ▼
Abrir o PDF
        │
        ▼
Revisão COGEC
        │
        ▼
Revisão pelos Especialistas
        │
        ▼
Registrar pendências (quando houver)
        │
        ▼
Validação Final
        │
        ▼
Atualizar Status da Revisão
        │
        ▼
Preparação para Republicação
        │
        ▼
Republicação no MemóriaSPU
```

---

# Checklist da Revisão

## Preparação

- [ ] Abrir a aba **Normas**.
- [ ] Identificar a norma.
- [ ] Abrir o PDF correspondente.

## Revisão pela COGEC

- [ ] Conferir título.
- [ ] Conferir tipo da norma.
- [ ] Conferir número.
- [ ] Revisar ementa/resumo.
- [ ] Conferir data de assinatura.
- [ ] Conferir data de publicação.
- [ ] Conferir ano.
- [ ] Conferir órgão emissor.
- [ ] Conferir segundo órgão emissor (quando aplicável).
- [ ] Conferir links.
- [ ] Registrar nome do revisor.

## Revisão pelos Especialistas

- [ ] Classificar assunto principal.
- [ ] Classificar assuntos complementares.
- [ ] Definir regime de destinação.
- [ ] Definir regime de aquisição.
- [ ] Inserir palavras-chave.
- [ ] Definir situação normativa.
- [ ] Registrar início de vigência.
- [ ] Registrar revogações.
- [ ] Registrar alterações.
- [ ] Registrar regulamentações.
- [ ] Relacionar legislação pertinente.

## Validação

- [ ] Registrar observações quando necessário.
- [ ] Atualizar status da revisão.
- [ ] Confirmar que todos os critérios foram atendidos.
- [ ] Liberar a linha para republicação.
