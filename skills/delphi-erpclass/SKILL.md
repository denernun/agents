---
name: delphi-erpclass
description: Convenções do ERP Delphi/VCL da ERPCLASS (Delphi 12, Firebird, FireDAC/UniDAC, ACBr, Horse). Use ao editar .pas/.dfm/.dpr/.inc em projetos *-erp, ao criar unit nova, ao mexer em form legado, query, TTask/threads, emissão ACBr (NFe/NFCe/NFSe/boleto), tela .dfm, banco Firebird, ao compilar e diagnosticar erro de build, ou quando houver risco de encoding ANSI/UTF-8.
---

# ERPClass — Delphi / VCL

Base legada grande e viva: ~2.275 `.pas` e ~1.255 `.dfm`. A regra geral é
**somar código novo na estrutura organizada, sem reescrever o legado** e sem
inflar os utilitários globais.

O `AGENTS.md` do repositório é o lembrete curto. Esta skill é o guia completo.

## Antes de editar

1. **Plano curto e confirmação** antes de alterar código, salvo pedido trivial
   ou "pode fazer". Mudança em ERP mexe em faturamento/fiscal.
2. Use `codegraph_explore` (skill `codegraph`) antes de grep amplo: o índice já
   devolve símbolo + chamadores + blast radius numa chamada.
3. Responda em **português do Brasil**. Identificadores Delphi (componente,
   campo, método, variável) **sempre sem acento/cedilha** (`actLancamento`,
   nunca `actLançamento`): em `.pas`/`.dfm` UTF-8 a IDE se perde e acusa
   "Cannot find implementation of method". Acento só em textos (Caption, Hint,
   strings, comentários).

## Encoding — a regra que mais quebra build

`.pas` e `.dfm` do legado estão em **ANSI (CP1252)**. Arquivo `.pas` novo:
ANSI Windows-1252, sem BOM.

- **Nunca** converta o encoding de um arquivo existente.
- **Nunca** faça edição cega em linha com acento: leia a linha, confirme os
  bytes, só então edite. Uma reescrita "inofensiva" de arquivo inteiro troca o
  encoding e corrompe todos os acentos do form.
- `.dfm` é recurso compilado no binário: acento corrompido vira texto quebrado
  em tela, não erro de compilação. Não aparece no teste, aparece no cliente.
- Há `dfm-to-txt.bat` na raiz para inspecionar `.dfm` binário.
- Em toda alteração: conferir se o encoding mudou e se acentos foram
  corrompidos; revisar o diff antes de concluir.

## Onde colocar código novo

Código novo de regra, serviço ou cálculo de uma tela/rotina vai **na pasta do
módulo**, em `Services` (ex.:
`Pedido Venda Balcao/Services/PedidoVendaBalcao.<Assunto>.pas`).
Não criar pasta de assunto em `source/services`.

| Pasta | O que vai aqui |
|---|---|
| `source/domain/` | **só** classes de acesso a dados do sistema: Connection, Controller, Query, Transaction, Memory... |
| pasta do módulo / `Services` | regra, serviço e cálculo daquela tela ou rotina |
| `providers/` | integrações e acesso externo |
| `builders/` | montagem de consultas/pesquisas |
| `helpers/` | helpers de tipo (`DateTimeHelper`, `JSONHelper`) |
| `enums/`, `types/`, `constants/` | vocabulário e constantes |
| `exception/` | hierarquia de exceção (`ExceptionsBase`) |
| `modules/`, `view/` | forms e telas |
| `utils/` | **legado** — `Global.pas`, `Funcoes.pas` |

**Nunca** grave artefato de módulo em `source/domain`. **Não expanda**
`source/utils/Global.pas` nem `Funcoes.pas`. Código novo entra com interface
própria, junto do assunto.

## Classes do sistema (domain)

Em componente ou código **novo**, use `Connection`, `Controller`,
`Controller.Parametros`, `Query`/`IQuery`, `Transaction` e `Memory` do domain.
Evite criar `TFDQuery`/`TFDConnection`/`TDataSource`/`TdxMemData`/`TFDMemTable`
em formulário: já existem classes prontas. Só recorra a componente direto se
nenhuma classe do sistema atender, e diga o porquê.

**Não troque** componente legado já existente por essas classes, a menos que o
usuário peça.

Classes com interfaces: seguir
[boilerplate interface first](source/docs/Providers.InterfaceFirst.md).
Referência de volta ao dono em `[weak] FParent`; filhos e dependências
possuídos fortes; Parent validado; referência local durante a operação.

## Nomenclatura de unit

Namespace pontuado, do geral para o específico:

```
Query.Builder.pas            Query.Builder.Interfaces.pas
Cache.Service.pas            Cache.Interfaces.pas
PedidoVendaBalcao.AvisoNCM.pas
```

Interface separada da implementação (`*.Interfaces.pas`) quando houver mais de
um implementador ou necessidade de fake em teste.

## Forms VCL — sequência das rotinas

Ordem correta (está em `source/docs/Docs.txt`):

```
CreateParams → FormCreate → FormShow → FormKeyPress → FormKeyDown
```

Padrão de navegação por Enter já estabelecido no projeto:

```pascal
// FormKeyPress
if (Key = #13) then
begin
  Key := #0;
  Perform(Wm_NextDlgCtl, 0, 0);
end;
```

Coloque inicialização que depende de handle em `CreateParams`/`FormShow`, não em
`FormCreate`.

## Telas (`.dfm`)

Tela nova ou alterada: **cópia exata** da tela-modelo de
[docs/Telas.Padrao.md](docs/Telas.Padrao.md). Seguir §0 "Como copiar" e §4.1:
copiar os arquivos inteiros, levar o ImageList da tela original e manter
`ImageIndex` condizente em cada botão. Nunca usar como modelo tela criada por
agente (lista na §9 do documento). Conferir o diff contra o modelo antes de
entregar.

## Documentação, specs e tasks

Antes de perguntar ou inventar, leia `source/docs/` e `/docs` na raiz
(incluindo `docs/reforma/`):

| Arquivo | Assunto |
|---|---|
| `Docs.txt` | sequência de forms, padrões de relatório, fluxo de `version.inc` |
| `Observer.txt` | padrão observer com tipo de evento (`procedure ... of object`) |
| `Grids.txt` | convenções de grid |
| `API.txt` | integração HTTP |
| `Reforma.txt` | reforma tributária |
| `Firestore.txt` | integração Firestore |
| `docs/Telas.Padrao.md` | padrão visual e de cópia das telas |
| `docs/Build.Testes.PDV.md` | compilação e testes em camadas |

Não criar Markdown novo dentro de `source`. Specs e análises só em `/specs`;
planos/tasks em `/tasks`, sempre na raiz. Reutilizar documento existente.

Regras fiscais detalhadas estão em `docs/reforma/`. Não duplique esse conteúdo
em código nem nesta skill — referencie.

## Relatórios

Partir de um relatório existente do mesmo tipo e seguir a configuração e o
layout de impressão do ERP. Em RDPrint em folha, usar RelListagemProduto como
referência: `AjustarTela(Sender)` no FormCreate, cabeçalho e colunas no
OnNewPage, rodapé no OnBeforeNewPage, filtros na primeira página, paginação à
direita e quebra antes do rodapé. Conferir a prévia com uma e com várias
páginas, incluindo a totalização quando houver.

Largura fixa por número de colunas (80 / 96 / 132 / 136), com helpers `tb*`
(`tbStrZero`, `tbPadR`). Copie o cabeçalho do relatório de mesma largura em vez
de recalcular posição; os exemplos exatos estão em `source/docs/Docs.txt`.

## Menus

Menu novo: informar ao usuário o módulo e a seção, o nome da classe do
formulário e o título a cadastrar. A criação do menu e a concessão de acesso
ficam com o usuário.

## version.inc

`source/version.inc` é versionado mas mantido local com
`git update-index --assume-unchanged`. **Não** faça commit de alteração de
versão sem pedido explícito — isso troca a versão publicada.

## Banco, threads e ACBr — regras curtas

Detalhe e exemplos em [`tecnico.md`](tecnico.md); leia a
seção correspondente antes de mexer nesses pontos.

- **SQL só parametrizado** (`ParamByName(...).AsInteger`, tipo certo, nunca
  `AsString` em número). Não concatene valor em SQL, nem em código novo nem ao
  tocar um trecho legado que já concatena.
- Texto SQL de várias linhas (`'''`): não usar `(*` dentro (ex.: `count(*)` →
  `count(1)`) nem `{`; a IDE lê como comentário e acusa "Cannot find
  implementation of method" nos métodos seguintes (o compilador aceita).
- **Nunca mudar o tipo de um campo que já foi para produção** (nem CHAR para
  VARCHAR): interfere na atualização dos clientes (caso real:
  `ORDEM_SERVICO_CHECKLIST.RESPOSTA`). Precisando de outro tipo, criar campo
  novo com outro nome e manter o antigo. Só é permitido aumentar o tamanho no
  mesmo tipo.
- Estrutura do banco: alterar tabelas/campos diretamente em
  `db/development/main.fdb`, master de produção e atualização. Usar o
  comparador existente; não criar scripts/units de migração em runtime para
  esse fluxo.
- **Query local vive no método** e é liberada no `finally`. Nunca
  `Owner = Self` dentro de método (só libera quando o form fecha).
- **Escrita múltipla em transação explícita** (commit/rollback no mesmo método).
- **Nada de VCL fora da thread principal**: só via `TThread.Synchronize`
  (precisa do resultado) ou `TThread.Queue` (notificação). Variável de laço
  capturada em closure precisa de cópia local antes do `TTask.Run`.
- **ACBr é fiscal**: não altere configuração de certificado/SSL/ambiente
  (homologação × produção) sem pedido explícito; veja as armadilhas de NFe/NFCe
  na referência.

## Comentários no código

Toda mudança de código fica bem documentada, com comentários descritivos em
linguagem simples para leigos: o que faz, por que existe e as regras/efeitos
envolvidos.

## Legado — ordem de modernização

Só modernize quando o pedido for esse, e nesta ordem: (1) SQL seguro no trecho
tocado → (2) extrair interface → (3) teste de caracterização travando o
comportamento atual → (4) refatorar com o teste protegendo. Encoding **não**
entra nessa lista (ver acima) e não saia removendo `with` em massa.

## Ao concluir

- Compile antes de afirmar que está pronto. Prefira
  `pwsh -NoProfile -File tools\compilar-erp.ps1` (ver
  [docs/Build.Testes.PDV.md](docs/Build.Testes.PDV.md)). O `compilar.bat`
  ainda existe; se usar, redirecione a saída para um log e leia o **primeiro**
  erro — os seguintes costumam ser cascata. Não confie só no exit code.
- Em toda mudança, inclusive no PDV, rode
  `pwsh -NoProfile -File tests\run-all.ps1 -Alterados` (com `-SemCompilar` se
  o ERP acabou de ser compilado). A suíte geral (`tests\run-all.ps1` e
  `-Banco`) só roda quando o usuário pedir, antes de publicar versão.
- Se alterou `.dfm`, confirme os acentos em tela, não só a compilação.
- Descreva o que foi verificado e o que não foi.
- Roteiros de teste (`*Roteiro*.md`) estão encerrados: não criar nem atualizar.
  Os existentes em `specs/archived` são só histórico.
